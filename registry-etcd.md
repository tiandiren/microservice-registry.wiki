# etcd简介
ETCD是CoreOS团队发起的，用于共享配置和服务发现的分布式，一致性的KV存储系统。ETCD考虑了CAP原则中的CP原则，因此在服务发现方面，与zookeeper一样，也会存在因保证一致性而丢弃一些可用数据的情况。 etcd相比于zookeeper更年轻，使用方便，有更大的发展空间
# etcd做注册中心
本文使用etcd做注册中心，来完成服务的注册与发现，以生产消费模式运行。环境为：  
+ windows下运行生产者和消费者，使用jdk1.8，gradle 4.8.1；  
+ linux使用ubuntu16.04环境运行zookeeper；  

我们使用etcd4j作为java客户端，直接连接etcd进行服务注册与发现。  
## etcd启动
etcd安装成功后，使用以下命令启动：    
`etcd  --data-dir data.etcd/  --listen-client-urls http://yourip:2379 --advertise-client-urls http://yourip:2379 & >log/etcd.log`  
若需要在linux上通过etcdctl访问etcd，可使用以下命令：  
`etcdctl --endpoints=http://yourip:2379`
## 生产者实现
使用springBoot创建一个工程，提供一个简单的服务：/hello。然后再服务启动成功后，将该服务及其对应的ipport注册到etcd：  
```java
import java.net.InetAddress;
import java.net.UnknownHostException;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.servlet.context.ServletWebServerInitializedEvent;
import org.springframework.context.ApplicationListener;

import com.example.lm.demo.EtcdUtils.EtcdUtil;

@SpringBootApplication
public class DemoApplication implements ApplicationListener<ServletWebServerInitializedEvent>{

	@Autowired
	private EtcdUtil etcdUtil;
	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}

	@Override
	public void onApplicationEvent(ServletWebServerInitializedEvent event) {
		InetAddress url;
		try {
			url = InetAddress.getLocalHost();
			int port = event.getWebServer().getPort();
			System.setProperty("producerUrl", "http://" + url.getHostAddress()+":"+port);
			etcdUtil.init();
		} catch (UnknownHostException e) {
			e.printStackTrace();
		}
	}
}
```
使用ServletWebServerInitializedEvent获取到服务进程的ipport，调用etcdUtil.init()将其注册到etcd，其中服务名为producerUrl：  
```java
import java.io.IOException;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;

import mousio.etcd4j.EtcdClient;
import mousio.etcd4j.promises.EtcdResponsePromise;
import mousio.etcd4j.responses.EtcdKeysResponse;

@Configuration
public class EtcdUtil{

	@Autowired 
	private EtcdClient etcdClient;
	
	public void init(){
		this.regist();
	}
	
	public void regist() { // 注册节点，放在程序启动的入口
		try { // 用put方法发布一个节点
			String serverName = System.getProperty("producerUrl");
			EtcdResponsePromise<EtcdKeysResponse> p = etcdClient.put("producerUrl", serverName).ttl(60).send();
			p.get(); // 加上这个get()用来保证设置完成，走下一步，get会阻塞，由上面client的retry策略决定阻塞的方式
			new Thread(new GuardEtcd()).start(); // 启动一个守护线程来定时刷新节点
		} catch (Exception e) {
			// TODO: handle exception
			e.printStackTrace();
		}
	}

	private class GuardEtcd implements Runnable {

		@Override
		public void run() {
			// TODO Auto-generated method stub
			while (true) {
				try {
					Thread.sleep(40 * 1000l);

					etcdClient.refresh("producerUrl", 60).send();
				} catch (IOException | InterruptedException e) {
					// TODO Auto-generated catch block
					e.printStackTrace();
				}
			}
		}
	}
}
```
使用etcd做服务注册中心的方式如下：  
在etcd上创建具有存活时间cttl的键值对（如60s），生产者周期性使用小于cttl的刷新时间rttl（如40s）刷新etcd上的键值对信息，若服务提供者不刷新则服务提供者信息在etcd上消失。通过这个方式保证了etcd注册服务的实时性。
## 消费者实现
消费者服务启动后，调用etcdUtil.init()方法由etcd上获取生产者的ipport信息：  
```java
import java.io.IOException;
import java.util.HashMap;
import java.util.Map;
import java.util.concurrent.TimeoutException;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;

import mousio.client.promises.ResponsePromise;
import mousio.etcd4j.EtcdClient;
import mousio.etcd4j.responses.EtcdAuthenticationException;
import mousio.etcd4j.responses.EtcdException;
import mousio.etcd4j.responses.EtcdKeysResponse;

@Configuration
public class EtcdUtil{

	@Autowired 
	private EtcdClient etcdClient;
	
	public Map<String,String> etvdKVMap = new HashMap<>();
	
	public void init(){
		EtcdKeysResponse responce;
		try {
			responce = etcdClient.get("producerUrl").send().get();
			String value = responce.getNode().getValue();
			etvdKVMap.put("producerUrl", value);
		} catch (IOException e) {
			e.printStackTrace();
		} catch (EtcdException e) {
			e.printStackTrace();
		} catch (EtcdAuthenticationException e) {
			e.printStackTrace();
		} catch (TimeoutException e) {
			e.printStackTrace();
		}
		this.startListener(etcdClient);
	}
	
	public void startListenerThread(EtcdClient etcdClient) {
		new Thread(() -> {
			startListener(etcdClient);
		}).start();
	}

	public void startListener(EtcdClient etcdClient) {
		String serverName = "producerUrl";
		ResponsePromise promise = null;
		try {
			promise = etcdClient.get(serverName).waitForChange().consistent().send();
			promise.addListener(promisea -> {
				System.out.println("found url cause change");
				try {
					String value = etcdClient.get(serverName).consistent().send().get().getNode().getValue();
					etvdKVMap.put(serverName, value);
				} catch (Exception e) {
					e.printStackTrace();
					System.out.println("listen url change cause exception:{}" + e.getMessage());
				}
				startListener(etcdClient);
			});
		} catch (Exception e) {
			startListener(etcdClient);
			System.out.println("listen url change cause exception:" + e.getMessage());
			e.printStackTrace();
		}
	}
}

```
将获取到的生产者的信息放入etvdKVMap，在需要向生产者发起请求时，由etvdKVMap根据生产者名称“producerUrl”获取ipport信息。同时在给etcdClient添加监听器，在生产者信息发送变化时，由服务器重新获取生产者信息。监听器触发后失效，因此需要重复添加监听器。  
消费者在/get方法中访问生产者的服务，此时可以通过etcdKVMap得到“producerUrl”的ipport信息，进入发起请求。  
```java
import java.util.HashMap;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.HttpMethod;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;

import com.example.lm.demo.EtcdUtils.EtcdUtil;

@RestController
public class Controller{

	@Autowired
	private RestTemplate restTemplate;
	@Autowired
	private EtcdUtil etcdUtil;
	
	@RequestMapping("/get")
	public String get(){
		String host = etcdUtil.etvdKVMap.get("producerUrl");
		System.out.println("name:"+host);
		String producer = restTemplate.exchange(host+ "/hello", HttpMethod.GET, null, new ParameterizedTypeReference<String>() { }, new HashMap<String, String>()).getBody();
		return producer;
	}
	
	@RequestMapping("/hello")
	public String hello(){
		return "hello:consumer";
	}
}
```
代码下载：https://github.com/tiandiren/microservice-registry/tree/master/etcd

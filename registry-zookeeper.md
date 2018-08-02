# zookeeper简介
ZooKeeper是一个分布式的，开放源码的分布式应用程序协调服务，是Google的Chubby一个开源的实现，它是一种提供强一致性的服务。zookeeper为在分布式服务中保证数据的一致性，这就要求它的在CAP原则中，侧重于CP原则。zookeeper集群一般是有2N+1个节点，在同步数据时只有超过一半的节点都通过才能同步成功。如果zookeeper下节点数据断开连接或者集群中出现网络分割的问题，那么就会出现因无法完成数据一致性，导致数据被zookeeper丢掉的情况，即使这些数据是可用的。  
# zookeeper做注册中心
本文使用zookeeper作为注册中心，来完成服务的注册与发现，以生产消费模式运行。环境为：  
+ windows下运行生产者和消费者，使用jdk1.8，gradle 4.8.1；  
+ linux使用ubuntu16.04环境运行zookeeper；  

spring中有注解可以直接使用zookeeper，我们在demo1中进行了介绍；为了更清晰的查看zookeeper作为注册中心的运行过程，demo2中我们使用zookeeper客户端直接访问zookeeper服务器，进行服务的注册与发现。
## zookeeper启动
在linux上使用超级管理员启动zookeeper服务即可
## demo1：使用spring注解调用
### 生产者实现
使用springBoot做一个简单的服务，bootstrap.properties文件配置为：  
``` 
server.port=9999
spring.application.name=zookeeperProducer
spring.cloud.zookeeper.connectString=10.1.20.105:2181
```
设置生产者端口为9999，服务名称为zookeeperProducer，spring.cloud.zookeeper.connectString为zookeeper的地址    
对外提供服务为:\hi
```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.cloud.client.ServiceInstance;
import org.springframework.cloud.client.loadbalancer.LoadBalancerClient;
import org.springframework.cloud.openfeign.EnableFeignClients;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@EnableFeignClients
public class Controller {

	@Value("${spring.application.name:zookeeperProducer}")
	private String appName;
	@Autowired
	private LoadBalancerClient loadBalancer;
	
	@RequestMapping("/")
	public ServiceInstance lb() {
		return this.loadBalancer.choose(this.appName);
	}

	@RequestMapping("/hi")
	public String hi() {
		return "hi! from producer";
	}
	
}
```

### 消费者实现
消费者的实现可以通过EnableFeignClients注解和DiscoveryClient类两种方法来实现。  
其中EnableFeignClients实现为：  
```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.cloud.openfeign.EnableFeignClients;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RestController;

@RestController
@EnableFeignClients
public class Controller1 {

	@Autowired
	private AppClient appClient;

	@RequestMapping("/self")
	public String self() {
		return this.appClient.hi();
	}

	@FeignClient("zookeeperProducer")
	interface AppClient {
		@RequestMapping(path = "/hi", method = RequestMethod.GET)
		String hi();
	}
}
```
其中消费者对外提供/self方法，改方法会调用生产者的/hi方法；  
DiscoveryClient的实现方式为：  
```java
import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.cloud.client.ServiceInstance;
import org.springframework.cloud.client.discovery.DiscoveryClient;
import org.springframework.cloud.openfeign.EnableFeignClients;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;

@RestController
@EnableFeignClients
public class Controller2 {

	@Autowired
	private DiscoveryClient discovery;

	@Autowired
	RestTemplate rest;

	public String rt() {
		return this.rest.getForObject("http://zookeeperProducer/hi", String.class);
	}

	@RequestMapping("/rest")
	public String rest() {
		return rt();
	}
	
	// RestTemplate不加@LoadBalanced时使用ipport进行rest请求
	public String serviceUrl() {
	    List<ServiceInstance> list = discovery.getInstances("zookeeperProducer");
	    if (list != null && list.size() > 0 ) {
	        return list.get(0).getUri().toString();
	    }
	    return null;
	}
}
```
DiscoveryClient可以发现zookeeper中的生产者，此外还需要RestTemplate来做服务调用：  
```java
import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Bean;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestTemplate;

@Component
public class Config {

	@Bean
	@LoadBalanced
	RestTemplate loadBalancedRestTemplate() {
		return new RestTemplate();
	}
}

```
## demo2：使用zookeeper客户端调用  
为更清楚的查看zookeeper作为注册中心的实现原理，我们使用`com.101tec:zkclient:0.10`作为zookeeper客户端进行服务注册与调用。 
### 生产者
 在生产者服务启动后，获取服务的ipport，将其存入zookeeper，生产者对外提供：/hi服务  
```java
import java.net.InetAddress;
import java.net.UnknownHostException;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.servlet.context.ServletWebServerInitializedEvent;
import org.springframework.context.ApplicationListener;

import com.example.lm.demo.ZKUtils.ZKClientUtil;

@SpringBootApplication
public class DemoApplication implements ApplicationListener<ServletWebServerInitializedEvent>{

	@Autowired
	private ZKClientUtil zkClientUtil;
	
	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}

	@Override
	public void onApplicationEvent(ServletWebServerInitializedEvent event) {
		InetAddress url;
		try {
			url = InetAddress.getLocalHost();
			int port = event.getWebServer().getPort();
			zkClientUtil.init("http://" + url.getHostAddress()+":"+port);
		} catch (UnknownHostException e) {
			e.printStackTrace();
		}
	}
}
```
### 消费者
消费者服务在启动后，先根据生产者的服务名称向zookeeper请求服务的ipport，将其存入内存，并创建监听器监听生产者的变化：  
```java
import org.I0Itec.zkclient.IZkDataListener;
import org.I0Itec.zkclient.IZkStateListener;
import org.I0Itec.zkclient.ZkClient;
import org.apache.zookeeper.Watcher.Event.KeeperState;
import org.springframework.beans.factory.annotation.Autowired;

public class BaseListner implements IZkDataListener,IZkStateListener {

	@Autowired
	private ZkClient zkClient;
	@Autowired
	private ZKClientUtil zkClientUtil;
	
	private String dataPath;
	
	public BaseListner(String datePath){
		this.dataPath = datePath;
	}
	
	public void handleDataChange(String dataPath, Object data) throws Exception{
		if(ZKClientUtil.linkManager.containsKey(dataPath)){
			byte[] date = zkClient.readData(dataPath);
			ZKClientUtil.linkManager.put(dataPath, new String(date));
		} 
		zkClientUtil.addListner(this.dataPath, this);
	}

    public void handleDataDeleted(String dataPath) throws Exception{
    	
    }
    
    public void handleStateChanged(KeeperState state) throws Exception{
    	if(state == KeeperState.Disconnected){
    		ZKClientUtil.linkManager.remove(this.dataPath);
    	} else if (state == KeeperState.SyncConnected){
    		byte[] date = zkClient.readData(this.dataPath);
			ZKClientUtil.linkManager.put(this.dataPath, new String(date));
    	}
    	zkClientUtil.addListner(this.dataPath, this);
    }

    public void handleNewSession() throws Exception{
    	
    }

    public void handleSessionEstablishmentError(final Throwable error) throws Exception{};

}
```
这里IZkDataListener,IZkStateListener分别监听节点数据变化和节点的状态变化，在这些变化发生后，则触发相应的操作。因为zookeeper的监听器是一次性的，因此在监听器触发后，需要重新注册监听器。  
监听器创建后，通过addListner方法将其添加到zookeeper：
```java
import java.util.HashMap;
import java.util.Map;

import org.I0Itec.zkclient.ZkClient;
import org.apache.zookeeper.CreateMode;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ZKClientUtil {

	@Autowired
	private ZkClient zkClient;
	
	public static Map<String,String> linkManager = new HashMap<>();
	
	public void createNode(String node,byte[] value){
		zkClient.create(node, value, CreateMode.EPHEMERAL);
	}
	
	public void addListner(String node,BaseListner listener){
		zkClient.subscribeDataChanges(node, listener);
		zkClient.subscribeStateChanges(listener);
	}
}
```
源码路径为：https://github.com/tiandiren/microservice-registry/tree/master/zookeeper
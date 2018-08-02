# erueka简介
Eureka是Netflix开发的服务发现组件，本身是一个基于REST的服务。Spring Cloud将它集成在其子项目spring-cloud-netflix中，以实现Spring Cloud的服务发现功能。在CAP原则中，eureka考虑了AP原则，这一使得eureka相比于zookeeper更适合做服务注册中心，因为服务的注册中心更希望能提供一个可用的信息，而不希望因为可靠性而丢弃信息。eureka有以下特征：  
+ 首先是服务注册到Eureka
+ 每30s发送心跳检测重新进行租约，如果客户端不能多次更新租约，它将在90s内从服务器注册中心移除。
+ 注册信息和更新会被复制到其他Eureka 节点，来自任何区域的客户端可以查找到注册中心信息，每30s发生一次复制来定位他们的服务，并进行远程调用
+ 客户端还可以缓存一些服务实例信息，所以即使Eureka全挂掉，客户端也是可以定位到服务地址的
+ Eureka的客户端在向某个Eureka注册或如果发现连接失败，则会自动切换至其它节点，只要有一台Eureka还在，就能保证注册服务可用

此外，eureka还有一些其他的特性来保障注册中心的可用性。
# eureka做注册中心
本文主要介绍Spring Cloud使用eureka做注册中心。Spring Cloud Eureka使用Netfix Eureka来实现服务注册与发现组件。我们使用两种方式进行服务发现，一是使用`EurekaClient`进行服务发现并使用`RestTemplate`发起服务；二是在使用了`RestTemplate`发请求的基础上使用`@LoadBalanced`注解开启负载均衡来发起服务。
## 服务器
使用euerka，需要先启动euerka服务器。`@EnableEurekaServer`注解用于表示服务是一个euerka服务器，因此创建euerka服务器方式如下：
```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

@EnableEurekaServer
@SpringBootApplication
public class DemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}
}
```
在使用euerka进行服务注册与发现时，配置文件中应添加`eureka.client.serviceUrl.defaultZone=http://eurekaServerIpPort/eureka/`，
服务注册与发现时，通过`http://eurekaServerIpPort/eureka/`找到euerka服务器。
## 生产者
`@EnableEurekaClient`注解用于进行Eureka服务的注册与发现，使用方式为：  
```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.netflix.eureka.EnableEurekaClient;

@EnableEurekaClient
@SpringBootApplication
public class DemoApplication {

	public static void main(String[] args) {
		SpringApplication.run(DemoApplication.class, args);
	}
}
```
生产者提供了/hello方法。
## 消费者
### demo1
在使用了`RestTemplate`发请求的基础上使用`@LoadBalanced`注解开启负载均衡来发起服务。`demo-client1`作为生产者，可以直接通过`http://demo-client1/hello`发起请求。
```java
import java.util.HashMap;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.HttpMethod;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;

import com.netflix.appinfo.InstanceInfo;
import com.netflix.discovery.EurekaClient;

@RestController
public class Consumer {

	@Autowired
	private RestTemplate restTemplate;
	@Autowired
	private EurekaClient discoveryClient;
	
	@RequestMapping("/url")
	public String getProvider() {
		String consumer = restTemplate.exchange("http://demo-client1/hello", HttpMethod.GET, null, new ParameterizedTypeReference<String>() { }, new HashMap<String, String>()).getBody();
		return consumer;
	}
}
```
`restTemplate`定义时，需要加`@LoadBalanced`注解：  
```java
import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

@Configuration
public class Config {
    @LoadBalanced
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```
### demo2
使用`EurekaClient`进行服务发现。`demo-client1`是生产者的名称，可以根据这个名称得到生产者的ipport，进而发起请求。
```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;

import com.netflix.appinfo.InstanceInfo;
import com.netflix.discovery.EurekaClient;

@RestController
public class Consumer {

	@Autowired
	private EurekaClient discoveryClient;
	
	@RequestMapping("/url")
	public String getProvider() {
		String consumer =  new RestTemplate().getForEntity(serviceUrl() + "/hello", String.class).getBody();
		return consumer;
	}
	
	public String serviceUrl() {
	    InstanceInfo instance = discoveryClient.getNextServerFromEureka("demo-client1", false);
	    return "http://" + instance.getIPAddr() + ":" + instance.getPort();
	}
}
```
源码地址：https://github.com/tiandiren/microservice-registry/tree/master/eureka
## 让程序跑起来

### 加依赖

```xml
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-netflix-zuul</artifactId>
		</dependency>
		
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-netflix-zuul</artifactId>
		</dependency>	
```



### 改配置

```yaml
zuul:
  routes:
    micro-cloud-eureka-client-user: /user/*
  #ignore-local-service: true
server:
  port: 7000
spring:
  application:
    name: micro-cloud-zuul-server
eureka:
  client:
    service-url:
      defaultZone:  http://localhost:8000/eureka
```



### 加注解

```java
@SpringBootApplication
@EnableZuulProxy
public class ZuulServer {
	public static void main(String[] args) {
		SpringApplication.run(ZuulServer.class, args);
	}
}
```





```JAVA
Caused by: com.netflix.client.ClientException: Load balancer does not have available server for client: micro-cloud-eureka-client-user
	at com.netflix.loadbalancer.LoadBalancerContext.getServerFromLoadBalancer(LoadBalancerContext.java:483) ~[ribbon-loadbalancer-2.3.0.jar:2.3.0]
	at com.netflix.loadbalancer.reactive.LoadBalancerCommand$1.call(LoadBalancerCommand.java:184) ~[ribbon-loadbalancer-2.3.0.jar:2.3.0]
	at com.netflix.loadbalancer.reactive.LoadBalancerCommand$1.call(LoadBalancerCommand.java:180) ~[ribbon-loadbalancer-2.3.0.jar:2.3.0]
	at rx.Observable.unsafeSubscribe(Observable.java:10327) ~[rxjava-1.3.8.jar:1.3.8]
	at rx.internal.operators.OnSubscribeConcatMap.call(OnSubscribeConcatMap.java:94) ~[rxjava-1.3.8.jar:1.3.8]
	at rx.internal.operators.OnSubscribeConcatMap.call(OnSubscribeConcatMap.java:42) ~[rxjava-1.3.8.jar:1.3.8]
	at rx.Observable.unsafeSubscribe(Observable.java:10327) ~[rxjava-1.3.8.jar:1.3.8]
  
```

*这个错误的原因是因为zuul 在启动初期，还没有从eureka 那边拉取过来所有的微服务的mapping*



## Zuul 的回退

目前zuul 支持两种回退，但无论是哪一种回退，zuul 都是通过实现FallbackProvider 来做处理的。*对于serviceId 来配置的zuul 访问，处理fallback 的是RobbinRoutingFilter*



```java
package com.archtecture.cloud.zuul.server.failback;

import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.io.InputStream;

import org.springframework.cloud.netflix.zuul.filters.route.FallbackProvider;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.client.ClientHttpResponse;
import org.springframework.stereotype.Component;
@Component
public class ZuulFailback implements FallbackProvider{

	@Override
	public String getRoute() {
		//* 代表对所有的微服务进行fallback，"微服务名称"针对具体的微服务
		return "*";
	}

	@Override
	public ClientHttpResponse fallbackResponse(String route, Throwable cause) {
		// 返回正常返回码
		return new ClientHttpResponse() {
			public HttpStatus getStatusCode() throws IOException{
				return HttpStatus.OK;
			};

		
			public int getRawStatusCode() throws IOException{
				return HttpStatus.OK.value();
			}

			/**
			 * Return the HTTP status text of the response.
			 * @return the HTTP status text
			 * @throws IOException in case of I/O errors
			 */
			public String getStatusText() throws IOException{
				return HttpStatus.OK.getReasonPhrase();
			}

			/**
			 * Close this response, freeing any resources created.
			 */
			@Override
			public void close() {
				
			}

			@Override
			public InputStream getBody() throws IOException {
				// TODO Auto-generated method stub
				return new ByteArrayInputStream("service not avaliable , please wait......".getBytes());
			}

			@Override
			public HttpHeaders getHeaders() {
				// TODO Auto-generated method stub
				HttpHeaders header = new HttpHeaders();
				header.setContentType(MediaType.APPLICATION_JSON_UTF8);
				return header;
			}	
		};
	}

}

```



1. 宕机回退
2. 超时回退



**注意**

*zuul 之所以不拦截 后台异常，是因为RobbinRoutingFilter 解析response 的时候，没有针对状态码进行异常的抛出，只是获取异常解析而已*

## zuul 网关的过滤类型

### Pre Filter

* **ServletDetectionFilter**

  order = -3

* **ServletWrapperFilter**

  order=-2

* **FormBodyWrapperFilter**

  order = -1

* **PreDecorationFilter**

  order=5



### Routing Filter

* **RibbonRoutingFilter**
  * order=10
* **SimpleHostRoutingFilter**
  * order=100
* **SendForwardFilter**
  * order=500

### Post Filter

* **SendResponseFilter**
  * order=1000

### Error Filter

* **SendErrorFilter**
  * order=0



```java
zuul 过滤器的执行顺序为pre>routing>post 且order 的顺序越小越提前执行
```

## Zuul 解决跨域问题

```java
@Configuration
public class CrossConfig {
	
	public CorsFilter corsFilter() {
		final UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
		final CorsConfiguration config = new CorsConfiguration();
		
		config.setAllowCredentials(true);//允许cookie 跨域
		config.addAllowedOrigin("*");//表示允许像改服务提供请求的url
		config.addAllowedHeader("*");//允许请求的头
		config.addAllowedMethod("*");
		config.setMaxAge(18000L);//预检请求的缓存时间
		
		source.registerCorsConfiguration("/*", config);
		return new CorsFilter(source);
	}

}
```


```yaml
#写法一
#zuul: 
#  routes:
#    micro-cloud-eureka-client-user: /user/*
#写法二
zuul:
  routes:
    client-user:  
      service-id: micro-cloud-eureka-client-user
      path: /user/*
# 这个参数主要是控制是否可以通过zuul 网关，使用微服务名称来进行访问。* 代表所有的微服务都不能通过微服务名称来访问
#http://localhost:7000/user/getProps
#http://localhost:7000/micro-cloud-eureka-client-user/getProps 
  ignored-services:
  - '*'
#是否打开敏感信息传递 如cookie，token 之类的信息
  sensitive-headers:
  - 
  
  #prefix: /micro #注意前面有/,否则调用不通 http://localhost:7000/micro/user/getProps
  strip-prefix: true #代表是否自动拆解请求中的prefix 如果，设置为false ，那么在调用的微服务配置文件中 servlet.context-path 必须包含/micro/

server: 
  port: 7000
  
  

spring:
  application:
    name: micro-cloud-zuul-server
eureka:
  client:
    service-url:
      defaultZone:  http://localhost:8000/eureka

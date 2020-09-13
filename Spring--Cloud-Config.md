
### 修改POM文件 ###

1. 添加version 管理

   ```java
   	<properties>
   		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
   		<java.version>1.8</java.version>
   		<spring-cloud.version>Greenwich.SR</spring-cloud.version>
   	</properties>
   ```

   

2. 增加spring boot 的依赖管理

   ```JAVA
   	<parent>
   		<groupId>org.springframework.boot</groupId>
   		<artifactId>spring-boot-starter-parent</artifactId>
   		<version>2.1.0.RELEASE</version>
   		<relativePath /> <!-- lookup parent from repository -->
   	</parent>
   ```

   ```JAVA
   		<dependency>
   			<groupId>org.springframework.boot</groupId>
   			<artifactId>spring-boot-starter</artifactId>
   		</dependency>
   		<dependency>
   			<groupId>org.springframework.boot</groupId>
   			<artifactId>spring-boot-starter-web</artifactId>
   		</dependency>
   ```

   

3. 增加spring cloud 的版本依赖

   ```java
   	<dependencyManagement>
   		<dependencies>
   			<dependency>
   				<groupId>org.springframework.cloud</groupId>
   				<artifactId>spring-cloud-dependencies</artifactId>
   				<version>${spring-cloud.version}</version>
   				<type>pom</type>
   				<scope>import</scope>
   			</dependency>
   		</dependencies>
   	</dependencyManagement>
   ```

   **加入spring cloud config server**

   ```java
   		<!-- https://mvnrepository.com/artifact/org.springframework.cloud/spring-cloud-config-server -->
   		<dependency>
   			<groupId>org.springframework.cloud</groupId>
   			<artifactId>spring-cloud-config-server</artifactId>
   		</dependency>
   ```

   

   ### 修改配置文件

   ```yaml
   server:
     port: 9000
   spring:
     application:
       name: spring-cloud-config-server
     cloud:
       config:
         server:
           git:
             uri: https://github.com/jacdong/spring-cloud-config-study.git
             username: ******
             password: ******
   ```

   

   ### 加注解

   ```java
   package com.archtecture.cloud.config;
   
   import org.springframework.boot.SpringApplication;
   import org.springframework.boot.autoconfigure.SpringBootApplication;
   import org.springframework.cloud.config.server.EnableConfigServer;
   
   @SpringBootApplication
   @EnableConfigServer
   public class ConfigServer {
   	public static void main(String[] args) {
   		SpringApplication.run(ConfigServer.class, args);
   	}
   }
   ```

   

   ## Cloud Config Server 的访问方式

   1. http://hostname:port/application-{profiles}.yml
   2. http://hostname:port/label/application-{profiles}.yml
   3. http://hostname:prot/applicaiton/prfiles/label





### Cloud Config Client

### 加配置文件

相比较server 端来说，客户端的配置要特殊一点，需要在src/main/resources 源目录下面新增一个bootstrap 文件，客户端在启动的时候，会首先通过bootstrap.yml 里面配置的config server 拉取想要的配置

```yaml
spring:
  cloud:
    config:
      uri:
      - http://localhost:9000  #这个是我们config server 的地址
      label: master		#设置了我需要拉取拉个branch 的配置
      profile: dev	#设置了，具体是使用哪个运行环境的配置
  application:
    name: micro-cloud-eureka-client-user #这个名字必须同git 上的配置文件名称一致
```



*对于client 端来说，bootstrap 通过config server 拉取的配置文件属性会覆盖 当前目录下的application.yml的属性*



### 加依赖

```xml
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-config-client</artifactId>
		</dependency>
```



## 动态修改配置文件属性

### 加依赖

```xml
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-actuator</artifactId>
	<!-- 		<version>2.1.5.RELEASE</version> -->
		</dependency>
```

### 修改配置文件

```yaml
management:
  endpoints:
    web:
      exposure:
        include:
        - "*"
```

### 加注解

*在使用属性的类的头上，加上注解*

```java
@RefreshScope
```



### 利用工具发起post 请求，刷新属性

```
http://localhost:8801/actuator/refresh
```




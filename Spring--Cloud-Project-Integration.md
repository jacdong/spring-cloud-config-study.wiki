海量数据的存储与排序



### 修改POM文件 ###

1. 添加version 管理

   ```java
   	<properties>
   		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
   		<java.version>1.8</java.version>
   		<spring-cloud.version>Hoxton.SR8</spring-cloud.version>
   	</properties>
   ```

   

2. 增加spring boot 的依赖管理

   ```JAVA
   	<parent>
   		<groupId>org.springframework.boot</groupId>
   		<artifactId>spring-boot-starter-parent</artifactId>
   		<version>2.3.3.RELEASE</version>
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

   

   


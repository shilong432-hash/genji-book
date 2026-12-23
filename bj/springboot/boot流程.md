## 1、常用的计量单位：

- **Duration**：表示时间间隔，可以通过@DurationUnit注解描述时间单位，例如上例中描述的单位为小时（ChronoUnit.HOURS）

- **DataSize**：表示存储空间，可以通过@DataSizeUnit注解描述存储空间单位，例如上例中描述的单位为MB（DataUnit.MEGABYTES）

## 2、校验框架：

用来对数据进行校验
引入：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

方法：

```java
@NotNull
@NotEmpty
@NotBlank
@Size
@Min
@Max
@Email
@Pattern
@Valid
@Validated
```

## 3、实现热部署：

引入：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
</dependency>
```

设置 → Build, Execution, Deployment → Compiler → Build project automatically
        → 搜索allow auto-make → Allow auto-make to start even if developed application is currently running



## 4、nosql：

- Redis

- mongoDB

- Elasticsearch  ，是一个分布式全文搜索引擎

## 5、缓存

Spring Cache 是缓存的统一使用方式；ConcurrentMapCache、Caffeine、Redis 才是具体的缓存实现。

SpringBoot整合Redis缓存：

**步骤①**：导入redis的坐标

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

**步骤②**：配置缓存技术实现使用redis

```yaml
spring:
  redis:
    host: localhost
    port: 6379
  cache:
    type: redis
```

​        如果需要对redis作为缓存进行配置，注意不是对原始的redis进行配置，而是配置redis作为缓存使用相关的配置，隶属于spring.cache.redis节点下，注意不要写错位置了。

```yaml
spring:
  redis:
    host: localhost
    port: 6379
  cache:
    type: redis
    redis:
      use-key-prefix: false
      key-prefix: sms_
      cache-null-values: false
      time-to-live: 10s
```

**总结**

1. springboot使用redis作为缓存实现需要导入redis的坐标
2. 修改设置，配置缓存供应商为redis，并提供对应的缓存配置

## 6、Task

**步骤①**：开启定时任务功能，在引导类上开启定时任务功能的开关，使用注解@EnableScheduling

```java
@SpringBootApplication
//开启定时任务功能
@EnableScheduling
public class Springboot22TaskApplication {
    public static void main(String[] args) {
        SpringApplication.run(Springboot22TaskApplication.class, args);
    }
}
```

**步骤②**：定义Bean，在对应要定时执行的操作上方，使用注解@Scheduled定义执行的时间，执行时间的描述方式还是cron表达式

```java
@Component
public class MyBean {
    @Scheduled(cron = "0/1 * * * * ?")
    public void print(){
        System.out.println(Thread.currentThread().getName()+" :spring task run...");
    }
}
```

​        如何想对定时任务进行相关配置，可以通过配置文件进行

```yaml
spring:
  task:
       scheduling:
      pool:
           size: 1                            # 任务调度线程池大小 默认 1
      thread-name-prefix: ssm_          # 调度线程名称前缀 默认 scheduling-      
        shutdown:
          await-termination: false        # 线程池关闭时等待所有任务完成
          await-termination-period: 10s    # 调度线程关闭前最大等待时间，确保最后一定关闭
```

**总结**

1. spring task需要使用注解@EnableScheduling开启定时任务功能

2. 为定时执行的的任务设置执行周期，描述方式cron表达式

## 7、邮件（不整理了）

## 8、消息：

目前企业级开发中广泛使用的消息处理技术（规范）共三大类，具体如下：

* JMS
* AMQP
* MQTT

​ JMS（Java Message Service）,这是一个规范，作用等同于JDBC规范，提供了与消息服务相关的API接口。

​ AMQP（advanced message queuing protocol）：一种协议（高级消息队列协议，也是消息代理规范），规范了网络交换的数据格式，兼容JMS操作。**优点**

​ 具有跨平台性，服务器供应商，生产者，消费者可以使用不同的语言来实现

**JMS消息种类**

​ AMQP消息种类：byte[]

​ AMQP在JMS的消息模型基础上又进行了进一步的扩展，除了点对点和发布订阅的模型，开发了几种全新的消息模型，适应各种各样的消息发送。

**AMQP消息模型**

* direct exchange
* fanout exchange
* topic exchange
* headers exchange
* system exchange

​ 目前实现了AMQP协议的消息中间件技术也很多，而且都是较为流行的技术，例如：RabbitMQ、StormMQ、RocketMQ

##### MQTT

​ MQTT（Message Queueing Telemetry Transport）消息队列遥测传输，专为小设备设计，是物联网（IOT）生态系统中主要成分之一。由于与JavaEE企业级开发没有交集，此处不作过多的说明。

​ 除了上述3种J2EE企业级应用中广泛使用的三种异步消息传递技术，还有一种技术也不能忽略，Kafka。

## 9、监控

1、配置监控平台：
<img src="./img/Snipaste_2026-09-18_15-26-49.png" title="" alt="" style="zoom:50%;">

勾选服务端/客户端导入坐标
2、在引导类上添加注解@EnableAdminServer，声明当前应用启动后作为SpringBootAdmin的服务器使用

```java
@SpringBootApplication
@EnableAdminServer
public class Springboot25AdminServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(Springboot25AdminServerApplication.class, args);
    }
}
```

3、服务端在浏览器输入项目ip地址就可以了
4、客户端配置：

```yml
server:
  port: 8081

spring:
  boot:
    admin:
      client:
        url: http://localhost:8080

management:
  endpoints:
    web:
      exposure:
        include: "*"
  endpoint:
    health:
      show-details: always
```

> 注意：先启动服务端（8080），再启动客户端（8081）

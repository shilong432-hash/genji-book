1、访问网站流程：
浏览器通过 DNS 找到域名对应的服务器，然后通过 HTTPS 发送 HTTP 请求；服务器返回前端资源，浏览器加载并运行前端代码；前端运行过程中再通过 HTTP/HTTPS 请求后端 API，后端再访问数据库，最后把数据返回给前端展示

2、Tomcat的作用：
Tomcat 的核心作用之一，就是作为 Java Web 应用的 Web 容器，负责接收 HTTP 请求、解析 HTTP 请求中的信息，交给 Java Web 程序处理；然后把 Java Web 程序产生的响应，通过 HTTP 协议返回给客户端。

```vega-lite
浏览器
   │
   │ HTTP请求
   │
   ↓
┌──────────────┐
│    Tomcat    │
│              │
│ 解析HTTP请求  │
└──────┬───────┘
       │
       │ 请求信息
       ↓
┌──────────────┐
│ Java Web项目 │
│              │
│ Controller   │
│ Servlet等    │
└──────┬───────┘
       │
       │ 返回数据
       ↓
┌──────────────┐
│    Tomcat    │
│              │
│ 组织HTTP响应 │
└──────┬───────┘
       │
       │ HTTP响应
       ↓
    浏览器
```

3、controller是什么及作用：
**Controller 是 Spring Boot Web 项目中负责接收 HTTP 请求、调用业务层处理，并把处理结果返回给客户端的入口。**

```flowchart
浏览器
   ↓ HTTP请求
Tomcat
   ↓
Spring MVC
   ↓
Controller   ← 你现在重点理解的东西
   ↓
Service
   ↓
Mapper
   ↓
MySQL
```

**Tomcat 负责“接住 HTTP 请求并交给 Java Web 应用处理”，Controller 负责“具体哪个请求应该由哪个 Java 方法处理。**

4、配置环境变量和path：

```flowchart
JAVA_HOME
    ↓
告诉软件：
“JDK安装在哪里？”

PATH
    ↓
告诉Windows：
“java.exe去哪里找？”
```

最稳妥的配置：
JAVA_HOME = D:\rj\idea\jdk

Path：%JAVA_HOME%\bin

总流程图：



```flowchart
JAVA_HOME
   ↓
D:\rj\idea\jdk
   ↓
告诉 Maven、Tomcat 等软件 JDK 在哪里


PATH
   ↓
D:\rj\idea\jdk\bin
   ↓
让 Windows 找到
java.exe
javac.exe
```

5、ajax（Asynchronous JavaScript And XML）是什么？及作用：
AJAX 本质上就是浏览器提供的一种“在不刷新整个网页的情况下，向后端发送 HTTP 请求、接收 HTTP 响应”的机制。
它本身**不是一种新的网络协议**，底层还是 **HTTP/HTTPS**。
ajax的作用主要是：只修改页面中的一部分内容。ajax还是异步的，不用傻等服务器返回数据

```flowchart
传统网页请求：

点击按钮
   ↓
发送 HTTP 请求
   ↓
服务器返回 HTML
   ↓
浏览器重新加载整个页面


AJAX：

点击按钮
   ↓
JavaScript 发起 HTTP 请求
   ↓
服务器返回 JSON
   ↓
JavaScript 修改页面局部内容
   ↓
页面不用整体刷新
```

6、bom是浏览器对象，dom是html网页对象。

7、是不是只要在浏览器输入一个http://+ip+端口+地址。这种地址就都可以发起http请求？
只要 URL 的格式正确，浏览器就可以根据这个 URL 尝试发起 HTTP 请求；但 IP、端口、路径是否存在对应服务，会决定这个请求最终能不能成功得到正常响应。

8、发起http请求是浏览器的能力？
HTTP 请求不是“浏览器专属能力”，而是只要某个程序实现了 HTTP 协议，都可以发起 HTTP 请求。
**浏览器是 HTTP 客户端的一种。**

它具有发起 HTTP 请求、接收 HTTP 响应的能力。

9、http->Tomcat->controller->响应流程图：

```flowchart
┌──────────────┐
│    浏览器     │
└──────┬───────┘
       │
       │ HTTP请求
       ↓
┌──────────────┐
│    Tomcat    │
│              │
│  解析HTTP请求 │
└──────┬───────┘
       │
       │ HttpServletRequest
       │ HttpServletResponse
       ↓
┌────────────────────┐
│ DispatcherServlet  │
│     核心控制器      │
└─────────┬──────────┘
          │
          │ 根据请求路径
          │ 找Controller
          ↓
┌────────────────────┐
│   XxxController    │
│                    │
│ @GetMapping("/user")│
└─────────┬──────────┘
          │
          │ 执行业务
          ↓
       返回结果
          │
          ↓
┌────────────────────┐
│ DispatcherServlet  │
└─────────┬──────────┘
          │
          ↓
┌──────────────┐
│    Tomcat    │
└──────┬───────┘
       │
       │ HTTP响应
       ↓
┌──────────────┐
│    浏览器    │
└──────────────┘
```

10、用户访问网址流程：
Nginx 通常放在最前面，负责接收用户请求，并把“前端请求”和“后端 API 请求”分发到不同地方。

```flowchart
用户浏览器
                       │
                       │ https://www.xxx.com
                       ▼
                 ┌─────────────┐
                 │     DNS     │
                 │ 域名 → IP   │
                 └──────┬──────┘
                        │
                        ▼
              云服务器公网 IP
                        │
                        ▼
                 ┌─────────────┐
                 │    Nginx   │
                 │  80 / 443  │
                 └──────┬──────┘
                        │
             ┌──────────┴──────────┐
             │                     │
             ▼                     ▼
      前端静态文件              Spring Boot
      HTML/CSS/JS              8080端口
             │                     │
             │                     ▼
             │                  MySQL
             │
             ▼
          浏览器渲染
             │
             │ Ajax / Axios
             └──────────────► Spring Boot
```

11、云服务器通常只是给你一台远程 Linux/Windows 计算机。**Nginx、JDK、Spring Boot、MySQL 等软件，需要你自己安装/部署**。

12、cookie和session这两个会话技术的区别和使用:
Cookie 是浏览器端保存数据的技术，Session 是服务器端保存数据的技术。

```flowchart
登录
浏览器 ─────────────────────────→ 服务器
          username + password

                    ↓
              创建 Session
                    ↓
          SessionId = ABC123

浏览器 ←────── Cookie ─────────── 服务器
             JSESSIONID=ABC123

                    ↓

浏览器 ──────── 请求接口 ───────→ 服务器
          Cookie: JSESSIONID=ABC123
                                      │
                                      ↓
                              根据 SessionId
                              找到 Session
                                      │
                                      ↓
                              loginUser=zhangsan
                                      │
                                      ↓
                                  登录成功
```

13、try catch作用：
try catch是用来处理异常的
如果没有try catch程序就会因为异常中断。

```java
try {
    int result = 10 / 0;
    System.out.println(result);
} catch (Exception e) {
    System.out.println("发生异常了");
}
```

14、自动装配完整流程：

```flowchart
Spring Boot启动
                         │
                         ↓
              SpringApplication.run()
                         │
                         ↓
                创建Spring容器
                         │
                         ↓
               解析@SpringBootApplication
                         │
             ┌───────────┴───────────┐
             ↓                       ↓
       @ComponentScan       @EnableAutoConfiguration
             │                       │
             ↓                       ↓
     扫描自己写的Bean       AutoConfigurationImportSelector
                                     │
                                     ↓
                         找到自动配置类列表
                                     │
                                     ↓
                         AutoConfiguration.imports
                                     │
                                     ↓
                          加载自动配置类
                                     │
                                     ↓
                              条件判断
                         @ConditionalXXX
                                     │
                   ┌─────────────────┴────────────────┐
                   ↓                                  ↓
                 满足                                不满足
                   ↓                                  ↓
               执行配置类                            跳过
                   │
                   ↓
              创建@Bean
                   │
                   ↓
              注册IOC容器
                   │
                   ↓
               应用程序运行
```

15、JDBC

```java
import java.sql.ResultSet;
//引入的仍然是 JDBC 定义的 ResultSet 接口，不是 MySQL 的实现类。
```

示例：

```java
Statement statement = connection.createStatement();

ResultSet resultSet = statement.executeQuery("SELECT * FROM user");
```

这里的ResultSet在程序运行的时候，实际拿到的对象可以是 **MySQL 驱动提供的实现类对象**。

```java
ResultSet（JDBC接口）
       ↑
       │ 实现
       │
MySQL Connector/J 的具体实现类
```

这就是 Java 中非常典型的：

> **面向接口编程 + 多态**

你不需要知道 MySQL 具体实现类叫什么，只需要使用 JDBC 定义的接口。

16、为什么 `@Configuration` 要继承 `@Component`？
因为Spring本身已经有一套机制：

```
@Component
    ↓
被 Spring 扫描
    ↓
创建对象
    ↓
放入 IOC 容器
```

那么 `@Configuration` 就没必要重新造一套机制。
直接：

```
@Configuration
      ↓
本身带有 @Component
      ↓
Spring 能识别它是组件
      ↓
放入 IOC 容器
```

理解：@Configuration这是一个特殊的 Component，它的身份更加明确：这是一个配置类。

17、@Configuration与@Bean的区别：

示例：

```java
@Configuration
public class MyConfig {

    @Bean
    public UserService userService() {
        return new UserService();
    }
}
```

### `@Configuration`

负责：

> **告诉 Spring：MyConfig 这个类本身要交给 IOC 容器管理，而且这是一个配置类。**

### `@Bean`

负责：

> **告诉 Spring：这个方法返回的对象也要放进 IOC 容器。**

所以：

```java
@Configuration
     ↓
MyConfig 对象进入 IOC


@Bean
     ↓
userService() 返回的 UserService 对象进入 IOC
```

18、在三方依赖中EnableConfigurationProperties的作用：
@ConfigurationProperties：负责“配置文件 → Java对象”的属性绑定。

@EnableConfigurationProperties：负责“启用这个配置属性类，并让它成为 IOC Bean。“

19、在importSelector中的selectImports不是抽象方法吗？
示例：

```java
public class MyImportSelector implements ImportSelector {

    //没有@Override注释标识
    public String[] selectImports(AnnotationMetadata importingClassMetadata) {
        return new String[]{"com.example.HeaderConfig"};
    }
}
```

原因：`@Override`不是必须的

虽然**没有写 `@Override`，但它实际上已经重写了 `selectImports()`**

20、@configuration已经将配置类交给ioc容器了，为啥还要用@Bean在单独将@Bean修饰的方法在单独交给ioc容器一次？

示例：

```java
@Configuration
public class HeaderConfig {

    @Bean
    public HeaderParser headerParser() {
        return new HeaderParser();
    }

    @Bean
    public HeaderGenerator headerGenerator() {
        return new HeaderGenerator();
    }
}
```

只使用 @Configuration”确实可以：

```java
@Configuration
public class HeaderConfig {

    public HeaderParser headerParser() {
        return new HeaderParser();
    }
}
```

然后：

```java
@Autowired
private HeaderConfig headerConfig;

HeaderParser parser = headerConfig.headerParser();
```

区别：

1、不能直接注入：

```java
@Autowired
private HeaderParser headerParser;
```

2、单例：

```java
@Bean
public HeaderParser headerParser() {
    return new HeaderParser();
}
```

Spring 默认创建的是**单例 Bean**

不使用@Bean：

```java
Service A → new HeaderParser()

Service B → new HeaderParser()

Service C → new HeaderParser()
```

就会产生多个对象。

**第三方库作者不是只想“提供一个创建对象的方法”，而是想让这个对象正式成为 Spring Bean，让你的整个 Spring 项目都可以直接注入和使用它。**

21、在@import注解中 普通类和配置类的区别？配置类可以交给IOC多个方法吗？

在普通类中不能使用@Bean，使用了@Bean也不生效

**普通类里可以写 `@Bean`，但仅仅写了 `@Bean` 并不会让 Spring 自动把这个方法当成 Bean 注册。**

关键是要看：**这个普通类有没有被 Spring 当成配置类解析。**

22、在被selectImports中返回的string数组的全类名必须是配置类吗？或者说META-INF\spring\这个目录下的文件中的全类名都是配置类？

`selectImports()` 返回的是“要导入的类的全类名”，不是强制要求配置类；

而 `META-INF/spring/*.imports` 里通常放的是自动配置类的全类名。

23、在项目中使用三方依赖的两种方式：

```flowchart
三方依赖进入 IOC

① 自动装配：
@SpringBootApplication
        ↓
AutoConfiguration.imports
        ↓
    自动配置类
        ↓
      @Bean
        ↓
       IOC

② Enable 注解：
@EnableXXX
    ↓
 @Import
    ↓
  配置类
    ↓
  @Bean
    ↓
   IOC
```

* 自动装配：**Spring Boot 自动触发**
* `@EnableXXX`：**项目开发者主动触发**

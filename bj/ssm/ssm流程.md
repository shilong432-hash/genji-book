1、bean的实例化
Bean 实例化 = Spring 根据你的配置/注解，把某个 Java 类 `new` 成对象，并放进 IOC 容器。
Bean 实例化就是 Spring 创建 Bean 对象的过程，本质上就是创建 Java 对象，只不过对象的创建和管理交给了 Spring IOC 容器。

2、@Autowired的作用

```java
@Service
public class BookServiceImpl implements BookService {
@Autowired
private BookDao bookDao;
// public void setBookDao(BookDao bookDao) {
// this.bookDao = bookDao;
// }
public void save() {
System.out.println("book service save ...");
bookDao.save();
}

```

@Autowired可以写在属性上，也可也写在setter方法上，最简单的处理方式是写在属性上并将setter方法删除掉

为什么setter方法可以删除呢?

- 自动装配基于反射设计创建对象并通过暴力反射为私有属性进行设值

- 普通反射只能获取public修饰的内容

- 暴力反射除了获取public修饰的内容还可以获取private修改的内容

- 所以此处无需提供setter方法

3、springboot中多环境配置

```java
src
└── main
    └── resources
        ├── application.yml
        ├── application-dev.yml
        ├── application-test.yml
        └── application-prod.yml
```

application.yml中指定当前使用哪个环境
每个环境里面写自己的配置

4、@PropertySource：用来额外加载一个指定的配置文件。

SpringBoot只会默认加载application.properties这种配置文件，
@PropertySource用来加载自己写的如：aliyun.properties

5、SSM：

```java
SSM
│
├── Spring
│   ├── IOC / DI
│   ├── AOP
│   └── 事务
│
├── Spring MVC
│   ├── Controller
│   ├── DispatcherServlet
│   ├── 请求参数
│   ├── 响应
│   ├── 异常处理
│   └── Interceptor
│
└── MyBatis
    ├── Mapper
    ├── SQL
    ├── XML
    └── 数据库操作
```

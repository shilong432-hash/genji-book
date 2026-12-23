# Mybatis：

MyBatis是一款优秀的 **持久层** **框架**，用于简化JDBC的开发。

### 1、配置mybatis：

在springboot项目中，可以编写application.yml文件，配置数据库连接信息。

application.yml:

```properties
spring:
  #数据库连接信息
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/tlias
    username: root
    password: 123456
```

### 2、编写SQL语句：

Mybatis的持久层接口规范一般都叫 XxxMapper

UserMapper：

```java
import com.itheima.pojo.User;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;
import java.util.List;

@Mapper
public interface UserMapper {

    //查询所有用户数据
    @Select("select id, name, age, gender, phone from user")
    public List<User> list();

}
```

> @Mapper注解：表示是mybatis中的Mapper接口
> 
> - 程序运行时：框架会自动生成接口的实现类对象(代理对象)，并给交Spring的IOC容器管理
>   @Select注解：代表的就是select查询，用于书写select查询语句

### 3 、解决SQL警告与提示

默认我们在UserMapper接口上加的@Select注解中编写SQL语句是没有提示的。 如果想让idea给我们提示对应的SQL语句，我们需要在IDEA中配置与MySQL数据库的链接。 

![image-20221210143348119](assets/image-20221210143348119.png)

配置完成之后，发现SQL语句中的关键字有提示了，但还存在不识别表名(列名)的情况：

![image-20221210143934318](assets/image-20221210143934318.png)

> 产生原因：Idea和数据库没有建立连接，不识别表信息
> 
> 解决方案：在Idea中配置MySQL数据库连接

![image-20221210144139792](assets/image-20221210144139792.png) 

> 在配置的时候指定连接那个数据库，如上图所示连接的就是mybatis数据库。

### 4、数据库连接池：

常见的数据库连接池：

* C3P0
* DBCP
* Druid
* Hikari (springboot默认)

现在使用更多的是：Hikari、Druid （性能更优越）

* Hikari（追光者） [默认的连接池]
- Druid（德鲁伊）
  
  - Druid连接池是阿里巴巴开源的数据库连接池项目
  
  - 功能强大，性能优秀，是Java语言最好的数据库连接池之一

## 5. lombok

### 5.1 介绍

Lombok是一个实用的Java类库，可以通过简单的注解来简化和消除一些必须有但显得很臃肿的Java代码。

![image-20221210164641266](assets/image-20221210164641266.png)

> 通过注解的形式自动生成构造器、getter/setter、equals、hashcode、toString等方法，并可以自动化生成日志变量，简化java开发、提高效率。

| **注解**              | **作用**                                                             |
| ------------------- | ------------------------------------------------------------------ |
| @Getter/@Setter     | 为所有的属性提供get/set方法                                                  |
| @ToString           | 会给类自动生成易阅读的  toString 方法                                           |
| @EqualsAndHashCode  | 根据类所拥有的非静态字段自动重写 equals 方法和  hashCode 方法                           |
| @Data               | 提供了更综合的生成代码功能（@Getter  + @Setter + @ToString + @EqualsAndHashCode） |
| @NoArgsConstructor  | 为实体类生成无参的构造器方法                                                     |
| @AllArgsConstructor | 为实体类生成除了static修饰的字段之外带有各参数的构造器方法。                                  |



### 5.2 使用

第1步：在pom.xml文件中引入依赖

```xml
<!-- 在springboot的父工程中，已经集成了lombok并指定了版本号，故当前引入依赖时不需要指定version -->
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
</dependency>
```

第2步：在实体类上添加注解

```java
import lombok.Data;

@Data
public class User {
    private Integer id;
    private String name;
    private Short age;
    private Short gender;
    private String phone;
}
```

> 在实体类上添加了@Data注解，那么这个类在编译时期，就会生成getter/setter、equals、hashcode、toString等方法。
> 
> ![image-20221210170733921](assets/image-20221210170733921.png)

说明：@Data注解中不包含全参构造方法，通常在实体类上，还会添加上：全参构造、无参构造

```java
import lombok.Data;

@Data //getter方法、setter方法、toString方法、hashCode方法、equals方法
@NoArgsConstructor //无参构造
@AllArgsConstructor//全参构造
public class User {
    private Integer id;
    private String name;
    private Short age;
    private Short gender;
    private String phone;
}
```



Lombok的注意事项：

- Lombok会在编译时，会自动生成对应的java代码
- 在使用lombok时，还需要安装一个lombok的插件（新版本的IDEA中自带）

![image-20221210165506359](assets/image-20221210165506359.png)

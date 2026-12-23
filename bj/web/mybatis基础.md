# Mybatis：

### 1、删除示例

- SQL语句

```mysql
-- 删除id=17的数据
delete from emp where id = 17;
```

> Mybatis框架让程序员更关注于SQL语句

- 接口方法

```java
@Mapper
public interface EmpMapper {
    /**
     * 根据id删除数据
     * @param id    用户id
     */
    @Delete("delete from emp where id = #{id}")//使用#{key}方式获取方法中的参数值
    public void delete(Integer id);

}
```

>  @Delete注解：用于编写delete操作的SQL语句
> 
>  如果mapper接口方法形参只有一个普通类型的参数，#{…} 里面的属性名可以随便写，如：#{id}、#{value}。但是建议保持名字一致。

### 2、预编译SQL

#### 2.1 介绍

预编译SQL有两个优势：

1. 性能更高
2. 更安全(防止SQL注入)

![image-20221210202222206](assets/image-20221210202222206.png)

> 性能更高：预编译SQL，编译一次之后会将编译后的SQL语句缓存起来，后面再次执行这条语句时，不会再次编译。（只是输入的参数不同）
> 
> 更安全(防止SQL注入)：将敏感字进行转义，保障SQL的安全性。



#### 2.2 SQL注入

SQL注入：是通过操作输入的数据来修改事先定义好的SQL语句，以达到执行代码对服务器进行攻击的方法。

> 由于没有对用户输入进行充分检查，而SQL又是拼接而成，在用户输入参数时，在参数中添加一些SQL关键字，达到改变SQL运行结果的目的，也可以完成恶意攻击。

#### 2.3 参数占位符

在Mybatis中提供的参数占位符有两种：${...} 、#{...}

* #{...}
  
  * 执行SQL时，会将#{…}替换为?，生成预编译SQL，会自动设置参数值
  * 使用时机：参数传递，都使用#{…}

* ${...}
  
  * 拼接SQL。直接将参数拼接在SQL语句中，存在SQL注入问题
  * 使用时机：如果对表名、列表进行动态设置时使用

> 注意事项：在项目开发中，建议使用#{...}，生成预编译SQL，防止SQL注入安全。

### 3、新增示例：

那要如何实现在插入数据之后返回所插入行的主键值呢？

* 默认情况下，执行插入操作时，是不会主键值返回的。如果我们想要拿到主键值，需要在Mapper接口中的方法上添加一个Options注解，并在注解中指定属性useGeneratedKeys=true和keyProperty="实体类属性名"

主键返回代码实现：

```java
@Mapper
public interface EmpMapper {

    //会自动将生成的主键值，赋值给emp对象的id属性
    @Options(useGeneratedKeys = true,keyProperty = "id")
    @Insert("insert into emp(username, name, gender, image, job, entrydate, dept_id, create_time, update_time) values (#{username}, #{name}, #{gender}, #{image}, #{job}, #{entrydate}, #{deptId}, #{createTime}, #{updateTime})")
    public void insert(Emp emp);

}
```

### 4、更新示例：

```java
@Mapper
public interface EmpMapper {
    /**
     * 根据id修改员工信息
     * @param emp
     */
    @Update("update emp set username=#{username}, name=#{name}, gender=#{gender}, image=#{image}, job=#{job}, entrydate=#{entrydate}, dept_id=#{deptId}, update_time=#{updateTime} where id=#{id}")
    public void update(Emp emp);

}
```

### 5、查询示例：

```java
@Mapper
public interface EmpMapper {
    @Select("select id, username, password, name, gender, image, job, entrydate, dept_id, create_time, update_time from emp where id=#{id}")
    public Emp getById(Integer id);
}
```

> 而在测试的过程中，我们会发现有几个字段(deptId、createTime、updateTime)是没有数据值的

原因如下：

* 实体类属性名和数据库表查询返回的字段名一致，mybatis会自动封装。
* 如果实体类属性名和数据库表查询返回的字段名不一致，不能自动封装。

解决方案：

1. 起别名
2. 结果映射
3. 开启驼峰命名

**开启驼峰命名(推荐)**：如果字段名与属性名符合驼峰命名规则，mybatis会自动通过驼峰命名规则映射

> 驼峰命名规则： abc_xyz => abcXyz
> 
> * 表中字段名：abc_xyz
> * 类中属性名：abcXyz

```properties
# 在application.properties中添加：
mybatis.configuration.map-underscore-to-camel-case=true
```

> 要使用驼峰命名前提是 实体类的属性 与 数据库表中的字段名严格遵守驼峰命名

### 6、条件查询：

* 方式一
  
  ```java
  @Mapper
  public interface EmpMapper {
      @Select("select * from emp " +
              "where name like '%${name}%' " +
              "and gender = #{gender} " +
              "and entrydate between #{begin} and #{end} " +
              "order by update_time desc")
      public List<Emp> list(String name, Short gender, LocalDate begin, LocalDate end);
  }
  ```
  
  > 以上方式注意事项：
  > 
  > 1. 方法中的形参名和SQL语句中的参数占位符名保持一致
  > 
  > 2. 模糊查询使用${...}进行字符串拼接，这种方式呢，由于是字符串拼接，并不是预编译的形式，所以效率不高、且存在sql注入风险。
- 方式二（解决SQL注入风险）
  
  - 使用MySQL提供的字符串拼接函数：concat('%' , '关键字' , '%')

```java
@Mapper
public interface EmpMapper {

    @Select("select * from emp " +
            "where name like concat('%',#{name},'%') " +
            "and gender = #{gender} " +
            "and entrydate between #{begin} and #{end} " +
            "order by update_time desc")
    public List<Emp> list(String name, Short gender, LocalDate begin, LocalDate end);

}

```

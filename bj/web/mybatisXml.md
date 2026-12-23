# Mybatis的XML配置文件：

## 2.1 XML配置文件规范

使用Mybatis的注解方式，主要是来完成一些简单的增删改查功能。如果需要实现复杂的SQL功能，建议使用XML来配置映射语句，也就是将SQL语句写在XML配置文件中。

在Mybatis中使用XML映射文件方式开发，需要符合一定的规范：

1. XML映射文件的名称与Mapper接口名称一致，并且将XML映射文件和Mapper接口放置在相同包下（同包同名）

2. XML映射文件的namespace属性为Mapper接口全限定名一致

3. XML映射文件中sql语句的id与Mapper接口中的方法名一致，并保持返回类型一致。

![image-20221212153529732](assets/image-20221212153529732.png)

> \<select>标签：就是用于编写select查询语句的。
> 
> - resultType属性，指的是查询返回的单条记录所封装的类型。





## 2.2 XML配置文件实现

第1步：创建XML映射文件

![image-20221212154908306](assets/image-20221212154908306.png)

![image-20221212155304635](assets/image-20221212155304635.png)

![image-20221212155544404](assets/image-20221212155544404.png)



第2步：编写XML映射文件

> xml映射文件中的dtd约束，直接从mybatis官网复制即可

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="">

</mapper>
```

配置：XML映射文件的namespace属性为Mapper接口全限定名

![image-20221212160316644](assets/image-20221212160316644.png)

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.itheima.mapper.EmpMapper">

</mapper>
```



配置：XML映射文件中sql语句的id与Mapper接口中的方法名一致，并保持返回类型一致

![image-20221212163528787](assets/image-20221212163528787.png)

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.itheima.mapper.EmpMapper">

    <!--查询操作-->
    <select id="list" resultType="com.itheima.pojo.Emp">
        select * from emp
        where name like concat('%',#{name},'%')
              and gender = #{gender}
              and entrydate between #{begin} and #{end}
        order by update_time desc
    </select>
</mapper>
```

> 运行测试类，执行结果：
> 
> ![image-20221212163719534](assets/image-20221212163719534.png)

## 2.3 MybatisX的使用

MybatisX是一款基于IDEA的快速开发Mybatis的插件，为效率而生。

MybatisX的安装：

![image-20221213120923252](assets/image-20221213120923252.png)

可以通过MybatisX快速定位：

![image-20221213121521406](assets/image-20221213121521406.png)

> MybatisX的使用在后续学习中会继续分享



学习了Mybatis中XML配置文件的开发方式了，大家可能会存在一个疑问：到底是使用注解方式开发还是使用XML方式开发？

> 官方说明：https://mybatis.net.cn/getting-started.html 

**结论：** 使用Mybatis的注解，主要是来完成一些简单的增删改查功能。如果需要实现复杂的SQL功能，建议使用XML来配置映射语句。



# 3. Mybatis动态SQL

## 3.1 什么是动态SQL

SQL语句会随着用户的输入或外部条件的变化而变化，我们称为：**动态SQL**。

## 3.2 动态SQL-if

`<if>`：用于判断条件是否成立。使用test属性进行条件判断，如果条件为true，则拼接SQL。

```xml
<if test="条件表达式">
   要拼接的sql语句
</if>
```

### 3.2.1 条件查询

示例：把SQL语句改造为动态SQL方式

- 原有的SQL语句

```xml
<select id="list" resultType="com.itheima.pojo.Emp">
        select * from emp
        where name like concat('%',#{name},'%')
              and gender = #{gender}
              and entrydate between #{begin} and #{end}
        order by update_time desc
</select>
```

- 动态SQL语句

```xml
<select id="list" resultType="com.itheima.pojo.Emp">
        select * from emp
        where

             <if test="name != null">
                 name like concat('%',#{name},'%')
             </if>
             <if test="gender != null">
                 and gender = #{gender}
             </if>
             <if test="begin != null and end != null">
                 and entrydate between #{begin} and #{end}
             </if>

        order by update_time desc
</select>
```

测试方法：

```java
@Test
public void testList(){
    //性别数据为null、开始时间和结束时间也为null
    List<Emp> list = empMapper.list("张", null, null, null);
    for(Emp emp : list){
        System.out.println(emp);
    }
}
```

> 执行的SQL语句： 
> 
> ![image-20221213140353285](assets/image-20221213140353285.png)



**小结**

- `<if>`
  
  - 用于判断条件是否成立，如果条件为true，则拼接SQL
  
  - 形式：
    
    ```xml
    <if test="name != null"> … </if>
    ```

- `<where>`
  
  - where元素只会在子元素有内容的情况下才插入where子句，而且会自动去除子句的开头的AND或OR

- `<set>`
  
  - 动态地在行首插入 SET 关键字，并会删掉额外的逗号。（用在update语句中）
    
    

## 3.3 动态SQL-foreach

SQL语句：

```mysql
delete from emp where id in (1,2,3);
```

Mapper接口：

```java
@Mapper
public interface EmpMapper {
    //批量删除
    public void deleteByIds(List<Integer> ids);
}
```

XML映射文件：

- 使用`<foreach>`遍历deleteByIds方法中传递的参数ids集合

```xml
<foreach collection="集合名称" item="集合遍历出来的元素/项" separator="每一次遍历使用的分隔符" 
         open="遍历开始前拼接的片段" close="遍历结束后拼接的片段">
</foreach>
```

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.itheima.mapper.EmpMapper">
    <!--删除操作-->
    <delete id="deleteByIds">
        delete from emp where id in
        <foreach collection="ids" item="id" separator="," open="(" close=")">
            #{id}
        </foreach>
    </delete>
</mapper> 
```

> ![image-20221213165710141](assets/image-20221213165710141.png)

> 执行的SQL语句：
> 
> ![image-20221213164957636](assets/image-20221213164957636.png)





## 3.4 动态SQL-sql&include

问题分析：

- 在xml映射文件中配置的SQL，有时可能会存在很多重复的片段，此时就会存在很多冗余的代码

![](assets/image-20220901182204358.png)

![](assets/image-20220901182249421.png)

我们可以对重复的代码片段进行抽取，将其通过`<sql>`标签封装到一个SQL片段，然后再通过`<include>`标签进行引用。

- `<sql>`：定义可重用的SQL片段

- `<include>`：通过属性refid，指定包含的SQL片段

![image-20221213171244796](assets/image-20221213171244796.png)

SQL片段： 抽取重复的代码

```xml
<sql id="commonSelect">
     select id, username, password, name, gender, image, job, entrydate, dept_id, create_time, update_time from emp
</sql>
```

然后通过`<include>` 标签在原来抽取的地方进行引用。操作如下：

```xml
<select id="list" resultType="com.itheima.pojo.Emp">
    <include refid="commonSelect"/>
    <where>
        <if test="name != null">
            name like concat('%',#{name},'%')
        </if>
        <if test="gender != null">
            and gender = #{gender}
        </if>
        <if test="begin != null and end != null">
            and entrydate between #{begin} and #{end}
        </if>
    </where>
    order by update_time desc
</select>
```

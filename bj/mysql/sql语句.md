# 四种SQL语句

## 一、DDL：

#### 1. 数据库：

- show databases；查询所有数据库
- select database()；查询当前数据库
- create database [if not exists] 数据库名 [default charset 字符集] [collate 排序规则]；创建
- drop database [if exists] 数据库名； 删除 
- use 数据库名； 使用

#### 2. 表操作：

- show tables；查询所有表
- create table 表名（字段、字段类型、字段、字段类型）； 创建表
- desc 表名； 查询表结构
- show create table 表名；查询指定表
- alter table 表名 add/modify/drop/rename to 字段名；修改表
- alter table 表名 change 旧字段名 新字段名 类型（长度）[comment 注释][约束]；修改字段名和字段类型
- drop table 表名；删除表

## 二、DML：

#### 1.添加数据：

- insert into 表名(字段1，字段2，...) values (值1，值2，...)[，(值1，值2，...)...]；给指定字段添加数据
- insert into 表名 values (值1，值2，...)；给全部字段添加数据

#### 2.修改数据：

- update 表名 set 字段1=值1，字段2=值2，...[where 条件]；

#### 3.删除数据：

- delete from 表名 [where 条件]；

## 三、DQL：

#### 1.查询语句：

select 
        字段列表
from
        表名列表
where
        条件列表
group by
        分组字段列表
having
        分组后条件列表
limit
        分页参数

#### 2.基础查询：

- select  [distinct] 字段1 [ as 别名1 ]，字段2 [ 别名2 ] ... from 表名；

- select * from 表名；

#### 3.条件查询：

- select 字段 from表名 where 条件；

#### 4.聚合函数：

- select 聚合函数（字段列表）from 表名；

| 函数    | 功能   |
| ----- | ---- |
| count | 统计数量 |
| max   | 最大值  |
| min   | 最小值  |
| avg   | 平均值  |
| sum   | 求和   |

### 5.分组查询：

- select 字段 from 表名 [ where 条件 ] <mark>group by</mark> 分组字段名 [ having 分组后过滤的条件 ]；  
  
  

  **注意：**
  where与having区别

1. 执行时机不同:where是分组之前进行过滤，不满足where条件，不参与分组;而having是分组
   之后对结果进行过滤。
2. 判断条件不同:where不能对聚合函数进行判断，而having可以。

### 6.排序查询：

- select 字段  from 表名<mark> order by </mark>字段1 排序方式1，字段2 排序方式2；

- 排序方式
  asc：升序（默认值）
  desc：降序

### 7. 分页查询：

- select 字段 from 表名 <mark>limit</mark> 起始索引，查询记录数；
  **注意事项:**
  
  - 起始索引从o开始，起始索引= ( 查询页码  -  1 ) * 每页显示记录数。
  
  - 分页查询是数据库的方言，不同的数据库有不同的实现，MySQL中是LIMIT。
  
  - 如果查询的是第一页数据，起始索引可以省略，直接简写为 limit 10。

## 四、DCL:

#### 1.用户管理：

- select * from mysql.user；   查询用户

- create user '用户名' @ '主机名' identified by '密码'；  创建用户

- alter user '用户名' @ '主机名' identified with mysql_native_password by '新密码'；  修改用户密码

- drop user '用户名' @ '主机名'；  删除用户

#### 2.权限控制：

- grant 权限列表 on 数据库名.表名 to '用户名' @ '主机名';   授予用户权限

- revoke 权限列表 on 数据库名.表名 from '用户名' @ '主机名';   撤销用户权限

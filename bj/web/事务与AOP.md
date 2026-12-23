## 1、事务

### 1.1Transactional注解：

> @Transactional作用：就是在当前这个方法执行开始之前来开启事务，方法执行完毕之后提交事务。如果在这个方法执行的过程当中出现了异常，就会进行事务的回滚操作。
> 
> @Transactional注解：我们一般会在业务层当中来控制事务，因为在业务层当中，一个业务功能可能会包含多个数据访问的操作。在业务层来控制事务，我们就可以将多个数据访问操作控制在一个事务范围内。

### 1.2事务进阶：

@Transactional注解当中的两个常见的属性：
   1. 异常回滚的属性：rollbackFor

2. 事务传播行为：propagation

#### 1.2.1rollbackFor

默认情况下，只有出现RuntimeException(运行时异常)才会回滚事务。假如我们想让所有的异常都回滚，需要来配置@Transactional注解当中的rollbackFor属性，通过rollbackFor这个属性可以指定出现何种异常类型回滚事务。

```java
@Transactional(rollbackFor=Exception.class)
```

#### 1.2.2propagetion

这个属性是用来配置事务的传播行为的。

| **属性值**       | **含义**                             |
| ------------- | ---------------------------------- |
| REQUIRED      | 【默认值】需要事务，有则加入，无则创建新事务             |
| REQUIRES_NEW  | 需要新事务，无论有无，总是创建新事务                 |
| SUPPORTS      | 支持事务，有则加入，无则在无事务状态中运行              |
| NOT_SUPPORTED | 不支持事务，在无事务状态下运行,如果当前存在已有事务,则挂起当前事务 |
| MANDATORY     | 必须有事务，否则抛异常                        |
| NEVER         | 必须没事务，否则抛异常                        |
| …             |                                    |

> 对于这些事务传播行为，我们只需要关注以下两个就可以了：
> 
> 1. REQUIRED（默认值）
> 2. REQUIRES_NEW ：当我们不希望事务之间相互影响时，可以使用该传播行为。比如：下订单前需要记录日志，不论订单保存成功与否，都需要保证日志记录能够记录成功。

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)//事务传播
行为：不论是否有事务，都新建事务

```

## 2、AOP

#### 2.1AOP概述：

Aspect Oriented Programming，面向切面编程。

AOP 想解决“公共功能和业务代码混在一起”的问题，而 Spring AOP 底层主要通过动态代理来实现。
业务代码只负责业务，公共功能交给 AOP。

```flowchart
公共功能
                       ↓
              ┌────────────────┐
              │      日志       │
              │      权限       │
              │      事务       │
              └────────────────┘
                       ↓
       ┌────────┬────────┬────────┐
       ↓        ↓        ↓        ↓
     login     add     delete    update
       ↓        ↓        ↓        ↓
              核心业务
```

#### 2.2AOP快速入门：

1. 导入依赖：在pom.xml中导入AOP的依赖

```xml
 <!-- AOP依赖（Spring Boot 4 起 spring-boot-starter-aop 已重命名为 spring-boot-starter-aspectj） -->
 <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-aspectj</artifactId>
 </dependency>
```

2. 编写AOP程序：针对于特定方法根据业务需要进行编程

    示例：

```java
@Component
@Aspect //当前类为切面类
@Slf4j
public class TimeAspect {

    @Around("execution(* com.itheima.service.*.*(..))") 
    public Object recordTime(ProceedingJoinPoint pjp) throws Throwable {
        //记录方法执行开始时间
        long begin = System.currentTimeMillis();

        //执行原始方法
        Object result = pjp.proceed();

        //记录方法执行结束时间
        long end = System.currentTimeMillis();

        //计算方法执行耗时
        log.info(pjp.getSignature()+"执行耗时: {}毫秒",end-begin);

        return result;
    }
}
```

#### 2.3通知类型：

- @Around：环绕通知，此注解标注的通知方法在目标方法前、后都被执行

- @Before：前置通知，此注解标注的通知方法在目标方法前被执行

- @After ：后置通知，此注解标注的通知方法在目标方法后被执行，无论是否有异常都会执行

- @AfterReturning ： 返回后通知，此注解标注的通知方法在目标方法后被执行，有异常不会执行

- @AfterThrowing ： 异常后通知，此注解标注的通知方法发生异常后执行

#### 2.4通知顺序：

通知的执行顺序主要知道两点即可：

1. 不同的切面类当中，默认情况下通知的执行顺序是与切面类的类名字母排序是有关系的

2. 可以在切面类上面加上@Order注解，来控制不同的切面类通知的执行顺序

#### 2.5切入点表达式：

1. execution(……)：根据方法的签名来匹配
2. @annotation(……) ：根据注解匹配

##### 2.5.1execution

语法：execution(访问修饰符? 返回值 包名.类名.?方法名(方法参数) throws 异常?)

可以使用通配符描述切入点

- *：单个独立的任意符号，可以通配任意返回值、包名、类名、方法名、任意类型的一个参数，也可以通配包、类、方法名的一部分

- .. ：多个连续的任意符号，可以通配任意层级的包，或任意类型、任意个数的参数

示例：

```java
//匹配DeptServiceImpl类中以find开头的方法
execution(* com.itheima.service.impl.DeptServiceImpl.find*(..))
```

#### 2.5.2 @annotation

概述：如果我们要匹配多个无规则的方法，比如：list()和 delete()这两个方法。这个时候我们基于execution这种切入点表达式来描述就不是很方便了我们可以借助于另一种切入点表达式annotation来描述这一类的切入点，从而来简化切入点表达式的书写。

实现步骤：

1. 编写自定义注解
2. 在业务类要做为连接点的方法上添加自定义注解
   
   

**自定义注解**：MyLog

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface MyLog {
}
```

**业务类**：DeptServiceImpl

```java
@Slf4j
@Service
public class DeptServiceImpl implements DeptService {
    @Autowired
    private DeptMapper deptMapper;

    @Override
    @MyLog //自定义注解（表示：当前方法属于目标方法）
    public List<Dept> list() {
        List<Dept> deptList = deptMapper.list();
        //模拟异常
        //int num = 10/0;
        return deptList;
    }

    @Override
    @MyLog  //自定义注解（表示：当前方法属于目标方法）
    public void delete(Integer id) {
        //1. 删除部门
        deptMapper.delete(id);
    }
}
```

**切面类**

```java
@Slf4j
@Component
@Aspect
public class MyAspect6 {
    //针对list方法、delete方法进行前置通知和后置通知

    //前置通知
    @Before("@annotation(com.itheima.anno.MyLog)")
    public void before(){
        log.info("MyAspect6 -> before ...");
    }

    //后置通知
    @After("@annotation(com.itheima.anno.MyLog)")
    public void after(){
        log.info("MyAspect6 -> after ...");
    }
}
```

#### 2.6连接点：

对于@Around通知，获取连接点信息只能使用ProceedingJoinPoint类型

对于其他四种通知，获取连接点信息只能使用JoinPoint，它是ProceedingJoinPoint的父类型

示例代码：

```java
@Slf4j
@Component
@Aspect
public class MyAspect7 {

    @Pointcut("@annotation(com.itheima.anno.MyLog)")
    private void pt(){}

    //前置通知
    @Before("pt()")
    public void before(JoinPoint joinPoint){
        log.info(joinPoint.getSignature().getName() + " MyAspect7 -> before ...");
    }

    //环绕通知
    @Around("pt()")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        //获取目标类名
        String name = pjp.getTarget().getClass().getName();
        log.info("目标类名：{}",name);

        //目标方法名
        String methodName = pjp.getSignature().getName();
        log.info("目标方法名：{}",methodName);

        //获取方法执行时需要的参数
        Object[] args = pjp.getArgs();
        log.info("目标方法参数：{}", Arrays.toString(args));

        //执行原始方法
        Object returnValue = pjp.proceed();

        return returnValue;
    }
}

```

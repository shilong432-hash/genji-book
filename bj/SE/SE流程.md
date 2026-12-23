### 1、什么是方法重载？

一个方法名，对应多个不同参数版本的方法。

示例：

```java
public class Test {

    public void add(int a, int b) {
        System.out.println(a + b);
    }

    public void add(int a, int b, int c) {
        System.out.println(a + b + c);
    }
}
```

### 2、反射到底会不会永久修改.class文件中的内容

不会，
反射流程：

```
.class 文件
    ↓ 加载
JVM运行时的Class对象
    ↓
静态字段 school = "清华大学"
    ↓ 反射修改
school = "北京大学"
    ↓
程序继续运行期间
一直是 "北京大学"
    ↓
JVM结束
    ↓
运行时修改消失
    ↓
下一次启动
    ↓
重新从 .class 加载
    ↓
school = "清华大学"
```

**总结**：反射操作的是 JVM 运行时的数据，而不是直接修改磁盘上的 `.class` 字节码文件。

### 3、反射是什么？

反射不是复制一份对象来操作，而是拿到类的运行时信息，然后可以利用这些信息直接操作真实的类成员或真实的对象。

不过有一个例外值得先记住：
**反射也可以修改某些“类级别”的东西，例如静态字段；但那仍然不是修改 `.class` 文件本身，而是修改 JVM 运行时中的类状态。**

### 4、子类的每个构造方法中均有默认的super()，调用父类的空参构造。包括子类中的有参构造吗？

每个子类构造方法第一行，默认都是 super()；无论这个构造方法有没有参数。
除非你自己写了 super(...)，否则编译器就尝试调用父类无参构造。

### 5、什么是匿名内部类？

#### 1. 先不用匿名内部类

你有一个接口：

```java
    interface Swim {
        public abstract void swimming();
    }
```

```java
    假设现在有一个 `Person`：
    public class Person {
        public void goSwimming(Swim swim) {
            swim.swimming();
        }
    }
```

这里的 `goSwimming()` 要求你传入一个 `Swim`：
    Person person = new Person();

那么问题来了：

**我怎么创建一个 `Swim` 对象？**

因为：
    Swim swim = new Swim();

是不行的。

因为 `Swim` 是接口，不能直接 `new`。

#### 2. 最传统的方法：单独写一个实现类

```java
你可以专门创建一个类：
    class PersonSwim implements Swim {
        @Override
        public void swimming() {
            System.out.println("人游泳");
        }
    }
```

```java
然后：
    Person person = new Person();
    Swim swim = new PersonSwim();
    person.goSwimming(swim);
```

执行：
    人游泳

这当然没问题。

但是你仔细想一下：

**`PersonSwim` 这个类有必要存在吗？**

它就干了一件事情：
    @Override
    public void swimming() {
        System.out.println("人游泳");
    }

以后可能整个项目都不会再用到 `PersonSwim`。

那为了这么一点代码，专门创建：
    class PersonSwim implements Swim

是不是有点麻烦？

#### 3. 所以就出现了匿名内部类

```java
可以直接这样：
    Person person = new Person();
    Swim swim = new Swim() {
        @Override
        public void swimming() {
            System.out.println("人游泳");
        }
    };
    person.goSwimming(swim);
```

```java
这里最关键的是：
    new Swim() {
        @Override
        public void swimming() {
            System.out.println("人游泳");
        }
    };
```

你可以把它理解成：

> **“我现在临时创建一个实现了 `Swim` 的类，并且马上创建它的对象，我不想给这个类起名字。”**

所以它叫：

**匿名内部类**

如果只有一个抽象方法可以用Lambda表达式来写:

```java
Swim swim = () -> {
    System.out.println("人游泳");
};
```

### 4、list.of中of是什么方法

* `List.of()`：快速创建不可变 List。

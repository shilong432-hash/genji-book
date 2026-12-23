Java 里 `Map` 集合常见的遍历方法:
例：


```java
Map<String, Integer> map = new HashMap<>();

map.put("张三", 18);
map.put("李四", 20);
map.put("王五", 22);
```

 1、遍历 `entrySet()` —— key 和 value 一起遍历 

```java
这是实际开发中非常常见的一种：
    for (Map.Entry<String, Integer> entry : map.entrySet()) {
        String key = entry.getKey();
        Integer value = entry.getValue();
        System.out.println(key + " = " + value);
    }

可以简写：
    for (Map.Entry<String, Integer> entry : map.entrySet()) {
        System.out.println(entry.getKey() + " = " + entry.getValue());
    }

```

这里的：
    Map.Entry<String, Integer>

可以理解成 Map 里面的**一条键值对**。

比如：
    张三 -> 18

就是一个 `Entry`。

2、Java 8 的 `forEach()` —— Lambda 写法 

```java
现在开发中也非常常见：
    map.forEach((key, value) -> {
        System.out.println(key + " = " + value);
    });

如果只有一行，可以直接：
    map.forEach((key, value) -> System.out.println(key + " = " + value));

这里：
    (key, value) -> ...

就是 Lambda。
```



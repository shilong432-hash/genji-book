### 一、Lambda示例：

1、增强for遍历集合：

```java
List<String> list = Arrays.asList("Java", "Vue", "MySQL");

for (String s : list) {
    System.out.println(s);
}
```

2、Lambda遍历集合：

```java
list.forEach(s -> System.out.println(s));
```

### 二、Lambda 的基本语法


---------

常见写法如下：

| 写法    | 示例                           | 说明                |
| ----- | ---------------------------- | ----------------- |
| 无参数   | `() -> {}`                   | 没有参数              |
| 一个参数  | `x -> {}`                    | 一个参数时可省略括号        |
| 多个参数  | `(a, b) -> {}`               | 多个参数需要括号          |
| 单行语句  | `x -> System.out.println(x)` | 可省略大括号            |
| 单行返回值 | `(a, b) -> a + b`            | 可省略 `return` 和大括号 |
| 多行逻辑  | `x -> { return x * 2; }`     | 多行时通常需要大括号        |

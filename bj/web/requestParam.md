## 在向服务器发起请求后，在后端项目中接收不同请求参数：

### 1、简单参数：

```java
@GetMapping("/user")
public String user(
        @RequestParam String name,
        @RequestParam Integer age
) {
    System.out.println(name);
    System.out.println(age);

    return "success";
}
```

简写：

```java
@GetMapping("/user")
public String user(String name, Integer age) {
    return "success";
}
```

求参数名称和 Java 参数名称不一样时：

> @RequestParam中的required属性默认为true（默认值也是true），代表该请求参数必须传递，如果不传递将报错

```java
@GetMapping("/user")
public String user(
        @RequestParam("user_name") String name
) {
    return "success";
}
```

### 2、简单实体：

请求：

```http
GET /user?name=张三&age=18&phone=13800138000
```

java实体：

```java
public class User {
    private String name;
    private Integer age;
    private String phone;

    // getter / setter
}
```

controller：

```java
@GetMapping("/user")
public String user(User user) {

    System.out.println(user.getName());
    System.out.println(user.getAge());
    System.out.println(user.getPhone());

    return "success";
}
```

### 3、复杂实体：

请求：

```http
GET /user?name=张三&age=18&address.province=广东&address.city=深圳
```

java实体：

```java
public class User {

    private String name;
    private Integer age;

    private Address address;

    // getter / setter
}
```

address：

```java
public class Address {

    private String province;
    private String city;

    // getter / setter
}
```

controller：

```java
@GetMapping("/user")
public String user(User user) {

    System.out.println(user.getName());
    System.out.println(user.getAddress().getProvince());
    System.out.println(user.getAddress().getCity());

    return "success";
}
```

### 4、数组集合：

请求：

```http
GET /user?hobbies=篮球&hobbies=足球&hobbies=游戏
```

ArrayController：

```java
@GetMapping("/user")
public String user(String[] hobbies) {

    for (String hobby : hobbies) {
        System.out.println(hobby);
    }

    return "success";
}
```

ListCollectionController：

```java
@GetMapping("/user")
public String user(@RequestParam List<String> hobbies) {

    System.out.println(hobbies);

    return "success";
}
```

### 5、JSON对象：

请求：

```http
POST /user
Content-Type: application/json
```

Body：

```json
{
    "name": "张三",
    "age": 18,
    "phone": "13800138000"
}
```

Java：

```java
public class User {

    private String name;
    private Integer age;
    private String phone;

    // getter / setter
}
```

Controller：

> @RequestBody注解：将JSON数据映射到形参的实体类对象中（JSON中的key和实体类中的属性名保持一致）

```java
@PostMapping("/user")
public String user(@RequestBody User user) {

    System.out.println(user.getName());
    System.out.println(user.getAge());
    System.out.println(user.getPhone());

    return "success";
}
```

### 6、时间参数：

请求：

```http
GET /user?time=2000-01-01%2012:30:00
```

Controller：

```java
@GetMapping("/user")
public String user(
        @RequestParam //形参和请求参数一致时可省略
        @DateTimeFormat(pattern = "yyyy-MM-dd HH:mm:ss")
        LocalDateTime time
) {
    return "success";
}
```

### 7、路径参数：

请求：

```http
GET /user/100
GET /user/100/order/200
```

Controller：

```java
@GetMapping("/user/{id}")
public String user(@PathVariable Integer id) {

    System.out.println(id);

    return "success";
}
```

多个路径参数：

```java
@GetMapping("/user/{userId}/order/{orderId}")
public String order(
        @PathVariable Integer userId,
        @PathVariable Integer orderId
) {

    System.out.println(userId);
    System.out.println(orderId);

    return "success";
}
```

### 表

| 参数类型   | HTTP中的位置 | Spring Boot接收方式                 | 示例                    |
| ------ | -------- | ------------------------------- | --------------------- |
| 普通查询参数 | URL `?`  | `@RequestParam`                 | `?name=张三`            |
| 简单实体   | URL参数/表单 | `User user` / `@ModelAttribute` | `?name=张三&age=18`     |
| 复杂实体   | URL参数/表单 | `User user`                     | `address.city=深圳`     |
| 数组     | URL参数    | `@RequestParam String[]`        | `?ids=1&ids=2`        |
| List   | URL参数    | `@RequestParam List<Integer>`   | `?ids=1&ids=2`        |
| JSON对象 | Body     | `@RequestBody User`             | `{...}`               |
| JSON数组 | Body     | `@RequestBody List<User>`       | `[{...},{...}]`       |
| 时间     | URL参数    | `@RequestParam LocalDate`       | `?date=2026-08-19`    |
| JSON时间 | Body     | `@RequestBody` + `@JsonFormat`  | `"date":"2026-08-19"` |
| 路径参数   | URL路径    | `@PathVariable`                 | `/user/100`           |
| 请求头    | Header   | `@RequestHeader`                | `Authorization: xxx`  |
| Cookie | Cookie   | `@CookieValue`                  | `token=xxx`           |
| 表单     | Body     | `@RequestParam` / 实体            | `name=张三&age=18`      |
| 文件     | Body     | `MultipartFile`                 | `file=xxx.jpg`        |

### 流程图：

```java
                    HTTP请求
                       │
        ┌──────────────┼──────────────────────────┐
        │              │                          │
       URL           Header                     Body
        │              │                          │
   ┌────┴────┐         │                     ┌────┴────────┐
   │         │         │                     │             │
路径参数    查询参数    请求头              JSON         表单/文件
   │         │         │                     │             │
   ↓         ↓         ↓                     ↓             ↓
@PathVariable @RequestParam @RequestHeader @RequestBody MultipartFile
```

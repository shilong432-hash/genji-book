# 一、会话技术：

## 1、Cookie（客户端会话跟踪技术）数据存储在客户端浏览器当中：

1、cookie特点：

- 服务器会 自动 的将 cookie 响应给浏览器。

- 浏览器接收到响应回来的数据之后，会 自动 的将 cookie 存储在浏览器本地。

- 在后续的请求当中，浏览器会 自动 的将 cookie 携带到服务器端。
  
  

2、cookie 是 HTTP 协议当中所支持的技术，而各大浏览器厂商都支持了这一标准。在 HTTP协议官方给我们提供了一个响应头和请求头：

- 响应头 Set-Cookie ：设置Cookie数据的

- 请求头 Cookie：携带Cookie数据的
  
  

3、**优缺点**

* 优点：HTTP协议中支持的技术（像Set-Cookie 响应头的解析以及 Cookie 请求头数据的携带，都是浏览器自动进行的，是无需我们手动操作的）
* 缺点：
  * 移动端APP(Android、IOS)中无法使用Cookie
  * 不安全，用户可以自己禁用Cookie
  * Cookie不能跨域

## 2. Session（服务端会话跟踪技术）数据存储在储在服务端

1、**优缺点**

* 优点：Session是存储在服务端的，安全

* 缺点：
  
  * 服务器集群环境下无法直接使用Session
  * 移动端APP(Android、IOS)中无法使用Cookie
  * 用户可以自己禁用Cookie
  * Cookie不能跨域
  
  > PS：Session 底层是基于Cookie实现的会话跟踪，如果Cookie不可用，则该方案，也就失效了。

2、使用：
在java Web 中，通常通过 `HttpServletRequest` 获取 Session，再使用 `setAttribute()` 和 `getAttribute()` 存取数据。

```java
// 获取当前请求对应的 Session
HttpSession session = request.getSession();

// 保存短信验证码
session.setAttribute("code", "123456");

// 保存登录用户信息
session.setAttribute("user", user);
```

## 3. 令牌技术：

### 1、优缺点

* 优点：
  * 支持PC端、移动端
  * 解决集群环境下的认证问题
  * 减轻服务器的存储压力（无需在服务器端存储）
* 缺点：需要自己实现（包括令牌的生成、令牌的传递、令牌的校验）

### 2、 JWT令牌

前面我们介绍了基于令牌技术来实现会话追踪。这里所提到的令牌就是用户身份的标识，其本质就是一个字符串。令牌的形式有很多，我们使用的是功能强大的 JWT令牌。

#### 2.1 介绍

JWT全称：JSON Web Token （官网：https://jwt.io/）

* 定义了一种简洁的、自包含的格式，用于在通信双方以json数据格式安全的传输信息。由于数字签名的存在，这些信息是可靠的。
  
  > 简洁：是指jwt就是一个简单的字符串。可以在请求参数或者是请求头当中直接传递。自包含：指的是jwt令牌，看似是一个随机的字符串，但是我们是可以根据自身的需求在jwt令牌中存储自定义的数据内容。如：可以直接在jwt令牌中存储用户的相关信息。简单来讲，jwt就是将原始的json数据格式进行了安全的封装，这样就可以直接基于jwt在通信双方安全的进行信息传输了。

JWT的组成： （JWT令牌由三个部分组成，三个部分之间使用英文的点来分割）

* 第一部分：Header(头）， 记录令牌类型、签名算法等。 例如：{"alg":"HS256","type":"JWT"}

* 第二部分：Payload(有效载荷），携带一些自定义信息、默认信息等。 例如：{"id":"1","username":"Tom"}

* 第三部分：Signature(签名），防止Token被篡改、确保安全性。将header、payload，并加入指定秘钥，通过指定签名算法计算而来。
  
  > 签名的目的就是为了防jwt令牌被篡改，而正是因为jwt令牌最后一个部分数字签名的存在，所以整个jwt 令牌是非常安全可靠的。一旦jwt令牌当中任何一个部分、任何一个字符被篡改了，整个令牌在校验的时候都会失败，所以它是非常安全可靠的

![image-20230106085442076](assets/image-20230106085442076.png)

#### 2.2 生成和校验

要想使用JWT令牌，需要先引入JWT的依赖：

```xml
<!-- JWT依赖-->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt</artifactId>
    <version>0.13.0</version>
</dependency>
```

> 在引入完JWT来赖后，就可以调用工具包中提供的API来完成JWT令牌的生成和校验
> 
> 工具类：Jwts



```java
public class JwtUtils {
    private static String signKey = "genji66666666666666666666666666666666666666666666";
    private static Long expire = 3600L * 24 * 1000;

    /**
     * 将字符串密钥转为 SecretKey。
     * jjwt 0.12+ 不再接受 String 直接签名，需转为 Key 对象。
     * 当密钥小于32字节时，使用SecretKeySpec()方法，也兼容大于32字节的情况   ,密钥太小也不行
     */
    // private static SecretKey getSecretKey() {
    //     return new SecretKeySpec(signKey.getBytes(StandardCharsets.UTF_8), "HmacSHA256");
    // }

    // 当密钥大于32字节时，使用Keys.hmacShaKeyFor()方法
    private static SecretKey getSecretKey() {
        return Keys.hmacShaKeyFor(signKey.getBytes(StandardCharsets.UTF_8));
    }


    /**
     * 生成JWT令牌
     *
     * @param claims 自定义负载数据，如用户 id、用户名等
     * @return 签名后的 JWT 字符串
     */
    public static String generateJwt(Map<String, Object> claims) {
        return Jwts.builder() // 1. 创建 JWT 构建器，用于组装 Header、Payload 并签名
                .claims(claims) // 2. 设置 Payload：写入自定义声明（claims），即业务数据
                .expiration(new Date(System.currentTimeMillis() + expire)) // 3. 设置过期时间：当前时间 + expire（24 小时），到期后令牌失效
                .signWith(getSecretKey()) // 4. 使用 HMAC-SHA256 密钥对 Header + Payload 签名，防止篡改
                .compact(); // 5. 将 Header、Payload、Signature 三部分 Base64 编码并拼接为最终 JWT 字符串
    }

    /**
     * 解析JWT令牌
     *
     * @param jwt JWT令牌
     * @return JWT第二部分负载 payload 中存储的内容
     */
    public static Claims parseJWT(String jwt) {
        return Jwts.parser() // 1. 创建 JWT 解析器构建器
                .verifyWith(getSecretKey()) // 2. 设置验签密钥，解析时会校验签名是否合法
                .build() // 3. 构建解析器实例
                .parseSignedClaims(jwt) // 4. 解析 JWT 并验证签名，失败则抛出异常（如过期、被篡改）
                .getPayload(); // 5. 获取 Payload 部分（Claims），可从中读取用户 id 等信息
    }
}

```

# 二、Filter和Interceptor

## 1、过滤器Filter：

使用：

1. 定义一个类，实现 Filter 接口，并重写其所有方法。

2. Filter类上加 @WebFilter 注解，配置拦截资源的路径。引导类上加@ServletComponentScan 开启Servlet组件支持。

示例：

```java
@WebFilter(urlPatterns = "/*") //配置过滤器要拦截的请求路径（ /* 表示拦截浏览器的所有请求 ）
public class DemoFilter implements Filter {
    @Override //初始化方法, 只调用一次
    public void init(FilterConfig filterConfig) throws ServletException {
        System.out.println("init 初始化方法执行了");
    }

    @Override //拦截到请求之后调用, 调用多次
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
        System.out.println("Demo 拦截到了请求...放行前逻辑");
        //放行
        chain.doFilter(request,response);
    }

    @Override //销毁方法, 只调用一次
    public void destroy() {
        System.out.println("destroy 销毁方法执行了");
    }
}
```

## 2、拦截器Interceptor

使用：

1. 定义拦截器

2. 注册配置拦截器

示例：

```java
//自定义拦截器
@Component
public class LoginCheckInterceptor implements HandlerInterceptor {
    //目标资源方法执行前执行。 返回true：放行    返回false：不放行
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        System.out.println("preHandle .... ");

        return true; //true表示放行
    }

    //目标资源方法执行后执行
    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView) throws Exception {
        System.out.println("postHandle ... ");
    }

    //视图渲染完毕后执行，最后执行
    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {
        System.out.println("afterCompletion .... ");
    }
}
```

> 注意：
> 
> ​ preHandle方法：目标资源方法执行前执行。 返回true：放行 返回false：不放行
> 
> ​ postHandle方法：目标资源方法执行后执行
> 
> ​ afterCompletion方法：视图渲染完毕后执行，最后执行



 **注册配置拦截器**：实现WebMvcConfigurer接口，并重写addInterceptors方法

```java
@Configuration  
public class WebConfig implements WebMvcConfigurer {

    //拦截器对象
    @Autowired
    private LoginCheckInterceptor loginCheckInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        //注册自定义拦截器对象
        registry.addInterceptor(loginCheckInterceptor)
                .addPathPatterns("/**")//设置拦截器拦截的请求路径（ /** 表示拦截所有请求）
                .excludePathPatterns("/login");//设置不拦截的请求路径
    }
}
```

# 三、异常处理

定义全局异常处理器：

- 定义一个类，在类上加上一个注解@RestControllerAdvice，加上这个注解就代表我们定义了一个全局异常处理器。

- 在全局异常处理器当中，需要定义一个方法来捕获异常，在这个方法上需要加上注解@ExceptionHandler。通过@ExceptionHandler注解当中的value属性来指定我们要捕获的是哪一类型的异常。

示例：

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    //处理异常
    @ExceptionHandler(Exception.class) //指定能够处理的异常类型
    public Result ex(Exception e){
        e.printStackTrace();//打印堆栈中的异常信息

        //捕获到异常之后，响应一个标准的Result
        return Result.error("对不起,操作失败,请联系管理员");
    }
}
```

> @RestControllerAdvice = @ControllerAdvice + @ResponseBody
> 
> 处理异常的方法返回值会转换为json后再响应给前端



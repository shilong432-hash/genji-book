### 1、下载redis图形化工具：

 [Releases · qishibo/AnotherRedisDesktopManager · GitHub](https://github.com/qishibo/AnotherRedisDesktopManager/releases)
 redis用户名：default

### 2、清华大学镜像站：

 [Ubuntu | 镜像站使用帮助 | 清华大学开源软件镜像站 | Tsinghua Open Source Mirror](https://mirrors.tuna.tsinghua.edu.cn/help/ubuntu/)

### 3、安装ssh和redis：

- sudo apt update

- ssh：sudo apt install openssh-server
  获取ip：ip addr/hostname -I
  ssh连接：ssh genji@192.168. ~~

- redis：sudo apt install redis-server
  1、启动：sudo systemctl start redis-server
  2、查看状态：sudo systemctl status redis-server
  3、设置开机自启：sudo systemctl enable redis-server
  4、查看redis实际使用端口：sudo ss -lntp | grep redis
  5、打开redis配置文件：sudo nano /etc/redis/redis.conf
  
  - nano搜索下一个：ALT+W、Esc+w
  
  - 搜索上一个：ALT+Q
  
  - 查看配置信息：  (更改配置后，重启redis)
    bind 127.0.0.1 -::1 ->bind 127.0.0.1 192.168.75.128
    port 6379
    protected-mode yes
    #requirepass foobared  ->requirepass 123456

       6、重启redis：sudo systemctl restart redis-server
       7、本机测试redis：redis-cli -h 127.0.0.1 -p 6379;
       本机局域网测试：redis-cli -h 192.168.75.128 -p 6379 ping;
       8、输入密码：AUTH "123456"  
       如果你没有设置密码，就直接执行 `PING`，应该返回 `PONG`。
       9、Windows测试连接：Test-NetConnection 192.168.75.128 -Port 6379 
       

### 4、redis的java客户端配置：

1、连接池依赖：

```xml
<dependency>
   <groupId>org.apache.commons</groupId>
   <artifactId>commons-pool2</artifactId>
</dependency>
```

2、application：

```yml
spring:
  data:
    redis:
      host: 192.168.75.128
      port: 6379
      password: 123456
      lettuce:
        pool:
          max-active: 8  #最大连接
          max-idle: 8   #最大空闲连接
          min-idle: 0   #最小空闲连接
          max-wait: 100ms #连接等待时间
```

## 获取依赖

Maven、Gradle等的二进制文件和依赖信息可以在 [http://search.maven.org](https://mvnrepository.com/search?q=com.github.wshunvx).

**最新版本:** [ ![Download](download.svg) ](https://mvnrepository.com/artifact/com.github.wshunvx)

运行前提:

如果你了解 [Spring cloud netflix](https://spring.io/projects/spring-cloud-netflix)，这会对你接下来了解本项目变得很容易；

本项目完全基于 Netflix 
```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>Hoxton.SR8</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

在开始前，对目录结构认识（多工程结构）:
* netflix_auth 鉴权中心
* netflix_common 通用模块
* netflix_dashboard 控制模块（服务调用者）
* netflix_netty_http 控制模块（服务提供者）
* netflix_server 注册中心
* netflix_zuul 网关路由总入口
* netflix_zuul_http 控制模块（服务提供者），保留netflix_netty_http所有功能为其额外定制
* webflux_adapter 实例依赖（webflux 模块, 遵循spring-boot-starter-webflux）
* webmvc_adapter 实例依赖（webmvc 模块, 遵循spring-boot-starter-web）
* pom.xml

以webmvc项目为例：
```xml
<dependency>
    <groupId>com.github.wshunvx</groupId>
    <artifactId>webmvc_adapter</artifactId>
    <version>1.x</version>
</dependency>
<dependency>
    <groupId>com.github.wshunvx</groupId>
    <artifactId>netflix_netty_http</artifactId>
    <version>1.x</version>
</dependency>
```
启动类添加注解:
```java
@WebmvcServer
@NettyHttpServer
@SpringBootApplication
public class HystrixApplication {

	public static void main(String[] args) {
		SpringApplication.run(HystrixApplication.class, args);
	}
}
```
## 启动你的实例

（假设你已经打包并运行了注册中心（进入netflix_server目录，使用mvn clean install，其他的就不多说了）

另外方便你快速看到效果，提供几个测试程序给你；

**前往用例:** [ 点我 ](https://github.com/wshunvx/captain-spring-demo)

```
$ http://localhost:8761/
$ name: wshunvx
$ password: QRVF68VKEV3B830V
```

进入控制台就说明你成功了:

（没有也没关系，联系我，尽快回复你）



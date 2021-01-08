## 注册中心（netflix_server）

请移步到netflix_server/./resources目录:

```ymal
security:
    user:
      name: wshunvx
      password: QRVF68VKEV3B830V
```

如果你只做内网部署，以上鉴权就够了，外网访问请替换鉴权方式：

```ymal
eureka:
  client:
    tls:
      enabled: true
```
[ 官方教程参照 ](https://docs.spring.io/spring-cloud-netflix/docs/2.2.5.RELEASE/reference/html/#authenticating-with-the-eureka-server)

关于CA证书示例：
```shell
[生成CA证书]
$ openssl genrsa 2048 > ca-key.pem
$ openssl req -new -x509 -nodes -days 3600 -key ca-key.pem -out ca.pem
[生成服务端证书]
$ openssl req -newkey rsa:2048 -days 3600 -nodes -keyout server-key.pem -out server-req.pem
$ openssl rsa -in server-key.pem -out server-key.pem
$ openssl x509 -req -in server-req.pem -days 3600 -CA ca.pem -CAkey ca-key.pem -set_serial 01 -out server-cert.pem
[生成客户端端证书]
$ openssl req -newkey rsa:2048 -days 3600 -nodes -keyout client-key.pem -out client-req.pem
$ openssl rsa -in client-key.pem -out client-key.pem
$ openssl x509 -req -in client-req.pem -days 3600 -CA ca.pem -CAkey ca-key.pem -set_serial 01 -out client-cert.pem
[验证证书]
openssl verify -CAfile ca.pem server-cert.pem client-cert.pem
```

聪明的你也许发现了application-test.yml中有段陌生配置：

```yaml
eureka:
  secret:
    seed: y2paX#huGp2&vPez54UMRVNyXvlbzT3/b80hLdpsS9%AOSrb4dK
```

它的作用是每个往注册中心注册示例的合法校验票据；
在生成RSA密钥时产生随机范围

### 示例注册流程

> 1. 从注册中心管理平台获取注册配置 [http://localhost:8761/#/clusterManagement](http://localhost:8761/#/clusterManagement)

```yml
eureka:
  instance:
    hostName: 127.0.0.1
    instanceId: "1000100110000001"
    metadataMap:
      zone: "1"
      secret: Ez4+2sWPylfb4zQWe54Mf7tRk2xaA4qjhZRygZFg7cvbMO8blOigZBvIR7DK0Ex4ebcFhiIJJrll4OIyC6FsugbBvuybZKIM9zq0U9a9D2vySETLZAMaoTS8yG/c9qBvXvXjuvhLi8HQ9ZFNJQ0me+UZGVywK/oGvxnJcndsTPk=
    appGroupName: localhost
  client:
    zone: "1"
    preferSameZoneEureka: true
    serviceUrl:
      defaultZone: http://user:password@localhost:8761/eureka # 替换此处
```

> 2. 将以上配置添加到你的实例中

在netflix_server中将会检测注册实例基本信息，包括IP、端口、主机名称等，你也可以自定义验证实例：

com.netflix.eureka.found.registry.ProvingInstanceRegistry.java

```java
public class ProvingInstanceRegistry extends InstanceRegistry implements ApplicationContextAware {
	...
	/**
	* 重写方法
	*/
	protected boolean verifyToInstanceIdAndHostName(final InstanceInfo info) {
		// 验证实例逻辑
	}
	...
}
```

建议你将验证的信息放在eureka.instance.metadataMap中，自定义metadata：

com.netflix.eureka.http.NettyHttpConfiguration.java

```java
public class NettyHttpConfiguration {
	...
	@Configuration(proxyBeanMethods = false)
	@ConditionalOnClass(EurekaClientConfig.class)
	static class EurekaClientConfiguration {
		/**
		* 重写方法
		*/
		@Bean(destroyMethod = "shutdown")
		@ConditionalOnMissingBean(value = ApplicationInfoManager.class, search = SearchStrategy.CURRENT)
		public EurekaClient eurekaClient(ApplicationInfoManager manager, EurekaClientConfig config) {
			Map<String, String> appMetadata = new HashMap<String, String>();
			appMetadata.put("name", "value");
			manager.registerAppMetadata(appMetadata);
			return new CloudEurekaClient(manager, config, this.optionalArgs, this.context);
		}
	}
	...
}
```


> 3. 将以上配置添加到你的实例中
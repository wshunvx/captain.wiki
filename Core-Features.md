## Configuration Management

动态配置服务可以以中心化、外部化和动态化的方式管理所有环境的应用配置和服务配置;

动态配置消除了配置变更时重新部署应用和服务的需要，让配置管理变得更加高效和敏捷;

配置中心化管理让实现无状态服务变得更简单，让服务的扩展变得更容易。

基于 [Spring cloud config](https://spring.io/projects/spring-cloud-config)

相关文档 [参照](https://docs.spring.io/spring-cloud-config/docs/2.2.5.RELEASE/reference/html/)

主要实现可视化动态操作配置。

## Flow Management

流量控制在网络传输中是一个常用的概念，它用于调整网络包的发送数据，从系统稳定性角度考虑，在处理请求的速度上，也有非常多的讲究；

任意时间到来的请求往往是随机不可控的，而系统的处理能力是有限的，我们需要根据系统的处理能力对流量进行控制；

配置流控规则 [http://localhost:8761/#/flowManagement](http://localhost:8761/#/flowManagement)

![流控规则](20210108163510.png)

1000(线程数量)，1(耗时秒)，1(循环次数)

![结果](20210108170023.png)

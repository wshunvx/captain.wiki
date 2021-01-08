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

Example for Maven:

```xml
<dependency>
    <groupId>com.netflix.zuul</groupId>
    <artifactId>zuul-core</artifactId>
    <version>2.1.5</version>
</dependency>
```
and for Gradle:

```
compile "com.netflix.zuul:zuul-core:2.1.5"
```

## Building

To checkout the source and build:

```
$ git clone git@github.com:Netflix/zuul.git
$ cd zuul/
$ ./gradlew build
```

To do a clean build:

```
$ ./gradlew clean build
```

## Running

You can run the [sample app](https://github.com/Netflix/zuul/tree/master/zuul-sample) with this command:

```
$ ./gradlew run
```



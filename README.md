# Servlet Gateway (Spring Boot 4.0 + Spring Cloud)

这是一个基于 **Spring Boot 4.0** 与 **Spring Cloud Gateway Server Web MVC**（Servlet 栈）的网关示例项目，并已启用 **虚拟线程（Virtual Threads）**。

## 技术栈

- Java 25
- Spring Boot `4.0.0`
- Spring Cloud `2025.1.0`
- Spring Cloud Gateway (Servlet): `spring-cloud-starter-gateway-server-webmvc`

## 关键配置

已在 `application.yml` 中开启虚拟线程：

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

## 快速启动

```bash
mvn spring-boot:run
```

启动后默认监听端口：`8080`

## 示例路由

项目内置了一个演示路由：

- `http://localhost:8080/httpbin/**` -> `https://httpbin.org/**`

例如：

```bash
curl "http://localhost:8080/httpbin/get?name=gateway"
```

## 健康检查

```bash
curl http://localhost:8080/actuator/health
```

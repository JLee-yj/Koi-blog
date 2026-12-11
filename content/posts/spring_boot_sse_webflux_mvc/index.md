---
title: "Spring Boot 对接大模型流式输出（SSE）实战：WebFlux 与 MVC 两种写法对比"
date: 2026-12-11T15:42:02+08:00
draft: false
categories: ["后端开发"]
tags: ["SSE", "Spring Boot", "WebFlux", "Spring MVC", "Java"]
summary: "对比 Spring Boot 中使用 WebFlux 与 Spring MVC (SseEmitter) 对接大模型流式输出（SSE）的两种实战写法，涵盖 WebClient 配置、连接生命周期管理及 Nginx 缓冲等生产环境避坑指南。"
---

---

## 一、核心架构差异

- **Spring WebFlux 方案（推荐）**：底层基于 Netty 非阻塞模型，可以直接将 `WebClient` 拿到的 `Flux` 响应式流透传给前端，全链路异步非阻塞，代码极其精简，且天然支持取消信号传播。
- **Spring MVC + `SseEmitter` 方案**：适合存量传统项目改造。在保留 Tomcat 等 Servlet 容器的前提下，额外引入 `WebClient` 请求上游，并通过 `SseEmitter` 桥接推送给前端。

---

## 二、准备工作：依赖与 `WebClient` 配置

### 1. Maven 依赖

- **如果是纯 WebFlux 项目**，只需引入：
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
```

- **如果是传统 Spring MVC 项目**，在保留 `spring-boot-starter-web` 的同时，额外引入 `spring-boot-starter-webflux`（仅用于使用 `WebClient`，Spring Boot 检测到两者共存时默认仍以 MVC 模式启动）：
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
```

### 2. 配置通用 `WebClient`

定义请求上游大模型接口的 `WebClient` Bean（两种写法共用）：

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.web.reactive.function.client.WebClient;

@Configuration
public class WebClientConfig {

    @Bean
    public WebClient llmWebClient() {
        return WebClient.builder()
                .baseUrl("https://api.openai.com/v1")
                .defaultHeader(HttpHeaders.AUTHORIZATION, "Bearer YOUR_API_KEY")
                .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                .build();
    }
}
```

---

## 三、方案一：Spring WebFlux 实现（全链路响应式）

在 WebFlux 中，无需手动管理线程池或连接生命周期。当浏览器主动关闭页面或点击“停止生成”断开连接时，取消信号会自动向上游传播，立即中断大模型生成，节省 Token 消耗。

```java
import lombok.RequiredArgsConstructor;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.MediaType;
import org.springframework.http.codec.ServerSentEvent;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Flux;

import java.util.Map;

@RestController
@RequiredArgsConstructor
public class WebFluxChatController {

    private final WebClient llmWebClient;

    @PostMapping(value = "/api/chat/flux", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<String>> chatStream(@RequestBody Map<String, Object> requestBody) {
        // 强制开启上游流式输出
        requestBody.put("stream", true);

        return llmWebClient.post()
                .uri("/chat/completions")
                .bodyValue(requestBody)
                .accept(MediaType.TEXT_EVENT_STREAM)
                .retrieve()
                // 使用 ServerSentEvent<String> 接收，确保按标准 SSE 协议完整分帧
                .bodyToFlux(new ParameterizedTypeReference<ServerSentEvent<String>>() {})
                // 遇到 [DONE] 标记时结束流，避免前端解析 JSON 报错
                .takeUntil(sse -> "[DONE]".equals(sse.data()))
                .filter(sse -> sse.data() != null && !"[DONE]".equals(sse.data()));
    }
}
```

---

## 四、方案二：Spring MVC + `SseEmitter` 实现

在传统 MVC 项目中，我们需要订阅 `WebClient` 返回的 `Flux`，并在回调中手动调用 `emitter.send()` 推送数据。

> **核心注意点**：必须将订阅返回的 `Disposable` 与 `SseEmitter` 的生命周期回调绑定。一旦前端主动断连或请求超时，立即调用 `subscription.dispose()` 切断上游连接，防止后台继续空跑扣费。

```java
import lombok.RequiredArgsConstructor;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.MediaType;
import org.springframework.http.codec.ServerSentEvent;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.reactive.function.client.WebClient;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;
import reactor.core.Disposable;

import java.io.IOException;
import java.util.Map;

@RestController
@RequiredArgsConstructor
public class MvcChatController {

    private final WebClient llmWebClient;

    @PostMapping(value = "/api/chat/mvc", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter chatStream(@RequestBody Map<String, Object> requestBody) {
        requestBody.put("stream", true);

        // 设置超时时间（例如 5 分钟），避免长文本生成过程中连接提前断开
        SseEmitter emitter = new SseEmitter(300_000L);

        Disposable subscription = llmWebClient.post()
                .uri("/chat/completions")
                .bodyValue(requestBody)
                .accept(MediaType.TEXT_EVENT_STREAM)
                .retrieve()
                .bodyToFlux(new ParameterizedTypeReference<ServerSentEvent<String>>() {})
                .subscribe(
                        sse -> {
                            try {
                                String data = sse.data();
                                if (data == null || "[DONE]".equals(data)) {
                                    return;
                                }
                                // 逐帧推送给前端
                                emitter.send(SseEmitter.event().data(data));
                            } catch (IOException e) {
                                // 客户端主动断开连接时会抛出 IOException
                                emitter.completeWithError(e);
                            }
                        },
                        error -> emitter.completeWithError(error),
                        () -> emitter.complete()
                );

        // 关键：绑定生命周期，确保客户端断开、超时或出错时及时取消上游请求
        emitter.onCompletion(subscription::dispose);
        emitter.onTimeout(() -> {
            subscription.dispose();
            emitter.complete();
        });
        emitter.onError(e -> subscription.dispose());

        return emitter;
    }
}
```

---

## 五、生产环境关键细节与避坑指南

### 1. 为什么用 `ServerSentEvent<String>` 而不是 `String.class`？
如果直接使用 `.bodyToFlux(String.class)`，框架只是按行读取原始文本。当大模型单次返回的 JSON 较长被 TCP 拆包，或内容包含多行换行符时，很容易拿到不完整的半截 JSON 字符串导致前端解析失败。使用 `ParameterizedTypeReference<ServerSentEvent<String>>` 可以让 Spring 严格按照 SSE 规范（`data:` 前缀与空行分隔符）进行完整分帧。

### 2. 接口为什么设计成 `POST` 请求？
AI 对话接口通常需要携带较长的上下文历史（`messages` 数组），URL 长度受限无法满足 `GET` 请求。因此前端在对接此类 `POST` 型 SSE 接口时，**不能使用浏览器原生的 `EventSource` API**（原生仅支持 `GET`），而应该使用原生 `fetch` + `ReadableStream` 或 `@microsoft/fetch-event-source` 库来消费流式数据。

---

## 六、总结

| 对比维度 | Spring WebFlux (`Flux`) | Spring MVC (`SseEmitter`) |
| :--- | :--- | :--- |
| **代码复杂度** | 极简，直接透传响应式流 | 需手动订阅并管理 `Disposable` 生命周期 |
| **并发吞吐量** | 高（少量 EventLoop 线程支撑海量长连接） | 中等（受限于 Servlet 异步线程与连接池配置） |
| **取消传播** | 前端断开自动中断上游请求 | 需显式绑定 `onCompletion` / `onTimeout` |
| **适用场景** | 新建 AI 网关、高并发流式代理服务 | 现有传统 Spring Boot Web 项目快速接入 |
---
title: "告别轮询！一文搞懂 SSE 及其在 Spring Boot 中的最佳实践"
date: 2026-12-10T20:33:17+08:00
draft: false
categories: ["后端开发"]
tags: ["SSE", "Spring Boot", "Java"]
summary: "深入解析 SSE 核心原理与协议规范，对比 HTTP 轮询与 WebSocket 选型，并提供 Spring Boot 中 SseEmitter、多用户定向推送、WebFlux 及生产环境避坑的最佳实践。"
---

## 一、SSE 核心原理与协议规范

### 1. 什么是 SSE？
SSE（Server-Sent Events，服务器发送事件）是 HTML5 规范的一部分，基于**标准 HTTP 协议**实现服务端向客户端**单向、持续推送数据**。

它的交互流程非常简洁：
1. 客户端发起一个普通的 HTTP GET 请求，表明自己希望接收事件流（请求头通常包含 `Accept: text/event-stream`）。
2. 服务端保持这个 HTTP 连接不关闭，并返回特殊的响应头。
3. 随后，服务端可以随时通过这个长连接向客户端源源不断地推送纯文本事件数据。

### 2. 关键响应头
服务端返回 SSE 响应时，核心响应头如下：

```http
Content-Type: text/event-stream;charset=UTF-8
Cache-Control: no-cache
Connection: keep-alive
```

- `Content-Type: text/event-stream`：告诉浏览器这是一个事件流，不要按普通响应一次性解析结束。
- `Cache-Control: no-cache`：禁止中间代理或浏览器缓存事件流。
- `Connection: keep-alive`：保持长连接不断开。

### 3. 数据报文格式
SSE 传输的是纯文本，每条消息由若干行字段组成，**消息之间以两个换行符 `\n\n` 分隔**。一个典型的事件报文如下：

```text
id: 1001
event: ai-chunk
retry: 3000
data: {"content": "你好，"}

id: 1002
event: ai-chunk
data: {"content": "我是 SSE！"}

: ping
```

4 个核心字段含义：
- `data:`：实际推送的数据内容。如果内容有多行，可以写多个 `data:` 行。
- `event:`：自定义事件类型（如 `ai-chunk`、`notice`）。如果不写，前端默认触发 `message` 事件。
- `id:`：当前事件的唯一标识。如果网络意外断开，浏览器重连时会自动在请求头中带上 `Last-Event-ID`，方便服务端做断点续传。
- `retry:`：告诉浏览器在连接断开后等待多少毫秒再自动重连。
- 以冒号 `:` 开头的行（如 `: ping`）是**注释行**，客户端会忽略它，但可以用来做心跳保活。

### 4. 原生自动重连
浏览器内置了 `EventSource` API，一旦因为网络波动导致连接断开，`EventSource` 会**自动尝试重连**，无需业务代码手动编写重连定时器。

---

## 二、HTTP 轮询 vs SSE vs WebSocket

在动手写代码前，先明确 SSE 的定位。并不是所有实时场景都该用 SSE，可以参考下表进行选型：

| 对比维度 | HTTP 短轮询 | SSE | WebSocket |
| :--- | :--- | :--- | :--- |
| **通信方向** | 客户端单向拉取 | **服务端单向推送** | **全双工双向通信** |
| **底层协议** | HTTP | HTTP | 独立协议（`ws://` / `wss://`） |
| **实现复杂度** | 极低 | **低** | 较高（需处理握手、心跳、帧协议） |
| **断线重连** | 无需（每次都是新请求） | **浏览器原生自动支持** | 需自行编码实现 |
| **数据格式** | 任意 | UTF-8 文本（二进制需 Base64） | 文本 & 二进制原生支持 |
| **典型场景** | 简单状态查询 | **AI 流式输出、股票大盘、监控大屏** | **在线聊天室、多人协作、实时游戏** |

**一句话选型建议**：需要客户端与服务端**双向高频交互**（如聊天、联机游戏）用 WebSocket；只需要**服务端单向持续推送**（如 AI 对话流式响应、进度条、告警推送），优先用更轻量的 SSE。

---

## 三、Spring Boot 整合 SSE 实战

在 Spring Boot 中使用 SSE 非常简单，`spring-boot-starter-web` 已经内置了 `SseEmitter` 类，**无需引入任何额外依赖**。

### 4.1 零依赖快速上手（Quick Start）

#### 1）后端控制器
创建一个接口，返回 `SseEmitter`，并在异步线程中模拟分批推送数据（打字机效果）：

```java
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

import java.io.IOException;
import java.util.concurrent.CompletableFuture;

@RestController
@RequestMapping("/sse")
public class SseQuickStartController {

    @GetMapping(value = "/connect", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter connect() {
        // 设置超时时间为 60 秒（0L 表示永不超时，生产环境不建议无限制）
        SseEmitter emitter = new SseEmitter(60_000L);

        CompletableFuture.runAsync(() -> {
            try {
                String[] chunks = {"Spring Boot ", "整合 ", "SSE ", "就是这么简单！"};
                for (int i = 0; i < chunks.length; i++) {
                    emitter.send(SseEmitter.event()
                            .id(String.valueOf(i + 1))
                            .name("message")
                            .data(chunks[i]));
                    Thread.sleep(500);
                }
                // 推送完毕，主动结束连接
                emitter.complete();
            } catch (IOException | InterruptedException e) {
                emitter.completeWithError(e);
            }
        });

        return emitter;
    }
}
```

#### 2）前端接收示例
前端只需使用浏览器原生的 `EventSource` 对象即可：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>SSE Quick Start</title>
</head>
<body>
    <div id="output" style="font-size: 18px; padding: 20px;"></div>

    <script>
        const output = document.getElementById('output');
        const eventSource = new EventSource('http://localhost:8080/sse/connect');

        eventSource.onmessage = (event) => {
            output.textContent += event.data;
        };

        eventSource.onerror = (err) => {
            console.log('连接关闭或发生错误', err);
            // 演示单次流结束，主动关闭防止自动重连循环触发
            eventSource.close();
        };
    </script>
</body>
</html>
```

启动 Spring Boot 后访问页面，就能看到文字每隔 0.5 秒逐段追加的打字机效果。

---

### 4.2 进阶实战：面向多用户的定向推送

实际业务中，我们往往需要**根据 `userId` 向指定用户推送专属消息**。这时就需要一个线程安全的容器来统一管理所有在线的 `SseEmitter`，并处理好超时、断连等生命周期回调，避免内存泄漏。

#### 1）封装 `SseEmitterManager` 管理类

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

import java.io.IOException;
import java.util.Map;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;

@Slf4j
@Component
public class SseEmitterManager {

    /**
     * 使用 ConcurrentHashMap 保存 userId 与 SseEmitter 的映射关系
     */
    private final Map<String, SseEmitter> emitters = new ConcurrentHashMap<>();

    /**
     * 创建并注册连接
     */
    public SseEmitter subscribe(String userId) {
        // 如果该用户已有旧连接，先关闭旧连接
        SseEmitter oldEmitter = emitters.get(userId);
        if (oldEmitter != null) {
            oldEmitter.complete();
        }

        // 超时时间设为 5 分钟
        SseEmitter emitter = new SseEmitter(5 * 60 * 1000L);
        emitters.put(userId, emitter);

        // 1. 正常完成回调
        emitter.onCompletion(() -> {
            log.info("SSE 连接正常关闭, userId={}", userId);
            // 使用双参数 remove(key, value)，防止误删用户刚重连的新连接
            emitters.remove(userId, emitter);
        });

        // 2. 超时回调
        emitter.onTimeout(() -> {
            log.warn("SSE 连接超时, userId={}", userId);
            emitter.complete();
            emitters.remove(userId, emitter);
        });

        // 3. 异常回调
        emitter.onError(throwable -> {
            log.error("SSE 连接异常, userId={}", userId, throwable);
            emitters.remove(userId, emitter);
        });

        // 建立连接后立即发送一条确认事件，避免部分代理认为连接无响应
        sendToUser(userId, "connected", "连接成功");
        return emitter;
    }

    /**
     * 向指定用户推送消息
     */
    public boolean sendToUser(String userId, String eventName, Object data) {
        SseEmitter emitter = emitters.get(userId);
        if (emitter == null) {
            log.warn("用户不在线或未订阅 SSE, userId={}", userId);
            return false;
        }
        try {
            emitter.send(SseEmitter.event()
                    .id(UUID.randomUUID().toString())
                    .name(eventName)
                    .data(data));
            return true;
        } catch (IOException e) {
            log.error("推送 SSE 消息失败, userId={}", userId, e);
            emitter.completeWithError(e);
            emitters.remove(userId, emitter);
            return false;
        }
    }

    /**
     * 定时发送心跳注释，防止网关/Nginx 因空闲断开连接
     */
    public void sendHeartbeat() {
        emitters.forEach((userId, emitter) -> {
            try {
                emitter.send(SseEmitter.event().comment("ping"));
            } catch (IOException e) {
                emitters.remove(userId, emitter);
            }
        });
    }

    /**
     * 主动断开指定用户连接
     */
    public void close(String userId) {
        SseEmitter emitter = emitters.remove(userId);
        if (emitter != null) {
            emitter.complete();
        }
    }
}
```

#### 2）暴露订阅与推送接口

```java
import lombok.RequiredArgsConstructor;
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

@RestController
@RequestMapping("/sse/user")
@RequiredArgsConstructor
public class UserSseController {

    private final SseEmitterManager sseManager;

    /**
     * 前端订阅接口
     */
    @GetMapping(value = "/subscribe/{userId}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter subscribe(@PathVariable String userId) {
        return sseManager.subscribe(userId);
    }

    /**
     * 业务方触发向指定用户推送消息
     */
    @PostMapping("/send/{userId}")
    public String send(@PathVariable String userId, @RequestBody String message) {
        boolean ok = sseManager.sendToUser(userId, "notice", message);
        return ok ? "推送成功" : "用户未连接";
    }

    /**
     * 主动关闭连接
     */
    @PostMapping("/close/{userId}")
    public void close(@PathVariable String userId) {
        sseManager.close(userId);
    }
}
```

---

### 4.3 拓展一笔：Spring WebFlux 响应式写法

如果你的项目基于响应式栈（`spring-boot-starter-webflux`），可以直接返回 `Flux<ServerSentEvent<T>>`，代码更加声明式：

```java
import org.springframework.http.MediaType;
import org.springframework.http.codec.ServerSentEvent;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;

import java.time.Duration;

@RestController
public class ReactiveSseController {

    @GetMapping(value = "/sse/flux", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<String>> streamEvents() {
        return Flux.interval(Duration.ofSeconds(1))
                .take(10)
                .map(seq -> ServerSentEvent.<String>builder()
                        .id(String.valueOf(seq))
                        .event("tick")
                        .data("当前计数：" + seq)
                        .build());
    }
}
```

---

## 四、生产环境避坑与最佳实践

本地跑通 Demo 很容易，但把 SSE 放到生产环境，以下 4 个坑几乎一定会遇到：

### 1. Nginx 反向代理缓冲导致“消息攒着不发”
**现象**：本地直连后端时数据一条条实时出来，上了测试/生产环境经过 Nginx 后，前端半天没反应，直到连接结束才一次性吐出所有内容。

**原因**：Nginx 默认开启了 `proxy_buffering`，会先把后端响应攒满一个缓冲区再发给客户端。

**解决方案**：
- **方式一（推荐，后端控制）**：在返回 `SseEmitter` 的接口响应头中加上 `X-Accel-Buffering: no`（可以通过 `HttpServletResponse.setHeader("X-Accel-Buffering", "no")` 或自定义拦截器/Filter 统一添加）。
- **方式二（Nginx 配置）**：针对 SSE 路径关闭缓冲并调大超时时间：

```nginx
location /sse/ {
    proxy_pass http://backend;
    proxy_buffering off;          # 关闭代理缓冲，关键！
    proxy_cache off;              # 关闭缓存
    proxy_read_timeout 3600s;     # 适当调大读取超时，防止空闲断开
    chunked_transfer_encoding on; # 开启分块传输
}
```

### 2. 超时设置与心跳保活
- 虽然 `new SseEmitter(0L)` 表示服务端永不超时，但**负载均衡器、云网关（如 ALB/SLB）或 Nginx 通常有 60s 的默认空闲超时**。如果长时间没有数据流动，中间层会直接掐断连接。
- **最佳实践**：配合 `@Scheduled` 定时任务（如每 30 秒）调用 `sseManager.sendHeartbeat()` 发送 `: ping\n\n` 注释包，既不触发前端业务回调，又能稳稳保活长连接。

### 3. `EventSource` 的鉴权与请求方式限制
**痛点**：浏览器原生的 `EventSource` **只支持 GET 请求**，且**无法自定义请求头**（例如携带 `Authorization: Bearer <token>`）。如果做 AI 对话接口，通常需要 POST 传一大段上下文 JSON 并附带 Token 鉴权，原生 `EventSource` 就无能为力了。

**解决方案**：
- 前端使用微软开源的 **`@microsoft/fetch-event-source`** 库，或者直接用原生 `fetch` + `ReadableStream` 手动解析流式响应。
- 这样后端接口就可以正常写成 `@PostMapping`，也能复用原有的 Header JWT 鉴权体系。

### 4. 线程池隔离与并发连接数限制
- **线程隔离**：推送任务务必提交到独立的业务线程池执行，切勿阻塞 Servlet 容器的工作线程（Tomcat 默认线程数有限）。
- **连接数限制**：在 **HTTP/1.1** 下，浏览器对同一域名通常最多只允许 **6 个并发长连接**。如果用户同时打开多个标签页订阅 SSE，很容易把同域名的请求通道占满导致页面卡死。生产环境建议**开启 HTTP/2**（多路复用下默认支持上百个并发流，彻底消除此限制）。

---

## 五、总结

SSE 凭借**基于 HTTP、轻量易用、原生断线重连**的特性，已经成为服务端单向实时推送（尤其是大模型流式响应）的事实标准。

在 Spring Boot 中落地 SSE 的核心链路可以概括为：
> **返回 `SseEmitter` → 独立线程池异步推送 → 注册 `onCompletion / onTimeout / onError` 清理资源 → 心跳保活 + 关闭 Nginx 缓冲**。

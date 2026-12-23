---
layout: post
title: Introduction and Use of the Disruptor Framework
subtitle: >-
  The Disruptor Framework Solves High-Concurrency Team Message Processing
  Problems
date: 2026-6-18
author: Byolio
header-img: img/disruptor.png
catalog: true
tags:
  - java
  - Disruptor
  - JUC
  - SpringBoot
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2026/06/18/Disruptor/
---

> 🌐 [中文](https://www.byolio.blog/2026/06/18/Disruptor/) | [English](https://www.byolio.blog/en/2026/06/18/Disruptor/)

## Introduction
When building multi-user team collaboration or real-time chat systems with WebSocket, we often encounter a performance bottleneck: after a WebSocket thread receives a team message, if it directly processes time-consuming business logic synchronously in the current thread (such as database persistence, permission verification, broadcast distribution, etc.), that thread will be occupied for a long time.

Under high concurrency, this synchronous processing approach quickly exhausts the network thread pool, causing subsequent team messages to be blocked, and even leading to connection timeouts and message loss, with overall system throughput plummeting.

To solve this problem, we need to introduce an **asynchronous decoupling** mechanism. Among many queue solutions, the **LMAX Disruptor** framework, with its extreme performance, has become our preferred tool for efficient, low-latency team message processing.

## Introduction to Disruptor
Disruptor is a high-performance, low-latency **in-memory concurrency framework** developed by the UK foreign exchange trading company LMAX. It was originally designed to meet the low-latency and high-throughput requirements of financial trading systems in multi-threaded environments.

In traditional Java concurrent programming, we usually use `ArrayBlockingQueue` or `LinkedBlockingQueue` to implement the producer-consumer model. However, Disruptor takes a different approach, abandoning the traditional queue structure and achieving impressive performance of processing millions of orders per second with almost no explicit locks (Lock-Free).

### 1. Performance Pain Points of Traditional Queues
Before understanding why Disruptor is fast, we need to know the three major pain points of traditional concurrent queues (such as `BlockingQueue`) under high concurrency:
1. **Severe lock contention**: Traditional blocking queues usually rely on heavy locks such as `ReentrantLock` or `synchronized` for thread safety when enqueuing (Put) and dequeuing (Take). Under high concurrency, the overhead of thread context switching (Context Switch) is enormous.
2. **False Sharing**: In traditional linked list or array structures, the head and tail pointers (Head / Tail) of a queue are often located very close to each other in memory. When reading, multi-core CPUs load them into the same cache line (Cache Line), causing frequent cache invalidation between cores, triggering write-backs to main memory, and severely slowing down CPU efficiency.
3. **Garbage Collection (GC) pressure**: Frequent enqueuing and dequeuing are accompanied by the creation and destruction of a large number of objects, which can easily cause the JVM to trigger GC frequently, leading to system pauses (Stop-The-World).

### 2. Core Innovations of Disruptor
To squeeze out the last drop of CPU performance, Disruptor introduces the following core designs:

#### ① Ring Buffer Structure (RingBuffer)
At its core, Disruptor uses a fixed-size ring array `RingBuffer`.
* **No GC pressure**: The array is filled with empty data objects (Event) during initialization. At runtime, producers only modify the fields of these existing objects rather than creating new objects. This achieves **memory reuse** and generates almost no new GC.
* **Bitwise addressing**: By setting the array size to a power of 2 (such as 1024), finding the next available position can use bitwise operations (`sequence & (length - 1)`) instead of modulo operations, which is extremely efficient.

#### ② Original Lock-Free Design: Sequence
Disruptor does not use traditional head and tail pointers; instead, each producer and consumer maintains its own `Sequence` (sequence number, essentially an incrementing `long` value).
* Threads compare their respective `Sequence` values to determine whether there is new data to read or space to write.
* Internally, it uses low-level memory barriers (Memory Barrier) to prevent CPU instruction reordering, as well as CAS (Compare And Swap) atomic operations to replace traditional explicit locks, achieving complete lock-freedom (Lock-Free).

#### ③ Solving False Sharing: Cache Line Padding
In the underlying implementation of core components (such as `Sequence`), Disruptor artificially pads 7 useless `long` variables before and after the core variable. This ensures that the core sequence number **exclusively occupies a 64-byte CPU cache line**, completely avoiding false sharing and maximizing the cache hit rate of multi-core CPUs.


## How to Import the Disruptor Framework in Spring Boot
Import the disruptor dependency in pom.xml:
```xml
<dependency>
    <groupId>com.lmax</groupId>
    <artifactId>disruptor</artifactId>
    <version>3.4.2</version>
</dependency>
```
## Basic Usage Example of Disruptor
Below is a simple example showing how to use Disruptor to implement a producer-consumer model:
1. Define the Event

Event is the data carrier flowing through the RingBuffer. Disruptor pre-instantiates these Events at startup.
```java
@Data
public class TeamMessageEvent {
    private String messagePayload;     // 消息内容 (JSON串或文本)
    private WebSocketSession session;  // 发送者的WebSocket会话
    private String teamId;             // 团队/房间ID
    private String userId;             // 用户ID
}
```
1. Define the Consumer (WorkHandler)

The consumer is responsible for retrieving data from the RingBuffer and executing the time-consuming business logic. Here we use WorkHandler, which supports multiple consumer threads consuming together, and each message is processed by only one of the consumers (work queue mode).
```java
@Component
@Slf4j
public class TeamMessageWorkHandler implements WorkHandler<TeamMessageEvent> {

    @Override
    public void onEvent(TeamMessageEvent event) throws Exception {
        // 1. 提取事件中的数据
        String payload = event.getMessagePayload();
        WebSocketSession session = event.getSession();
        String teamId = event.getTeamId();
        
        log.info("线程 {} 开始异步处理团队 [{}] 的消息: {}", 
                 Thread.currentThread().getName(), teamId, payload);

        // 2. 模拟耗时业务逻辑（如数据库持久化、复杂的业务计算）
        Thread.sleep(100); 

        // 3. 构造响应结果并通过 WebSocket 广播给团队内其他成员
        String response = "{\"status\":\"success\",\"data\":\"处理完成\"}";
        if (session != null && session.isOpen()) {
            session.sendMessage(new TextMessage(response));
        }
    }
}
```
1. Configure the Disruptor Instance

Configure Disruptor in Spring Boot. Set the RingBuffer size appropriately and bind the consumer thread pool.
```java
@Configuration
public class DisruptorConfig {

    @Resource
    private TeamMessageWorkHandler teamMessageWorkHandler;

    @Bean("teamMessageDisruptor")
    public Disruptor<TeamMessageEvent> teamMessageDisruptor() {
        // 指定 RingBuffer 大小，必须是 2 的幂次方
        int bufferSize = 1024 * 256;

        // 创建 Disruptor
        Disruptor<TeamMessageEvent> disruptor = new Disruptor<>(
                TeamMessageEvent::new,
                bufferSize,
                ThreadFactoryBuilder.create()
                .setNamePrefix("disruptorWorker")
                .build()
        );

        // 设置消费者处理器（以 WorkerPool 模式运行，多个线程协作消费）
        disruptor.handleEventsWithWorkerPool(teamMessageWorkHandler);

        // 启动 Disruptor
        disruptor.start();
        return disruptor;
    }
}
```
1. Define the Producer

The producer is responsible for delivering high-concurrency messages received via WebSocket into Disruptor's RingBuffer. The delivery process is lock-free and extremely fast.
```java
@Component
public class TeamMessageProducer {

    @Resource
    private Disruptor<TeamMessageEvent> teamMessageDisruptor;

    /**
     * 将消息发布到 RingBuffer 中
     */
    public void publishEvent(String payload, WebSocketSession session, String teamId, String userId) {
        RingBuffer<TeamMessageEvent> ringBuffer = teamMessageDisruptor.getRingBuffer();
        
        // 1. 获取下一个可用的序列号 (Sequence)
        long next = ringBuffer.next();
        try {
            // 2. 获取该序列号对应的预分配 Event 对象并填充属性
            TeamMessageEvent event = ringBuffer.get(next);
            event.setMessagePayload(payload);
            event.setSession(session);
            event.setTeamId(teamId);
            event.setUserId(userId);
        } finally {
            // 3. 发布事件 (必须在 finally 中发布，确保发生异常时序列号也能正常提交)
            ringBuffer.publish(next);
        }
    }

    /**
     * 优雅停机：等待所有事件处理完成后再关闭
     */
    @PreDestroy
    public void destroy() {
        if (teamMessageDisruptor != null) {
            teamMessageDisruptor.shutdown();
        }
    }
}
```
1. Integrate into the WebSocket Handler

Finally, in the WebSocket network event handler, we no longer process business logic synchronously. Instead, we immediately hand the message to the Producer on the spot, then release the WebSocket thread so it can immediately handle the next network request.
```java
@Component
@Slf4j
public class GameTeamWebSocketHandler extends TextWebSocketHandler {

    @Resource
    private TeamMessageProducer teamMessageProducer;

    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage message) throws Exception {
        // 从 session 属性中提取握手时拦截建立的通用参数
        String teamId = (String) session.getAttributes().get("teamId");
        String userId = (String) session.getAttributes().get("userId");
        String payload = message.getPayload();

        // 将高并发的网络消息直接“秒投递”到异步队列中，不在此处做任何耗时处理
        teamMessageProducer.publishEvent(payload, session, teamId, userId);
    }
}
```

## FAQ
### Why Does Disruptor Need Graceful Shutdown?
In production environments, distributed systems constantly face version iterations, service restarts, or scaling down. If we forcefully terminate the process when shutting down the Spring container, it may lead to the following catastrophic consequences:

1. Data loss: At this time, there may still be backlogged team messages in the RingBuffer that have not been processed by consumers. A forced shutdown will cause this data to vanish into thin air.

2. State inconsistency: Consumer threads may be in the middle of a critical operation (for example, the database has just finished writing table A but has not yet updated table B). Direct interruption will cause business data to enter a dirty state.

## Summary
By introducing the Disruptor framework, we successfully fully asynchronously decoupled WebSocket network I/O threads from time-consuming business logic threads.

In a high-concurrency environment, WebSocket threads only need to handle the two extremely fast operations of "receive message -> insert into RingBuffer", and the single processing time drops from hundreds of milliseconds to the nanosecond level. Meanwhile, the underlying lock-free ring array and memory barrier magic ensure safety and high performance when multiple threads deliver messages, perfectly solving the message blocking problem in multi-user team collaboration systems.

---
layout: post
title: Implementation Principles of RocketMQ Special Messages
subtitle: >-
  An Explanation of the Implementation Principles of Three Types of Special
  Messages in RocketMQ
date: 2024-12-21T00:00:00.000Z
author: Byolio
header-img: img/MessageImplementationPrinciple.jpg
catalog: true
tags:
  - RocketMQ
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2024/12/21/MessageImplementationPrinciple/
---

> 🌐 [中文](https://www.byolio.blog/2024/12/21/MessageImplementationPrinciple/) | [English](https://www.byolio.blog/en/2024/12/21/MessageImplementationPrinciple/)

> This article aims to explain the implementation principles of RocketMQ messages, mainly including delayed messages, transactional messages, and ordered messages.

## What Is a Message
A message is a medium used for communication between systems; it can transmit data or commands in a distributed system. Message transmission is implemented through message middleware, such as RocketMQ, Kafka, etc. Through asynchronous decoupling, message middleware helps systems achieve high-performance and high-reliability data transmission.

RocketMQ mainly supports the following message models:
1. Normal messages: the most common message type, where producers send messages to queues and consumers pull messages from queues for processing.
2. Delayed messages: allow messages to be consumed only after a specified time.
3. Transactional messages: support distributed transactions, achieving transaction consistency between message sending and business execution.
4. Ordered messages: ensure that messages are consumed by consumers in the order in which producers sent them.
This article will mainly focus on the implementation principles of delayed messages, transactional messages, and ordered messages.

## Delayed Messages
Delayed messages are immediately delivered by the `生产者`, rather than the `生产者` sending the message to Broker only after the time arrives. This shifts the pressure to Broker and causes Broker to accumulate a large number of messages, smoothing peaks and filling troughs. To prevent queue message congestion in Broker or offset jumping around (preloading based on the `局部性原理`) and to avoid needing too many 'alarms' to handle each message individually, which degrades performance, RocketMQ directly defines 18 levels of delayed delivery: 1s, 5s, 10s, 30s, 1m, 2m, 3m, 4m, 5m, 6m, 7m, 8m, 9m, 10m, 20m, 30m, 1h, 2h. Then it establishes a shared scheduled task thread pool with 18 core threads to manage the delivery of all delayed messages. In this way, delayed messages also have unified categorization and constraints, making management and allocation easier.

To achieve this, RocketMQ creates a dedicated Topic for storing delayed messages (`SCHEDULE_TOPIC_XXXX`). Delayed messages are first sent to this Topic. This Topic can reuse commitLog and distribute messages to consumeQueue. Consumers do not subscribe to this Topic, so at this point consumers cannot consume the message. Then the thread pool periodically schedules messages in each queue under the Topic. Once a message is due, it is dispatched to the original Topic for consumers to consume.

Each delay level corresponds to an independent task (DeliverDelayedMessageTimerTask) with a delay time of 100ms. These tasks are submitted to the thread pool. The content of these tasks is to obtain the corresponding consumeQueue based on the passed-in QueueID, and of course the corresponding offset as well. Broker periodically saves the consumption offset of the consumeQueue under SCHEDULE_TOPIC_XXXX. If the thread pool (deliverExecutorService) is large enough (for example, equal to or greater than the number of delay levels), these tasks may be processed in parallel.

If a task is due, immediately create a new task and put it into the thread pool with a delay time of 100ms. The task input will include the updated offset, so the thread will continue consuming subsequent messages, repeating this cycle. If the corresponding delayed message obtained has not yet reached its time, then the offset remains unchanged, and a new task is also immediately created and put into the thread pool. In this way, after 100ms it will check again whether the message is due.

From an implementation perspective, these methods greatly reduce the complexity of developing delayed messages, but such an implementation is `延迟时间来说是不准的`: task execution time and queue consumption waiting time can both make the delay time inaccurate.

## Transactional Messages
When talking about transactions, it is certainly about ACID (`原子性、一致性、隔离性和持久性`). For data operations on the same database, the database's own mechanisms can be used to guarantee transactions. But for data operations belonging to different databases, the database's own transactions cannot be used, and only `分布式事务` can be used.

There are many solutions for implementing distributed transactions, such as 2PC, 3PC, TCC, local message, and transactional message. This article discusses transactional messages.

Transactional messages are more suitable for asynchronous update scenarios and are used to ensure `最终一致性`; the process allows inconsistency between data on the two sides.

When a transaction starts, first send a half message to Broker, that is, an incomplete message. Such a message will be skipped by consumers. Then, based on the execution result of the local transaction, decide whether to send a commit message or a rollback message to Broker. RocketMQ designs a check-back mechanism: Broker uses an interface exposed by the producer to query the sending producer about whether the transaction succeeded. When an unexpected situation occurs, rollback messages are used to ensure transaction consistency. If the sending producer is down, other producers in the same producer group can be queried by Broker. This is one of the roles of `producer group`.

When sending a half message, it is not sent to the original Topic but to a specific Topic: RMQ_SYS_TRANS_HALF_TOPIC, with the queue defaulting to 0. Broker starts a scheduled thread service `TransactionalMessageCheckService`, which periodically scans messages under the Topic `RMQ_SYS_TRANS_HALF_TOPIC` and requests the producer's check-back interface to see whether the transaction succeeded. If it succeeded, restore the original Topic for consumers to consume; if it failed, do not redeliver.

## Ordered Messages
Ordered messages need to guarantee ordering across sending, storage, and consumption; that is, ensure their `时间顺序` or `因果顺序` in these three stages.

During the sending stage, it is necessary to ensure `单个生产者` and `单个生产者内对顺序消息是单线程（串行）发送的`, preventing the ordering guarantees from being undermined by multiple producers and multiple threads.

During the storage stage, it is necessary to ensure that related messages within `单个队列` are stored in order, so that related ordered messages are all assigned to the same consumeQueue. The method is to take orderId modulo the number of queues so that the same orders are all sent to the same queue, specifying the queue.

Consumption requirements are largely consistent with the sending stage, but in business terms, the handling of ordered messages needs to support that after a previous message fails to be consumed, all related messages fail directly. These messages can then be persisted and saved elsewhere, and consumed again after subsequent repair. There is also consumer load balancing (c).

For consumption scenarios, RocketMQ uses three common locks to ensure message consumption ordering as much as possible.
1. Distributed lock: bind the corresponding queue to a consumer. If it is found to be already bound by another consumer, then messages cannot be pulled for consumption. The consumer periodically (by default every 20s) renews this lock to maintain ownership of the distributed lock.
2. Synchronized: ensures that only one thread consumes this queue at a time (allowing the same consumer to concurrently consume messages from different queues).
3. ReentrantLock: this lock is more like a flag indicating that the current queue still has messages being consumed and cannot be rebalanced, waiting for the next rebalance. (This lock has finer granularity.)

The dialectical relationship between ordering and availability: if absolute ordering is to be guaranteed, availability can only be sacrificed at this time, meaning messages cannot be sent to different queues; conversely, if availability is to be guaranteed, absolute ordering cannot be guaranteed.

RocketMQ provides solutions for both modes: if absolute ordering is required, then when creating a Topic, specify the -o parameter (--order) as true, and the configuration orderMessageEnable and returnOrderTopicConfigToBroker in NameServer must be true. If any of the above conditions is false, availability is chosen.


## Summary
The above is my explanation of the implementation principles of three types of special messages in RocketMQ.

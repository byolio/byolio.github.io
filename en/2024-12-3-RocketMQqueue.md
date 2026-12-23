---
layout: post
title: Two Basic Modes of RocketMQ
subtitle: Explanation of the Principles of Two Basic Modes of Message Queues
date: 2024-12-3
author: Byolio
header-img: img/RocketMQMode.jpg
catalog: true
tags:
  - RocketMQ
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2024/12/03/RocketMQqueue/
---
> 🌐 [中文](https://www.byolio.blog/2024/12/03/RocketMQqueue/) | [English](https://www.byolio.blog/en/2024/12/03/RocketMQqueue/)

> This article aims to introduce the principles of two basic modes of message queues.


## What Is a Message Queue
A message queue is a technology used to pass messages in distributed systems. It provides an asynchronous, decoupled, and scalable way to process messages. Message queues are usually used to decouple dependencies between producers and consumers, allowing producers and consumers to be developed and scaled independently.

## Two Basic Modes of Message Queues
### 1. Queue Mode (Point-to-Point Mode)
It uses a queue as the data structure, and messages are processed in first-in, first-out (FIFO) order. Producers send messages to the queue, and consumers retrieve messages from the queue for processing. This mode is suitable for scenarios that require messages to be processed in order, such as task queues, workflows, etc.
### 2. Publish-Subscribe Mode
It uses a one-to-many relationship between publishers and subscribers, and messages are published and subscribed through topics. When a message is published to a topic, all consumers subscribed to that topic receive the message. This mode is suitable for scenarios that need to decouple dependencies between producers and consumers and allow multiple consumers to process messages simultaneously, such as event-driven architectures, message broadcasting, etc.

## Advantages of Publish-Subscribe Mode over Queue Mode
Compared with queue mode, publish-subscribe mode has the following advantages:
1. In queue mode, after a message is consumed, the message in the queue is deleted and cannot be consumed repeatedly. In publish-subscribe mode, when a consumer consumes a message, it only moves the message position; the message is retained and can be consumed by multiple consumers at the same time. This also avoids the need for multiple consumers to duplicate multiple queues and consume a large amount of storage resources.
2. Because publish-subscribe mode uses a record-based approach, when erroneous consumed content is encountered, it can be skipped directly. If previously consumed content is lost, it can also be restored by consuming the content again.
3. Publish-subscribe mode uses the Topic-Consumer Group-Queue approach, storing messages in order into queues one by one. Each consumer in a consumer group reads different queues, or one consumer reads multiple queues at the same time, to speed up reading.

## Summary
The above is an explanation of the principles of RocketMQ's two basic modes.

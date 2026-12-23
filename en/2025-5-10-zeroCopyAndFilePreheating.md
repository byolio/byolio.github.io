---
layout: post
title: Some Linux Basics About RocketMQ
subtitle: Linux Basics About Zero-Copy and File Preheating
date: 2025-5-10
author: Byolio
header-img: img/zeroCopyAndFilePreheating.jpg
catalog: true
tags:
  - RocketMQ
  - linux
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/05/10/zeroCopyAndFilePreheating/
---

> 🌐 [中文](https://www.byolio.blog/2025/05/10/zeroCopyAndFilePreheating/) | [English](https://www.byolio.blog/en/2025/05/10/zeroCopyAndFilePreheating/)

> This article mainly introduces the basics of Linux zero-copy and file preheating

## Zero-Copy
When sending a file over the network, it generally goes through the following steps:
1. The process switches to kernel mode
2. Read file content from disk into the kernel buffer
3. Copy the content of the kernel buffer to the user buffer
4. Copy the content of the user buffer to the network buffer
5. Send the content of the network buffer to the network
6. The process switches to user mode and releases resources

Overall, this process consumes a lot of time and system resources because multiple copies are required, that is, a large number of buffered I/O operations. In some scenarios, the number of copies is indeed excessive, so zero-copy emerged.

### Zero-Copy with sendFile
The steps are:
1. The process switches to kernel mode
2. Read file content from disk into the kernel buffer
3. Copy the content of the kernel buffer to the network buffer
4. Send the content of the network buffer to the network
5. The process switches to user mode and releases resources
As can be seen, this process does not copy to the user buffer. Instead, it directly copies the content of the kernel buffer to the network buffer and then sends the content of the network buffer to the network. This reduces two copies back and forth and improves efficiency.

### Zero-Copy with sendFile + gather
The steps are:
1. The process switches to kernel mode
2. Read file content from disk into the kernel buffer
3. Send the content of the kernel buffer to the network
4. The process switches to user mode and releases resources
As can be seen, in this process, data no longer needs to be copied to the socket buffer (network buffer). Instead, the content of the kernel buffer is sent directly to the network. This reduces three copies and improves efficiency.

### Scenarios Suitable for Zero-Copy
Scenarios that do not require parsing, modifying, or backing up disk file content are suitable for zero-copy, because data is not copied to user space, so its content cannot be parsed.

## File Preheating
File preheating means loading files into memory in advance to avoid reading from disk every time a file is accessed. This can significantly improve file read performance, especially for frequently accessed files or high-concurrency access scenarios, effectively reducing I/O latency.

### mmap + File Preheating
During file preheating in RocketMQ, mmap maps the kernel read buffer corresponding to the disk file and the user cache to the same address. Operations by user space on data in this cache can directly affect the kernel read buffer. Essentially, it is a block of physical memory, reducing copies from kernel space to user space, and user space can directly operate on this data. \
However, resources are not actually allocated in physical memory. Only when the process accesses it and finds no data in memory does a page fault interrupt occur and resources be allocated. This page fault interrupt is a system call involving context switching and is relatively time-consuming, which can cause performance fluctuations for RocketMQ message write operations. \
Therefore, RocketMQ adopts file preheating, that is, pre-traversing each page of the currently mapped file and writing a 0 byte to trigger the page fault interrupt system call, pre-allocating memory in advance, and locking part or all of the address space used by the process in physical memory to prevent it from being swapped to swap space.

## Summary
Zero-copy and file preheating are important means to improve file read performance. They can reduce I/O latency and improve file reading efficiency.

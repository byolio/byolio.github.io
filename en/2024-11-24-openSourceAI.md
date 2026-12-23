---
layout: post
title: >-
  A Brief Discussion: Testing Locally Deployed Open-Source Large Models on
  Mainstream Laptops
subtitle: Testing the capabilities of current mainstream open-source LLMs on laptops
date: 2024-11-24T00:00:00.000Z
author: Byolio
header-img: img/AI-PC.jpg
catalog: true
tags:
  - 浅谈
  - AI
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2024/11/24/openSourceAI/
---

> 🌐 [中文](https://www.byolio.blog/2024/11/24/openSourceAI/) | [English](https://www.byolio.blog/en/2024/11/24/openSourceAI/)

> This test mainly focuses on locally deployed models commonly used on laptops.

## Introduction
I saw this message on WeChat Moments:
![first](https://cdn.jsdelivr.net/gh/byolio/newtc@main/img/first.jpg)
So I suddenly had the idea to test the capabilities of current mainstream open-source LLMs under resource-constrained laptop conditions, using the question from WeChat Moments: Among the numbers from 0 to 1000, how many numbers contain exactly one 5?
## Test Results
1. ollama3.2:3b
![ollama3.2:3b](https://cdn.jsdelivr.net/gh/byolio/newtc@main/img/ollama3b.png)
2. qwen2.5:7b
![qwen2.5:7b](https://cdn.jsdelivr.net/gh/byolio/newtc@main/img/qwen.png)
3. ollama3.1:8b
![ollama3.1:8b](https://cdn.jsdelivr.net/gh/byolio/newtc@main/img/ollama8b.png)
4. gemma2:9b
![gemma2:9b](https://cdn.jsdelivr.net/gh/byolio/newtc@main/img/gemma.png)
5. phi3.5:8b
![phi3.5:8b](https://cdn.jsdelivr.net/gh/byolio/newtc@main/img/phi3.5.png)
This model is hard to describe; it didn't even give a direct answer. Eventually I found this passage:
![phianswer](https://cdn.jsdelivr.net/gh/byolio/newtc@main/img/phianswer.png)  
It seems it concluded 'only one'; that is also a kind of 'only one.'
6. mistral:7b
![mistral:7b](https://cdn.jsdelivr.net/gh/byolio/newtc@main/img/mistral7b.png)

As can be seen, none of these local models got it right.
## Summary
Currently, deploying large-parameter mainstream open-source large models locally requires substantial resources. Therefore, under resource-constrained conditions, models are still relatively weak in mathematics. AI open-source model practitioners therefore need to explore further in areas such as architecture, parameters, and algorithms, seeking to create useful open-source large models that can be deployed on laptops, so that AI can benefit all humanity.

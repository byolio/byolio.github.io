---
layout: post
title: A Brief Discussion - Testing Mainstream Open-Source Large Models on Laptops
subtitle: Testing the Capabilities of Current Mainstream Open-Source LLMs on Laptops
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

> This test primarily involves common local deployment model testing on laptops.

## Introduction
I saw this message in my social media feed:
![first](https://cdn.jsdelivr.net/gh/byolio/newtc@main/img/first.jpg)
This sparked an idea: I wanted to test the capabilities of current mainstream open-source LLMs under resource-constrained conditions on a laptop, using the question from the social media post: How many numbers between 0 and 1000 contain exactly one digit '5'?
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
This model is hard to describe; it doesn't give the answer directly. Finally, I found this passage:
![phianswer](https://cdn.jsdelivr.net/gh/byolio/newtc@main/img/phianswer.png)  
It seems to give the conclusion of 'only one', which is also a kind of 'only one'.
6. mistral:7b
![mistral:7b](https://cdn.jsdelivr.net/gh/byolio/newtc@main/img/mistral7b.png)

It can be seen that none of these local models answered correctly.
## Summary
Currently, deploying mainstream open-source large models with many parameters locally requires significant resources. Therefore, under resource-constrained conditions, the mathematical capabilities of these models are still relatively weak. Thus, AI open-source model practitioners need to explore more in areas including architecture, parameters, and algorithms to develop useful open-source large models that can be deployed on laptops, allowing AI to benefit all of humanity.

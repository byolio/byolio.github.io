---
layout: post
title: Deploying Deepseek-R1 on Your Computer
subtitle: How to Deploy Deepseek-R1 on a Laptop
date: 2025-1-28
author: Byolio
header-img: img/post-deepseekR1.jpg
catalog: true
tags:
  - AI
  - linux
  - docker
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/01/28/DockerDeepseekR1/
---

> 🌐 [中文](https://www.byolio.blog/2025/01/28/DockerDeepseekR1/) | [English](https://www.byolio.blog/en/2025/01/28/DockerDeepseekR1/)

> This article introduces two methods for deploying Deepseek-R1 on a computer using Docker. (This article involves access to the official Docker repository and the Chrome Web Store; please ensure your network connection is working properly.)

## What is Deepseek-R1
Deepseek-R1 is an open-source LLM developed by the Chinese AI company DeepSeek. Its officially published benchmark results are as follows:
![deepseekR1](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/DeepSeekR1image.png)
As can be seen, it is capable of competing with ChatGPT-o1 in multiple domains. On tasks such as mathematics, code, and natural language reasoning, its performance is comparable to the official version of OpenAI o1, so we can deploy it on Docker on a computer as a private LLM assistant.
(Official paper link: [https://github.com/deepseek-ai/DeepSeek-R1/blob/main/DeepSeek_R1.pdf](https://github.com/deepseek-ai/DeepSeek-R1/blob/main/DeepSeek_R1.pdf))

## Installation Requirements
### Hardware Requirements
Currently, laptop GPUs are mainly NVIDIA RTX 4060 and RTX 4070; the 50 series has not yet been widely used in laptops. VRAM is mainly 8GB, so you can install the deepseek-R1:7b or 8b version. Below that, it is recommended to install the deepseek-R1:1.5b version.
### Software Requirements
I installed the `nvidia GPU` version here, so you need an `nvidia GPU` graphics card with the `nvidia GPU` driver installed, as well as `docker desktop` and `WSL`. If you do not know how to install them, please see my previous [article](https://byolio.top/2024/11/06/llama3.2/).


## How to Install deepseek-R1
I use Ollama for installation here and provide the following two methods:
### web-ui
I described how to install it in my previous [article](https://byolio.top/2024/11/06/llama3.2/), so I will not explain it in detail here. However, if you install the latest version of `ollama web-ui`, you need to use a new method to download the model:
![webuideepseek](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/webuideepseek.png)
Click the above to pull from Ollama.com, and the download will complete automatically.
### page assist
This is a Chrome extension that can display an LLM icon on web pages.
1. Run this command in cmd (provided that the NVIDIA driver is present):
`docker run -d --gpus=all -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama`
Download the Ollama image in Docker and deploy it.
2. Download the `Page Assist` extension from the Chrome Web Store and set its Ollama URL to: `http://127.0.0.1:11434`
3. Use `docker exec -it ollama ollama run deepseek-r1:8b` to download the `deepseek-r1:8b` LLM.
4. Return to the `Page Assist` extension, select the `deepseek-r1:8b` model, and you can use it.

## Summary
The above are methods for deploying Deepseek-R1 on a laptop. I hope this is helpful to everyone.

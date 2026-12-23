---
layout: post
title: >-
  Android and AI Integration — Deploying AutoGLM to Turn Your Phone into an AI
  Phone
subtitle: How to Deploy AutoGLM to Turn Your Phone into an AI Phone
date: 2025-12-14T00:00:00.000Z
author: Byolio
header-img: img/androidwithAI.jpg
catalog: true
tags:
  - AI
  - android
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/12/14/AndroidWithAI/
---

> 🌐 [中文](https://www.byolio.blog/2025/12/14/AndroidWithAI/) | [English](https://www.byolio.blog/en/2025/12/14/AndroidWithAI/)

> ADBkeyBoard GitHub address: [https://github.com/senzhk/ADBKeyBoard](https://github.com/senzhk/ADBKeyBoard) \
> AutoGLM GitHub address: [https://github.com/zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM)

## Introduction
The Doubao AI assistant phone went viral on the internet recently. Its excellent features and performance attracted widespread attention, and many called it the future of AI phones. I recently discovered that the AutoGLM project can turn a phone into something similar to a Doubao AI phone assistant phone, so I'll explain how I deployed it and my evaluation of it.

## What Is AutoGLM
AutoGLM is an open-source automatic dialogue assistant from Zhipu based on the GLM model. It can run on a phone and provides features similar to the Doubao AI assistant. Its GitHub address is: [https://github.com/zai-org/Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM)

## Deployment Steps

### Environment Preparation
1. The computer needs Python 3.10 or later. Python [Windows download](https://www.python.org/downloads/windows/)
2. Install ADB and add it to the environment variables. [ADB download](https://dl.google.com/android/repository/platform-tools-latest-windows.zip?hl=zh-cn). If you are an Android developer and have the SDK on your computer, the SDK includes ADB by default; just add the SDK to the environment variables. You can enter the following command in cmd:
`adb --version`
to confirm whether adb is installed successfully
1. Prepare an Android phone, enable Developer Mode (tap the build number repeatedly), enable USB debugging, and connect the phone to the computer with a data cable. You can enter the following command in cmd to check whether the connection is successful:
`adb devices`
If a device is output, USB debugging has been enabled successfully
1. If the ADB KeyBoard app is not installed on the Android phone when running AutoGLM, you will get the following when starting: \
`Checking ADB Keyboard... ❌ FAILED` \
Therefore, you need to install the ADB KeyBoard app, which is used to convert ADB commands into text through the ADB KeyBoard app. [Download the APK](https://github.com/senzhk/ADBKeyBoard/blob/master/ADBKeyboard.apk), and install it on the phone. After installation, restart the phone (restarting may be a little slow, so please wait patiently), then go to Settings -> Languages & input on the phone and enable the ADB KeyBoard app as the input method. Then re-enable Developer Mode and USB debugging on the phone as above, and connect it to the computer with a data cable

### Install AutoGLM
1. Clone the AutoGLM project with git
    ```cmd
    git clone https://github.com/senzhk/ADBKeyBoard.git
    ```
2. Open cmd in the AutoGLM root directory and enter the following commands to install the AutoGLM project dependencies
    ```cmd
    pip install -r requirements.txt 
    pip install -e .
    ```

### Configure the ModelScope Model API Service
Here, take the free service provided by Alibaba ModelScope as an example, [using the AutoGLM-Phone-9B model](https://modelscope.cn/models/ZhipuAI/AutoGLM-Phone-9B/summary). Register an account, open your profile -> Access Tokens, generate an access token to obtain ModelScope's free API-Inference and other services, and copy the access token

### Use AutoGLM
Now you can use AutoGLM. The command is:
```cmd
python main.py --base-url https://api-inference.modelscope.cn/v1 --model "ZhipuAI/AutoGLM-Phone-9B" --apikey "your-modelscope-api-key" "###"
```
Replace `your-modelscope-api-key` above with the access token you just copied, and replace `"###"` with the instruction you want AutoGLM to execute, for example: "Open Meituan and search for nearby hot pot restaurants". Then press Enter to run. If everything goes smoothly, you will see the following output:
```txt
==================================================
💭 思考过程:
--------------------------------------------------
用户想要打开美团并搜索附近的火锅店。我需要：
1. 首先启动美团应用
2. 然后在美团中搜索附近的火锅店

当前在系统桌面，我可以看到一些应用图标。我需要使用Launch功能来打开美团应用。

根据允许的应用列表，美团是可用的应用之一。


==================================================
⏱️  性能指标:
--------------------------------------------------
首 Token 延迟 (TTFT): 10.027s
思考完成延迟:        10.955s
总推理时间:          11.085s
==================================================
--------------------------------------------------
🎯 执行动作:
{
  "_metadata": "do",
  "action": "Launch",
  "app": "美团"
}
==================================================
```
At this point, the Meituan app will automatically open on the phone and search for nearby hot pot restaurants. In this way, you have successfully turned the phone into an AI phone assistant

## Conclusion
The AutoGLM project can turn a phone into one similar to a Doubao AI phone assistant phone, and deployment is relatively simple—just follow the steps above. However, note that the AutoGLM project is still in development, and its features and performance still need improvement. On complex tasks, it often misunderstands or fails to execute and reports various errors. Still, its potential is huge and it can provide phone users with more convenience and fun

---
layout: post
title: Deploying the OpenClaw QQ Bot Assistant via WorkBuddy
subtitle: How to deploy the OpenClaw QQ Bot Assistant via WorkBuddy
date: 2026-3-12
author: Byolio
header-img: img/OpenClaw.png
catalog: true
tags:
  - OpenClaw
  - AI
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2026/03/12/WorkBuddyAndQQ/
---

> 🌐 [中文](https://www.byolio.blog/2026/03/12/WorkBuddyAndQQ/) | [English](https://www.byolio.blog/en/2026/03/12/WorkBuddyAndQQ/)

## Introduction
After QQ officially announced that it was stepping in to connect the OpenClaw QQ bot, it launched the WorkBuddy platform software to help users deploy their own private OpenClaw QQ bot assistant faster. The deployment steps are as follows.

## Deployment Steps
### 1. Download WorkBuddy
Official website: [https://copilot.tencent.com/work/](https://copilot.tencent.com/work/). Click the Windows x64 option shown in the image below to download it.

![WorkBuddy](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/WorkBuddy.png)
Just click Next through the installer to finish installation.

### 2. Register a QQ Bot
The OpenClaw QQ Bot Assistant is the latest QQ bot assistant supported by Tencent, so the OpenClaw QQ Bot Assistant must be added through the following platform page. Creating a bot directly through the QQ Open Platform does not currently support WorkBuddy integration and will return an error. The URL is:
[https://q.qq.com/qqbot/openclaw/login.html](https://q.qq.com/qqbot/openclaw/login.html)
Scanning the code to log in will automatically redirect you to create an administrator account (if you have not used the platform before). In this step, select the currently logged-in account as the administrator and enter your own ID number, name, and other information, then create a bot on that page, as shown:
![QQ Platform](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/QQpingtai.png)

### 3. Get the Bot Information
Get the AppID and AppSecret of the created bot. Keep these two pieces of information, as they will be used in WorkBuddy.

### 4. Configure WorkBuddy
Open the Claw settings:
![WorkBuddy configuration](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/PixPin_2026-03-12_20-42-45.png)
Click the QQ bot integration configuration, select to use URL callback, enter the AppID and AppSecret obtained earlier, and click register:
![Register WorkBuddy](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/PixPin_2026-03-12_20-54-07.png)
Below it will show that registration succeeded, and then a callback URL (a string of web address) will appear. Click to copy this URL.

### 5. Configure the QQ Open Platform
In the QQ Open Platform, enter this callback URL in the request address field for callback configuration. For the events below, it is recommended to check all chat-related ones (after configuration, be sure to click confirm configuration, otherwise the configuration will not take effect), as shown:
![Configure callback](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/PixPin_2026-03-12_20-48-14.png)

### 6. The QQ Claw Bot Assistant Is Ready to Use
After that, you can use it on QQ. You can send a message on QQ to test whether it succeeds; if successful, the Claw bot will reply.


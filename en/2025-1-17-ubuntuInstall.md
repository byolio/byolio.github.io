---
layout: post
title: Converting a Computer to Ubuntu
subtitle: Converting an old computer on hand to Ubuntu
date: 2025-1-17
author: Byolio
header-img: img/ubuntu.jpg
catalog: true
tags:
  - linux
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/01/17/ubuntuInstall/
---

> 🌐 [中文](https://www.byolio.blog/2025/01/17/ubuntuInstall/) | [English](https://www.byolio.blog/en/2025/01/17/ubuntuInstall/)

> This article mainly introduces how to convert a computer to Ubuntu.

## Introduction
As a computer is used for longer, the performance of a Windows computer gradually declines and its efficiency gradually decreases. Therefore, the computer can be converted to Ubuntu to improve its efficiency, turn it into a server or remote computer, and make good use of it. Compared with CentOS, Ubuntu has a better-looking UI, so I chose Ubuntu.

## Preparation
The Ubuntu version I selected is 24.04 LTS. According to the minimum requirements on the official website, it is as follows:
1. The processor clock speed must be at least 2 GHz, and it must have at least two cores (you can check this in Task Manager)
2. At least 4 GB of memory
3. Dual-boot installation is possible, but at least 25 GB of free disk space is required
![ubunturequire](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/ubunturequire.png)
Here I use a USB drive for installation because it is fast and convenient, and after installation the USB drive can be kept for later use.

## Installing the System
1. Download the Ubuntu image file
Open the [official download page](https://ubuntu.com/download/desktop)
Click the `Download 24.04 LTS` button in the image to download the corresponding ISO image file
![downloadUbuntu](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/downloadUbuntu.png)
2. Download the software for creating the installation USB drive
Open the balenaEtcher [official download page](https://etcher.balena.io/#download-etcher)
![balenaEtcherInstall](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/balenaEtcherInstall.png)
I use a Windows system, so I chose the Windows version of balenaEtcher to download, and installed it after downloading
3. Create the USB drive
Open the balenaEtcher software
![balenaEtcher](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/balenaEtcher.png)
Click `从文件烧录`, select the downloaded Ubuntu ISO image file, select the corresponding USB drive as the target disk, click Flash, wait for flashing to complete, and remove the USB drive
4. Install the system
Insert the USB drive into the computer on which Ubuntu is to be installed, boot it, and use the shortcut key (this varies by model and brand; check the official website of the corresponding computer brand) or Advanced Startup to enter BIOS settings. Set the USB drive as the first boot item, save and exit. The system will then restart the computer and enter the USB installation interface. Select `Try and Install Ubuntu` to install the system, then follow the prompts to complete the installation. After installation is complete, the computer will automatically restart and you can enter the system

## FAQ
If you choose to connect to the network during installation, because in China you cannot directly connect to Ubuntu mirror sources, the installation will take a long time. You can choose not to connect to the network and then manually set a mirror source; the installation time will be greatly shortened.

## Summary
This article mainly introduces how to change a computer from Windows to Ubuntu. I hope it is helpful to you.


---
layout: post
title: Switching Your Computer to Ubuntu
subtitle: Converting an Old Computer to Ubuntu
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

> This article mainly introduces how to switch your computer to the Ubuntu system.

## Introduction
As a computer's usage time increases, the performance of a Windows PC gradually declines, and its efficiency decreases. Therefore, you can switch the computer to the Ubuntu system to improve its efficiency, turning it into a server or remote computer and giving it a new lease on life. Compared to CentOS, Ubuntu has a more visually appealing UI, which is why I chose the Ubuntu system.

## Preparations
The Ubuntu system version I chose is 24.04 LTS. According to the official minimum requirements:
1. The processor clock speed should be at least 2 GHz, with at least two cores (you can check this using Task Manager).
2. A minimum of 4 GB of RAM.
3. You can install a dual-boot system, but it requires at least 25 GB of free hard drive space.
![ubunturequire](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/ubunturequire.png)
Here, I use a USB drive for installation because it's fast and convenient, and the USB drive can be kept for future use after installation.

## Installing the System
1. Download the Ubuntu system image file.
Open the [official download page](https://ubuntu.com/download/desktop).
Click the `Download 24.04 LTS` button in the image to download the corresponding ISO image file.
![downloadUbuntu](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/downloadUbuntu.png)
2. Download the software to create the installation USB drive.
Open the balenaEtcher [official download page](https://etcher.balena.io/#download-etcher).
![balenaEtcherInstall](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/balenaEtcherInstall.png)
I am using a Windows system, so I selected the Windows version of balenaEtcher for download and installed it afterward.
3. Create the USB drive.
Open the balenaEtcher software.
![balenaEtcher](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/balenaEtcher.png)
Click `Flash from file`, select the downloaded Ubuntu system ISO image file, choose the target disk as the corresponding USB drive, click Flash, wait for the flashing to complete, and then eject the USB drive.
4. Install the system.
Insert the USB drive into the computer where you want to install Ubuntu, power it on, and use the shortcut key (which varies by computer model and brand; check the official website of your computer's brand) or advanced startup to enter BIOS settings. Set the USB drive as the first boot option, save and exit. The system will then restart the computer and enter the USB installation interface. Select `Try and Install Ubuntu` to install the system, then follow the prompts to complete the installation. After installation, the computer will automatically restart, and you can then enter the system.

## FAQ
If you choose to connect to the network during installation, the installation time may be longer because Ubuntu's mirror sources are not directly accessible in China. You can choose not to connect to the network and manually set the mirror source afterward, which will significantly shorten the installation time.

## Summary
This article mainly introduced how to switch a computer from Windows to Ubuntu. I hope it helps you.


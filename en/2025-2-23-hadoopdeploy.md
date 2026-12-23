---
layout: post
title: How to Deploy a Hadoop Cluster (Part 1)
subtitle: Let's simply deploy a Hadoop 3.x cluster using VMware virtual machines
date: 2025-2-23
author: Byolio
header-img: img/hadoopdeploy.jpg
catalog: true
tags:
  - linux
  - hadoop
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/02/23/hadoopdeploy/
---

> 🌐 [中文](https://www.byolio.blog/2025/02/23/hadoopdeploy/) | [English](https://www.byolio.blog/en/2025/02/23/hadoopdeploy/)

> This article mainly introduces the process of setting up the virtual machines required for a Hadoop 3.x cluster

## What is Hadoop
Hadoop is an open-source distributed computing framework developed by the Apache Foundation, used for storing and analyzing large-scale datasets. It is a reliable, scalable distributed computing ecosystem that enables users to process massive amounts of data on a cluster of multiple computers using a simple programming model. It is one of the core components of big data.

## Why deploy a Hadoop cluster
In the era of big data, data volume grows exponentially, and traditional single-machine processing can no longer meet the demand. A Hadoop cluster can distribute data across multiple computers and process massive data through parallel computing, thereby improving data processing efficiency and speed.

## What is needed to deploy a Hadoop cluster
1. VMware 17.5 or later; other 17.x versions are not recommended because VMware officially warned that they have USB security vulnerabilities
2. JDK and a Hadoop 3.x version compatible with it
3. CentOS 7 ISO image file
4. Because this blog will create 4 virtual machines to form a cluster, it is recommended to have at least `16G` of memory, use an SSD, have at least `160G` of remaining space, and have a 16-core CPU (at least 4G of memory, 40G of storage, and 4 cores per machine)
5. Some Linux knowledge


## Deploy a Hadoop cluster
The following describes how to deploy a Hadoop 3.x cluster in VMware virtual machines (please make sure you have installed VMware 17.5 or later):
### 1. Configure the CentOS system
Open VMware, click Create a New Virtual Machine, select Custom (advanced) mode -> the corresponding VMware version -> Install the operating system later -> select Linux, choose Red Hat Enterprise Linux 7 64-bit (CentOS 7.x) as the version -> set the installation name, location, number of cores, memory size, network type NAT, storage size, and select multiple files for storage and their location (select SCSI controller and SCSI disk for the hard disk), then click Finish.
Then open the virtual machine properties, select CD/DVD, choose Use ISO image file, select the CentOS 7 ISO image file you downloaded, and make sure the network adapter's network connection mode is NAT, then click OK.
### 2. Install the CentOS system
Power on the virtual machine, select the language and keyboard layout, then enter the installation interface. For Software Selection, choose Minimal Install (no GUI) or GNOME Desktop (with GUI, recommended for beginners), then click OK.
* Note: If you choose GNOME Desktop, you can select Compatibility Libraries, Legacy X Windows System Compatibility, Development Tools, etc.

Open Installation Destination, select I will configure partitioning and click Done, then add the partitions and their sizes, and click Done.
* Note: The `/boot` partition should be set to `1G` or more with the `ext4` file system, the `swap` partition should be set to `2G` or more with the `swap` file system, and the `/` partition should be set to the remaining space with the `ext4` file system.

Configure the hostname and other information, then click Begin Installation.
* Note: If your memory is relatively small, you can disable kdump during the learning process to save some memory.
Set the root password and the user and password, wait for the installation and reboot, accept the license, and complete the CentOS system installation.

### 3. Configure VMware NAT network mode
Click Edit on VMware, click Virtual Network Editor, click Change Settings -> Add Network, select VMnet8, select NAT mode, you can modify the NAT gateway, then click OK.

### 4. Configure the hostname and static address
#### 4.1 Configure the hostname
```bash
vim /etc/hostname
```
Change the content in the file to the hostname you want, then save and exit.
#### 4.2 Configure a static address
```bash
vim /etc/sysconfig/network-scripts/ifcfg-ens33
```
Change `BOOTPROTO` in the file to `static`, then change `IPADDR` to the IP address you want, add the subnet mask `NETMASK` and set it to `255.255.255.0`, add the gateway `GATEWAY` and set it to the NAT gateway in the VMware Virtual Network Editor, add `DNS1` and set it to the DNS server you want (such as Google's server: `8.8.8.8`), leave the rest unchanged, then save and exit.
* Note: The IP addresses of IPADDR and GATEWAY must be in the same subnet as the IP address of the NAT gateway in the VMware Virtual Network Editor, and the IP addresses of IPADDR and GATEWAY must not conflict with IP addresses in the subnet where the Windows host resides.

## FAQ
### Why choose NAT as the network type?
NAT stands for NETWORK ADDRESS TRANSLATION, which is a technology that translates private IP addresses into public IP addresses and enables communication between different networks. With IPv4 addresses now exhausted, NAT technology can effectively solve the problem of insufficient IP addresses and provide users with more stable network connections.
When used with virtual machines, NAT can translate the IP addresses of Windows and the virtual machine into the same subnet, enabling Windows access and communication between virtual machines, without conflicting with IP addresses in the subnet where the Windows host resides or affecting the Windows network.

### How to install and use the vim editor?
vim is a powerful text editor and can be downloaded with the following command:
```bash
yum install vim
```
In command mode, type `i` to enter edit mode, type `esc` to exit edit mode, and type `:wq` to save and exit the vim editor.


## Summary
This article mainly introduces the process of setting up the virtual machines required for a Hadoop 3.x cluster. I hope it is helpful to you.

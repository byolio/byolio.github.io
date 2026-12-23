---
layout: post
title: How to Deploy a Hadoop Cluster (Part 4)
subtitle: Let's learn some extended knowledge about the Hadoop deployment process
date: 2025-3-16
author: Byolio
header-img: img/hadoopExtend.jpg
catalog: true
tags:
  - linux
  - hadoop
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/03/16/hadoopExtend/
---

> 🌐 [中文](https://www.byolio.blog/2025/03/16/hadoopExtend/) | [English](https://www.byolio.blog/en/2025/03/16/hadoopExtend/)

> This article mainly introduces the related extended content in the Hadoop deployment process, to facilitate the subsequent Hadoop deployment operations

## Introduction
In [How to Deploy a Hadoop Cluster (Part 3)](https://byolio.top/2025/03/12/hadoopCopy/), I have completed the cloning of the virtual machines. Next, we need to learn some additional extended knowledge to facilitate the subsequent Hadoop cluster deployment operations

## Users and User Permissions
During the startup of the Hadoop cluster, because the root user has excessive permissions, Hadoop does not allow us to start the Hadoop cluster directly with the root user in order to ensure the security of the Hadoop cluster. Therefore, we need to use a regular user to start the Hadoop cluster, and we need to grant the regular user operational permissions for Hadoop so that the regular user can use the Hadoop cluster
### Basic User Commands
In Linux, we can use the following commands to create users, set user passwords, switch users, view users, exit users, and perform other operations
```bash
# 创建普通用户(在root下执行)
useradd username
# 设置普通用户密码(在root下执行)
passwd username
# 切换用户
su username
# 查看当前用户
whoami
# 退出当前用户
exit
```
* Note: username is the user name, which can be modified as needed
### How to Solve the Problem of Hadoop Cluster Startup Failure Caused by Using the root User
First, move yourself to the directory where Hadoop is located, then use the following command to change the owner and group operation permissions of Hadoop
```bash
chown -R username:usernameGroup hadoopdirectory
```
* Note: username is the user name, usernameGroup is the user group name, and hadoopdirectory is the name of the directory where Hadoop is located, which can be modified as needed
In this way, you can grant the regular user operational permissions for the Hadoop folder so that the regular user can use the Hadoop cluster
### Solving the Passwordless SSH Login Problem Between Regular Users
Different users use different SSH keys, so we need to send the SSH public key of the newly created regular user to the users on other servers in the Hadoop cluster so that other users can perform passwordless login when connecting to this regular user via SSH. For the specific commands, you can refer to the previous [content](https://byolio.top/2025/03/12/hadoopCopy/#%E9%85%8D%E7%BD%AEssh%E5%85%8D%E5%AF%86%E7%99%BB%E5%BD%95); just change `ssh-copy-id hostname` in it to `ssh-copy-id username@hostname`
* Note: username is the user name, and hostname is the host name, which can be modified as needed. This operation is only needed between the regular users deploying the cluster

## Transferring with scp and rsync Commands
scp and rsync are commonly used file transfer commands in Linux. They can be used to transfer files from one server to another server, from one server to the local machine, or from the local machine to another server. The specific commands are as follows (it is recommended to configure passwordless SSH login before use):
```bash
scp -r /home/user/source/ username@hostname:/path/to/destination
```
* Note: source is the source file path, username is the user name of the target server, hostname is the host name of the target server, and /path/to/destination is the target file path
```bash
rsync -av /home/user/source/ username@hostname:/path/to/destination
```
* Note: source is the source file path, username is the user name of the target server, hostname is the host name of the target server, and /path/to/destination is the target file path

## How to Disable the Firewall
During the use of a Hadoop cluster, the firewall is generally applied to the Hadoop cluster as a whole, so we need to disable the firewall on each server so that the Hadoop cluster can ping and communicate normally. The specific commands are as follows:
```bash
systemctl stop firewalld
systemctl disable firewalld
```
* Note: the above commands need to be executed on each Hadoop cluster server

## FAQ
### The Regular User Still Has Permission Issues After Switching the User and Group
If the regular user still has permission issues after switching the user and group, you can try using the following command to grant the user operational permissions for the Hadoop folder
```bash
chmod -R 777 hadoopdirectory
```
* Note: hadoopdirectory is the name of the directory where Hadoop is located, which can be modified as needed; `777` grants all permissions to everyone. If you do not want to grant all permissions to everyone, you can modify it as needed
### Why Does scp or rsync Sometimes Copy the Directory Itself After Use?
The last slash in `/home/user/source/` of scp and rsync cannot be removed; otherwise, while copying the files in the directory, the directory itself will also be copied
### Does rsync Support Directly Copying Files or Directories Between Two Remote Hosts?
rsync does not support directly copying files or directories between two remote hosts, and using it will result in an error. Therefore, if you need to directly copy files or directories between two remote hosts, you need to use the scp command
### What Is the Difference Between rsync and scp?
scp is overwrite copying; even if the target file already exists, it will overwrite the target file, whereas rsync is incremental copying, meaning that if the target file already exists, it will only copy the changed part of the file and will not overwrite the target file \
Therefore, if you use scp to copy files the first time and later modify the files, then using rsync to copy the files will copy the changed part of the files to the target file without overwriting the target file, and it will also be faster

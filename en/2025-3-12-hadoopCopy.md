---
layout: post
title: How to Deploy a Hadoop Cluster (Part 3)
subtitle: Let's clone VMware virtual machines and configure them
date: 2025-3-12
author: Byolio
header-img: img/hadoopCopy.jpg
catalog: true
tags:
  - linux
  - hadoop
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/03/12/hadoopCopy/
---
> 🌐 [中文](https://www.byolio.blog/2025/03/12/hadoopCopy/) | [English](https://www.byolio.blog/en/2025/03/12/hadoopCopy/)

> This article mainly introduces how to clone VMware virtual machines and configure the cloned virtual machines.

## Preface
In [How to Deploy a Hadoop Cluster (Part 2)](https://byolio.top/2025/03/02/InstallJdkHadoop/), I have already configured the JDK dependencies for one virtual machine and installed Hadoop. Next, we need to clone enough VMware virtual machines to simulate the scenario of many servers in a cluster.

## How many servers should be set up
Although I recommend setting up 7 servers when building a Hadoop cluster:
* 3 servers for building Hadoop's DataNode cluster
* 1 server for building the NameNode node of the Hadoop cluster
* 1 server for building the SecondaryNameNode node of the Hadoop cluster
* 1 server for building the ResourceManager node of the Hadoop cluster
* 1 server for building the JobHistory node of the Hadoop cluster
This can better simulate a production cluster scenario.
However, due to the limited performance of personal computers, when learning about Hadoop clusters, we can set up 3 servers as follows:
* One server for building the DataNode, NameNode, and JobHistory nodes of the Hadoop cluster
* One server for building the DataNode and SecondaryNameNode nodes of the Hadoop cluster
* One server for building the DataNode and ResourceManager nodes of the Hadoop cluster
to maximize the purpose of learning about Hadoop clusters.

Note: Be sure to place the NameNode, SecondaryNameNode, and ResourceManager nodes separately on different servers, as this can better simulate a production cluster scenario.

## How to correctly clone a virtual machine (this step requires shutting down the virtual machine to be cloned first)
We can use VMware's clone function to clone virtual machines, which can complete cluster setup more quickly.
Click the virtual machine, right-click and select Manage -> Clone to enter the clone interface. In the clone method, select Full Clone, then click Next, choose the name and location of the cloned virtual machine, and click Finish.

Then open the settings interface of the newly cloned virtual machine -> Network Adapter -> Advanced, then click Generate next to the MAC address (MAC addresses on the same network must be different and unique to prevent network connection problems), and click OK.

## How to configure virtual machines
If you have already cloned at least three virtual machines, next we need to open the newly created virtual machines and configure them.

* Note: Please do not open more than one newly created virtual machine at the same time, otherwise network connection problems may occur. Please complete the configuration on one virtual machine before opening another virtual machine for configuration.
### Configure hostname and static address
#### Configure hostname
```bash
vim /etc/hostname
```
Change the content in the file to the hostname you want (it must be different from other hosts), then save and exit.
#### Configure static address
```bash
vim /etc/sysconfig/network-scripts/ifcfg-ens33
```
Change IPADDR in it to the IP address you want (it needs to be on the same subnet as the other Hadoop hosts), then save and exit.

After modifying the hostname and IP address of all hosts, this step is complete.

### Configure the hosts file
To facilitate subsequent cluster configuration and prevent the need for a large number of configuration changes after virtual machine IPs are modified, we need to configure the hosts file. This makes it convenient to use hostnames in the cluster to access other hosts.
#### Configure the Linux hosts file
```bash
vim /etc/hosts
```
At the end, add hostnames and IP addresses in the following format: ip hostname
For example:
```bash
192.168.138.128 hadoop101    # ip 主机名
192.168.138.129 hadoop103
192.168.138.130 hadoop104
```
* Note: Replace the IP addresses and hostnames with the Hadoop IP addresses and hostnames, and ensure that IP addresses and hostnames correspond one-to-one.

After all hosts have been configured as above, the Linux hosts file configuration is complete.

#### Configure the Windows hosts file
Open the `hosts` file at `C:\Windows\System32\drivers\etc\`. At the end, add hostnames and IP addresses in the following format: ip hostname
For example:
```txt
192.168.138.128 hadoop101
192.168.138.129 hadoop103
192.168.138.130 hadoop104
```
* Note: Replace the IP addresses and hostnames with the Hadoop IP addresses and hostnames, and ensure that IP addresses and hostnames correspond one-to-one.
#### Check whether the configuration is successful
On a Hadoop host, use the `ping hostname` command to test whether the configuration is successful, for example:
```bash
ping hadoop103
```
If it can be pinged successfully, the configuration is successful.

### Configure SSH passwordless login
In Hadoop, when we use one server to control other servers via SSH, a password is required, so we need to configure SSH passwordless login to save a lot of time entering passwords.
The code is as follows:
```bash
ssh-keygen -t rsa
```
This is used to generate a key. Press Enter all the way. The generated key is in the `~/.ssh/` directory, where `id_rsa` is the private key and `id_rsa.pub` is the public key.
Then use
```bash
ssh-copy-id hostname
```
to copy the public key to other hosts, where `hostname` is the hostname of another host, for example:
```bash
ssh-copy-id hadoop103
```
* Note:
    1. When copying the public key, you will be prompted to enter the password of the other host. After entering it, the copy is successful.
    2. When copying the public key, you need to use the command to copy the public key to all hosts, including yourself; otherwise, login may fail.

After configuring SSH passwordless login for each host, the SSH passwordless login configuration for the Hadoop hosts is complete.

#### 
## FAQ
### Why shut down before cloning?
Because when cloning a virtual machine, all files of the virtual machine are copied, including some cache and temporary files. These files are automatically cleared after shutdown. If you clone directly without shutting down, these files may cause the cloned virtual machine to fail to start normally.
### What is the hosts file used for?
When an operating system (such as Windows, Linux, macOS, etc.) performs domain name resolution, it first checks the entries in the hosts file. If there is a matching entry in the file, the system uses that IP address directly without querying an external DNS server.
### Why can giving the public key to other hosts enable passwordless login?
When using SSH for remote login, the client uses its private key to decrypt encrypted data sent by the server to prove that it possesses the private key matching the public key in authorized_keys, thereby completing identity authentication and allowing login. The copied public key is added to the authorized_keys file, so in subsequent login processes, the client automatically uses that public key for verification.

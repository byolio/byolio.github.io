---
layout: post
title: How to Deploy a Hadoop Cluster (Part 6)
subtitle: >-
  Let's Complete the Initialization, Start/Stop, and Removal of the Hadoop
  Cluster
date: 2025-3-30
author: Byolio
header-img: img/hadoopStart.jpg
catalog: true
tags:
  - linux
  - hadoop
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/03/30/hadoopStart/
---

> 🌐 [中文](https://www.byolio.blog/2025/03/30/hadoopStart/) | [English](https://www.byolio.blog/en/2025/03/30/hadoopStart/)

> This article mainly introduces the final initialization, start/stop, and removal steps of the Hadoop deployment process.

## Introduction
After the previous virtual machine deployment and the installation and configuration of the Hadoop cluster and its dependencies, we now need to complete the final step of the Hadoop cluster -- initialization, start/stop, and removal.

## Configure the workers configuration file
First, add a configuration file to specify all nodes in the Hadoop cluster.
```bash
cd /path/to/hadoopfile/etc/hadoop/
vim workers
```
* Note: /path/to/hadoopfile/ is the Hadoop installation directory; modify it as needed.
Add the hostnames of all nodes in it, one node per line, for example:
```bash
hadoopname01
hadoopname02
```

## Initialize HDFS
```bash
cd /path/to/hadoopfile/ # Enter the Hadoop installation directory
```
* Note: /path/to/hadoopfile/ is the Hadoop installation directory; modify it as needed.
Before starting HDFS for the first time, you need to format the NameNode:
```bash
hdfs namenode -format 
```
* Note: Formatting the NameNode should be performed on the NameNode node; the 2NN (Secondary NameNode) node does not need to be formatted.

## Start the cluster
### Start HDFS
First switch to a non-root account; the reason was explained in the previous [article](https://byolio.top/2025/03/16/hadoopExtend/).
```bash
su - hadoopName # Switch to the hadoop user
```
* Note: hadoopName is a non-root user; modify it as needed.
```bash
start-dfs.sh # Start HDFS
```
* Note: Starting HDFS should be performed on the NameNode node; other nodes such as 2NN (Secondary NameNode) do not need to run the start command.

### Start YARN
```bash
start-yarn.sh # Start YARN
```
* Note: Starting YARN should be performed on the ResourceManager node; other nodes do not need to run the start command.

### Start historyserver
```bash
/path/to/hadoopfile/bin/mapred --daemon start historyserver
```
* Note: /path/to/hadoopfile/ is the Hadoop installation directory; modify it as needed. Starting historyserver should be performed on the JobHistoryServer node; other nodes do not need to run the start command.
### Check cluster status
```bash
jps
```
If you see processes other than jps on the corresponding nodes, the cluster has started successfully.

## Stop the cluster
### Stop historyserver
```bash
/path/to/hadoopfile/bin/mapred --daemon stop historyserver
```
* Note: /path/to/hadoopfile/ is the Hadoop installation directory; modify it as needed. Stopping historyserver should be performed on the JobHistoryServer node; other nodes do not need to run the stop command.
### Stop YARN
```bash
stop-yarn.sh # Stop YARN
```
* Note: Stopping YARN should be performed on the ResourceManager node; other nodes do not need to run the stop command.
### Stop HDFS
```bash
stop-dfs.sh 
```
* Note: Stopping HDFS should be performed on the NameNode node; other nodes such as 2NN (Secondary NameNode) do not need to run the stop command.
## Check cluster status
```bash
jps
```
If you do not see processes other than jps, the cluster has stopped successfully.

## Remove the cluster
If there is a configuration problem, you can remove the cluster and redeploy it.
```bash
rm -rf /path/to/data
```
* Note: /path/to/data is the Hadoop data directory; modify it as needed to delete the Hadoop data directory.
```bash
rm -rf /path/to/logs
```
* Note: /path/to/logs is the Hadoop log directory; modify it as needed to delete the Hadoop log directory.

Then re-initialize and format HDFS.
* Note: Each DataNode node needs to have its corresponding Hadoop data directory deleted, as well as the Hadoop log directory on each node.

## FAQ
### Why does starting the cluster report an error after configuring workers
1️⃣ Make sure that each node's hostname is correctly configured in the workers file, and also ensure that the corresponding hostname and IP address are correctly configured in the /etc/hosts file.
2️⃣ Each line in the workers file can only configure the hostname of one node; it cannot configure multiple node hostnames.
3️⃣ There must not be any spaces or comment lines.
### Why format the NameNode
The main purpose of formatting the NameNode is to initialize or reinitialize HDFS metadata, including the directory structure of the file system, file block information, permissions, etc.
### The correct start and stop order and why
#### Start order
1️⃣ Start NameNode (HDFS metadata management)
2️⃣ Start Secondary NameNode (merge metadata logs; optional)
3️⃣ Start DataNode (store HDFS data blocks)
4️⃣ Start ResourceManager (YARN task scheduling)
5️⃣ Start NodeManager (Worker nodes that execute computing tasks)
6️⃣ Start JobHistory Server (store the history of completed jobs)
#### Stop order
1️⃣ Stop JobHistory Server (ensure historical data is fully written)
2️⃣ Stop NodeManager (prevent running tasks from being forcibly interrupted)
3️⃣ Stop ResourceManager (prevent YARN from continuing to accept new tasks)
4️⃣ Stop DataNode (avoid HDFS mistakenly determining that data is lost)
5️⃣ Stop Secondary NameNode (avoid log merge errors after NameNode is stopped)
6️⃣ Stop NameNode (stop it last to ensure metadata integrity)
#### Why follow this order
1️⃣ HDFS must be started first because YARN and JobHistory Server depend on HDFS.
2️⃣ DataNode must be started after NameNode; otherwise it will enter safe mode (if some DataNodes have not yet responded or HDFS data is inconsistent, NameNode will enter Safe Mode to prevent erroneous data from being written to the system).
3️⃣ JobHistory Server needs to be started after YARN; otherwise job history cannot be saved.
4️⃣ The stop order is the reverse, ensuring metadata integrity and preventing NameNode from mistakenly determining that data is lost.
### Why delete the data directory and logs directory
1️⃣ The old data directory stores previous block data, while formatting the NameNode reinitializes metadata. If the old data still exists, the new metadata may not match the actual storage, causing errors or data inconsistency.
2️⃣ Log confusion: old logs in the logs directory may confuse debugging information for the new system, making troubleshooting difficult.

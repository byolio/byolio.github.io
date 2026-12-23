---
layout: post
title: How to Deploy a Hadoop Cluster (Part 5)
subtitle: >-
  Let's complete the basic configuration of the Hadoop cluster configuration
  files
date: 2025-3-23
author: Byolio
header-img: img/hadoopConf.jpg
catalog: true
tags:
  - linux
  - hadoop
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/03/23/hadoopConf/
---

> 🌐 [中文](https://www.byolio.blog/2025/03/23/hadoopConf/) | [English](https://www.byolio.blog/en/2025/03/23/hadoopConf/)

> This article mainly introduces the basic configuration of the relevant configuration files during the Hadoop deployment process.

## Introduction
In [How to Deploy a Hadoop Cluster (Part 4)](https://byolio.top/2025/03/16/hadoopExtend/), I already described some points to note during configuration. Next, we need to configure the configuration files, which will be used for the subsequent startup of the Hadoop cluster and the implementation of its functions.

## Configure HDFS
`HDFS` (Hadoop Distributed File System) is one of the core components of the `Apache Hadoop` ecosystem. It is a distributed file system designed specifically for big data storage and processing.
### Open the Configuration File

```bash
cd /path/to/hadoopfile/ # Enter the Hadoop installation directory
cd etc/hadoop/ # Enter the Hadoop configuration file directory
cd hdfs-site.xml # Enter the HDFS configuration file
```
* Note: /path/to/hadoopfile/ is the Hadoop installation directory. Modify it as needed.
### Configuration File Content

```xml
<configuration>
<property>
  <name>dfs.namenode.http-address</name>
  <value>hadoopname01:9870</value>
</property>
<property>
  <name>dfs.namenode.secondary.http-address</name>
  <value>hadoopname02:9868</value>
</property>
</configuration>
```
* Note: hadoopname01 is the hostname of the namenode, 9870 is the port number of the namenode, hadoopname02 is the hostname of the secondarynamenode, and 9868 is the port number of the secondarynamenode. Modify them as needed. It is recommended to use different hostnames for hadoopname01 and hadoopname02 to achieve high availability of the Hadoop cluster.
### Explanation of Configuration Content
1. dfs.namenode.http-address - hadoopname01:9870
This property specifies the HTTP address of the HDFS NameNode, which is used to access the NameNode through the Web UI. hadoopname01:port01 indicates the host address and port number of the NameNode. Through this address, users can access the HDFS Web UI (usually the NameNode management page) to manage the file system, view the file directory structure, view the distribution of file blocks, and perform other operations.
2. dfs.namenode.secondary.http-address - hadoopname02:9868
This property specifies the HTTP address of the HDFS Secondary NameNode, which is used to access the Secondary NameNode through the Web UI. hadoopname02:6868 indicates the host address and port number of the Secondary NameNode. The main function of the Secondary NameNode is to periodically download HDFS metadata (fsimage and edits logs), merge and compress them, and upload the results back to the NameNode. Through this address, users can access the Secondary NameNode web management interface and view its running status and other information.

## Configure YARN
`YARN` (Yet Another Resource Negotiator) is another core component of the `Apache Hadoop` ecosystem. It is a resource management and scheduling system used to coordinate and manage computing resources in the cluster.
### Open the Configuration File
```bash
cd /path/to/hadoopfile/ # Enter the Hadoop installation directory
cd etc/hadoop/ # Enter the Hadoop configuration file directory
cd yarn-site.xml # Enter the YARN configuration file
```
* Note: /path/to/hadoopfile/ is the Hadoop installation directory. Modify it as needed.
### Configuration File Content

```xml
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
  <property>
    <name>yarn.resourcemanager.hostname</name>
    <value>hadoopname03</value>
  </property>
  <property>
    <name>yarn.nodemanager.env-whitelist</name>
    <value>JAVA_HOME,HADOOP_COMMON_HOME,HADOOP_HDFS_HOME,HADOOP_CONF_DIR,CLASSPATH_PREPEND_DISTCACHE,HADOOP_YARN_HOME,HADOOP_MAPRED_HOME</value>
  </property>
<property>
    <name>yarn.log-aggregation-enable</name>
    <value>true</value>
  </property>

  <property>
    <name>yarn.log.server.url</name>
    <value>http://hadoopname01:19888/jobhistory/logs</value>
  </property>

  <property>
    <name>yarn.log-aggregation.retain-seconds</name>
    <value>604800</value>
  </property>
</configuration>
```
* Note: hadoopname03 is the hostname of the resourcemanager. Modify it as needed. hadoopname02 is the hostname of the logserver. Modify it as needed.
### Explanation of Configuration Content
1. yarn.nodemanager.aux-services - mapreduce_shuffle This property defines the auxiliary services enabled on the YARN NodeManager. Here, mapreduce_shuffle specifies that the Shuffle process of MapReduce jobs will be handled by the NodeManager. Shuffle is a key step in MapReduce jobs, responsible for transferring data between the Map phase and the Reduce phase. Enabling the mapreduce_shuffle service means that the NodeManager will provide this function for MapReduce jobs.
2. yarn.resourcemanager.hostname - hadoopname03 This property specifies the hostname or address of the YARN ResourceManager. hadoopname03 is the hostname of the YARN resource manager, which is responsible for managing computing resources in the cluster, scheduling jobs, and coordinating task execution.
3. yarn.nodemanager.env-whitelist - JAVA_HOME,HADOOP_COMMON_HOME,HADOOP_HDFS_HOME,HADOOP_CONF_DIR,CLASSPATH_PREPEND_DISTCACHE,HADOOP_YARN_HOME,HADOOP_MAPRED_HOME This property sets the whitelist of NodeManager environment variables. When the NodeManager starts, it reads and allows these environment variables from the whitelist. These variables usually point to Hadoop- and Java-related environment configurations, such as JAVA_HOME, HADOOP_COMMON_HOME, and so on. This setting ensures that the NodeManager can access the correct environment variables so that tasks can run and be managed properly.
4. yarn.log-aggregation-enable - true This property enables YARN's log aggregation function. When set to true, YARN aggregates the log files of all executed tasks into a centralized location instead of storing them on individual nodes. This helps simplify log management, especially when dealing with large-scale clusters.
5. yarn.log.server.url - `http://hadoopname01:19888/jobhistory/logs` This property specifies the URL of the log server. `http://hadoopname01:19888/jobhistory/logs` is the web interface address of the YARN log server, through which you can view the logs of jobs in the cluster. Users can visit this address to view job execution logs, error information, and detailed running status.
6. yarn.log-aggregation.retain-seconds - 604800 This property sets the retention duration of logs after aggregation (in seconds). 604800 seconds is equivalent to 7 days. This means that YARN will retain aggregated job logs for 7 days, and logs exceeding this duration will be automatically deleted. This setting helps administrators manage storage space and prevents log files from occupying disk space without limit.

## Configure MapReduce
`MapReduce` is the core computing model of the `Apache Hadoop` ecosystem. It is a programming model and implementation framework for processing large-scale datasets. The design of MapReduce is inspired by functional programming, and it decomposes complex distributed computing problems into two main phases: Map and Reduce.
### Open the Configuration File
```bash
cd /path/to/hadoopfile/ # Enter the Hadoop installation directory
cd etc/hadoop/ # Enter the Hadoop configuration file directory
cd mapred-site.xml # Enter the MapReduce configuration file
```
* Note: /path/to/hadoopfile/ is the Hadoop installation directory. Modify it as needed.
### Configuration File Content

```xml
<configuration>
<property>
  <name>mapreduce.framework.name</name>
  <value>yarn</value>
</property>
<property>
  <name>mapreduce.jobhistory.address</name>
  <value>hadoopname01:10020</value>
</property>
<property>
  <name>mapreduce.jobhistory.webapp.address</name>
  <value>hadoopname01:19888</value>
</property>
</configuration>
```
* Note: hadoopname01 is the hostname of the jobhistory. Modify it as needed. hadoopname01 is the hostname of the logserver. Modify it as needed.
### Explanation of Configuration Content
1. mapreduce.framework.name - yarn This property specifies the execution framework for MapReduce jobs. Setting it to yarn here means that MapReduce jobs will be scheduled and executed by the YARN (Yet Another Resource Negotiator) framework. YARN is Hadoop's resource manager, used to dynamically allocate computing resources to different jobs.
2. mapreduce.jobhistory.address - hadoopname01:10020 This property specifies the address of the MapReduce job history server. hadoopname01:10020 is the server address and port where job history information is stored. After a MapReduce job completes, the related job history information will be recorded on this server for subsequent query and analysis.
3. mapreduce.jobhistory.webapp.address - hadoopname01:19888 This configuration defines the access address of the web interface of the MapReduce job history server. hadoopname01:19888 is the URL of the job history web application. You can access this address through a browser to view and manage the historical data of completed MapReduce jobs, such as job status, execution time, task statistics, and other information.

## Configure core-site
`core-site.xml` is a core configuration file in the `Apache Hadoop` ecosystem, and it contains the global configuration information of the Hadoop cluster. This file defines Hadoop's core properties, such as the Hadoop name, data storage path, file system implementation class, and so on.
### Open the Configuration File
```bash
cd /path/to/hadoopfile/ # Enter the Hadoop installation directory
cd etc/hadoop/ # Enter the Hadoop configuration file directory
cd core-site.xml # Enter the core configuration file
```
* Note: /path/to/hadoopfile/ is the Hadoop installation directory. Modify it as needed.
### Configuration File Content

```xml
<configuration>
<property>
  <name>fs.defaultFS</name>
  <value>hdfs://hadoopname01:8020</value>
</property>
<property>
  <name>hadoop.tmp.dir</name>
  <value>/path/to/data</value>
</property>
<property>
  <name>hadoop.http.staticuser.user</name>
  <value>byolio</value>
</property>
</configuration>
```
* Note: hadoopname01 is the hostname of the namenode. Modify it as needed. /path/to/data is the data storage path. Modify it as needed. byolio is the Hadoop username. Modify it as needed.
### Explanation of Configuration Content
1. fs.defaultFS - hdfs://hadoopname01:8020
This is the internal URI of the default file system of the Hadoop Distributed File System (HDFS). It specifies the NameNode server address and port of HDFS (hadoopname01:8020). All file operations will use this address by default unless a file system is explicitly specified.
2. hadoop.tmp.dir - /path/to/data
This property sets the temporary directory path for Hadoop. Hadoop stores various temporary files and intermediate data in this directory. This includes the local storage locations of the NameNode and DataNode, temporary files of MapReduce jobs, and so on. It is recommended to set this directory on a disk with sufficient space.
3. hadoop.http.staticuser.user - byolio
This configuration defines the static username for the Hadoop Web UI (such as the HDFS NameNode Web UI, ResourceManager Web UI, etc.). When accessing HDFS files through the web interface, this user identity will be used. This is important for proxy access and permission control.

## FAQ
### Why configure the job history server function
After a MapReduce job finishes running, the ResourceManager no longer saves the detailed information and logs of these jobs. The job history server needs to be configured to save this information so that administrators and developers can view the execution details of completed jobs for troubleshooting errors.

### Why configure the log aggregation function
Without log aggregation enabled, the logs of each node are stored locally, which makes querying, accessing, and analyzing logs complicated, especially when the cluster is large. After log aggregation is enabled, the logs of all jobs are stored in a centralized location, simplifying log search and management.

### Why can't operations such as deletion be performed on the Hadoop Web UI
If no static username is configured, the Hadoop Web UI uses the default dr.who user, which does not have permission to perform operations such as deletion on the Hadoop Web UI. Therefore, the static username needs to be configured as a username that has permission to perform operations such as deletion, so that administrators and developers can perform operations on the Hadoop Web UI.

### How to find the default configuration files and selectively configure them
Read the official documentation and inspect the source code to find:
1. core-default.xml: Contains the default core configuration information of Hadoop, such as the Hadoop name, data storage path, file system implementation class, and so on.
2. hdfs-default.xml: Contains the default configuration information of the Hadoop Distributed File System (HDFS), such as the HDFS NameNode server address and port, the DataNode's local storage location, temporary files of MapReduce jobs, and so on.
3. yarn-default.xml: Contains the default configuration information of Hadoop's resource management and scheduling system (YARN), such as the YARN resource manager address and port, the execution mode of MapReduce jobs, the log aggregation function, and so on.
4. mapred-default.xml: Contains the default configuration information of Hadoop's MapReduce framework, such as the execution mode of MapReduce jobs, the log aggregation function, the job history server function, and so on.
Then, based on their default configuration files, selectively configure the settings in core-site.xml, hdfs-site.xml, yarn-site.xml, and mapred-site.xml to implement a customized Hadoop cluster configuration.

### What are the commonly used configuration ports
Distributed systems involve a large number of services and processes. If ports are not predefined, different services or processes may use the same port, causing port conflicts and making services unavailable or the system unstable. Therefore, people use some commonly used default ports in Hadoop 3.x:
NameNode internal communication port: 8020/9000/9820
Hadoop web UI communication port: 9870
MapReduce web UI port: 8088
Job history server communication port: 19888

## Summary
This article mainly introduces the basic configuration of Hadoop cluster configuration files, including the configuration of the hdfs, yarn, mapreduce, core, and other configuration files, and provides the configuration file contents and explanations of the configuration contents, so that you can better understand the Hadoop cluster configuration files and better configure the Hadoop cluster to achieve high availability and high performance of the Hadoop cluster.

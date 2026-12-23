---
layout: post
title: How to Execute a MapReduce Task on Hadoop
subtitle: >-
  How to Import a Project and Upload a JAR File via IDEA and Execute a MapReduce
  Task on Hadoop
date: 2025-4-26
author: Byolio
header-img: img/MapReduce.jpg
catalog: true
tags:
  - linux
  - hadoop
  - java
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/04/26/hadoopMapReduce/
---

> 🌐 [中文](https://www.byolio.blog/2025/04/26/hadoopMapReduce/) | [English](https://www.byolio.blog/en/2025/04/26/hadoopMapReduce/)

> This article mainly introduces how to import a project and upload a JAR file via IDEA, and execute a MapReduce task on Hadoop (requires an already-written Java project and corresponding JAR file)

## Introduction
After starting the Hadoop cluster as described earlier, we can begin writing MapReduce tasks. This article mainly introduces how to import the project and packages via IDEA, upload the JAR file to Linux, and execute the MapReduce task on Hadoop.

## Import the Project Module and Required JAR Files
### Import the Project Module
Open IDEA, as shown in the figure:
![IDEAProject](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/IDEAProject.png)
Click `File` -> `New` -> `Project from Existing Sources`, select the directory where the already-written Java project is located, proceed through the steps, select JDK version 1.8 (Java 8), rewrite the `.iml` and `.idea` files, and finally click `Finish`.
### Import the Required JAR Files
Click `File` -> `Project Structure`, as shown in the figure:
![IDEAjar](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/IDEAjar.png)
Click `Libraries` -> `+` -> `Java`, select the required JAR files, and click `OK`.
### Import the Uploaded JAR File into the Module
Click `File` -> `Project Structure` -> `Modules` -> `Dependencies`, click `+` -> `Library`, select the previously uploaded JAR file, and click `OK`.

## Package the Project into a JAR File
![completejar](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/completejar.png)
Click `File` -> `Project Structure` -> `Artifacts`, click `+` -> `JAR` -> `From modules with dependencies`, select the previously imported `Module` and `Main Class`, click `OK`, then click `Apply` -> `OK`.

Then a JAR file will appear in the artifacts directory under the out directory. We can upload this JAR file to Linux via Xftp.

## How to Execute the JAR File
First upload the JAR file to Linux, then execute the following command on Linux:
```bash
hadoop jar /path/to/jarfile.jar /path/to/input/file /path/to/output 
```
* Note: /path/to/jarfile.jar is the path to the JAR file, /path/to/input/file is the input file, and /path/to/output is the output file path; modify them as needed.

## View the Output Results
Open the MapReduce Web UI to view the historical execution records of MapReduce tasks, determine whether the task succeeded, and check execution time and other information.


## FAQ

### Why is the /Path/to/input/file file not being read?
/input/file/file and /path/to/output are both paths on HDFS, so you need to upload the file to HDFS first and then execute the command. The command is as follows:
```bash
hadoop fs -put /path/to/local/file path/to/input/file
```
* Note: /path/to/local/file is the path to the local file, and /path/to/input/file is the path on HDFS; modify them as needed. If the path/to/input/file directory does not exist, you need to create the directory first. The command is as follows:
```bash
hadoop fs -mkdir path/to/input/file
```

### What should I do if the JAR file is not generated or is accidentally deleted?
Click `Build` -> `Build Artifacts` -> `Rebuild` to generate the JAR file.


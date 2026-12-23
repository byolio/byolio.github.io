---
layout: post
title: Tables in MySQL Directory Structure
subtitle: Tables in MySQL Directory Structure on Linux
date: 2024-12-6
author: Byolio
header-img: img/MySQLDir.jpg
catalog: true
tags:
  - mysql
  - linux
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2024/12/06/MySQLDataDir/
---

> 🌐 [中文](https://www.byolio.blog/2024/12/06/MySQLDataDir/) | [English](https://www.byolio.blog/en/2024/12/06/MySQLDataDir/)

> This article aims to introduce the directory structure for MySQL tables on Linux.


## Directory where MySQL stores tables
The directory structure for storing data in the database is as follows:
```bash
cd /var/lib/mysql
```
Select a database folder and enter it to view the table files inside.

## Table files for different engines
In the `InnoDB` engine,
1. In MySQL 5.7, table files have the suffix .ibd, and table data files have the suffix .frm
2. In MySQL 8.0, table files have the suffix .ibd, and table data is also written into them
You can use the `ibd2sdi` command to convert an .ibd file into a .txt file for viewing
```bash
ibd2sdi --dump-file=table.txt table.ibd
```
In the `MyISAM` engine,
1. The files storing table data are .MYD (data) and .MYI (index)
2. The file storing the table structure is .frm

## Independent tablespaces and the system tablespace
1. Independent tablespace (after MySQL 5.66):
   Tablespace files and table structure files are stored separately in the database folder
2. System tablespace (before MySQL 5.66):
    Tablespace files and table structure files are stored together in a file under `/var/lib/mysql`
(You can add the `innodb_file_-per_table` parameter under the `[server]段落` section in the my.cnf file and assign the corresponding value; 0 means use the system tablespace; 1 means use the independent tablespace)


## Views
A view is a virtual table. It does not store data, so it only generates a .frm file

## Summary
1. The suffix of table files depends on the storage engine type
2. The difference between independent tablespaces and the system tablespace is the storage location of tablespace files and table structure files
3. A view is a virtual table. It does not store data, so it only generates a .frm file

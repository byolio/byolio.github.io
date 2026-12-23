---
layout: post
title: How to Set Up MySQL 8.0 on Linux
subtitle: Let's quickly set up MySQL 8.0 on Linux
date: 2024-11-23T00:00:00.000Z
author: Byolio
header-img: img/linuxAndMysql.png
catalog: true
tags:
  - linux
  - mysql
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2024/11/23/mysqlOnServer/
---

> 🌐 [中文](https://www.byolio.blog/2024/11/23/mysqlOnServer/) | [English](https://www.byolio.blog/en/2024/11/23/mysqlOnServer/)

> This article aims to set up MySQL 8.0 on a CentOS 7 server.

Before setting up, you need to deploy a virtual machine or server and have some Linux knowledge.

## Why use Linux to deploy MySQL
I think there are four reasons:
1. `更接近真实场景`: Deploying MySQL on Linux is closer to real enterprise production environments than on Windows, helping you get familiar with server deployment and operations in advance.
2. `高性能支持`: Linux servers used by enterprises usually have higher software and hardware configurations, allowing better testing of MySQL performance. (This post only does a simple deployment and does not require an enterprise-level server)
3. `团队合作`: Deploying MySQL on Linux allows teams to log in to the server separately for management and development.
4. `集中管理`: Teams can build a unified database environment on Linux, avoiding development issues caused by differences in individual environments.

##  How to deploy MySQL 8.0 on Linux
Many people first think of using `Xftp`, `Cyberduck`, `FileZilla`, etc. to transfer RPM packages, but finding the corresponding RPM packages is itself not simple. Therefore, in this post I use a simpler and more efficient method: deploy `MySQL源` to download the `MySQL` RPM packages and install them (it's cool, isn't it).
1. Command to deploy the MySQL repository:
```bash
cd /opt
wget https://dev.mysql.com/get/mysql80-community-release-el7-7.noarch.rpm
sudo rpm -ivh mysql80-community-release-el7-7.noarch.rpm
```
(The RPM package should follow the format: software name + version number + release number + system version + hardware architecture platform + extension)
If `wget` does not exist, run the following code to download `wget`:
`yum install wget -y`


2. Deploy the core components of `MySQL` on the Linux system, including the `MySQL` service and necessary dependencies.
Before deployment, ensure these two dependencies exist:
```bash
rpm -qa | grep libaio
rpm -qa | grep net-tools
```
If the return is empty, install the dependencies:
```bash
yum install -y libaio
yum install -y net-tools
```
Pull the `MySQL` service and necessary dependencies:
```bash
wget http://example.com/mysql-community-common-8.0.25-1.el7.x86_64.rpm
wget http://example.com/mysql-community-client-plugins-8.0.25-1.el7.x86_64.rpm
wget http://example.com/mysql-community-libs-8.0.25-1.el7.x86_64.rpm
wget http://example.com/mysql-community-client-8.0.25-1.el7.x86_64.rpm
wget http://example.com/mysql-community-server-8.0.25-1.el7.x86_64.rpm
```
3. Install the `MySQL` service and necessary dependencies:
Because there are dependencies among the components, install them in the following order to prevent dependency errors:
```bash
rpm -ivh mysql-community-common-8.0.25-1.el7.x86_64.rpm
rpm -ivh mysql-community-client-plugins-8.0.25-1.el7.x86_64.rpm
rpm -ivh mysql-community-libs-8.0.25-1.el7.x86_64.rpm
rpm -ivh mysql-community-client-8.0.25-1.el7.x86_64.rpm
rpm -ivh mysql-community-server-8.0.25-1.el7.x86_64.rpm
```
Because `MariaDB` is forked from the `MySQL` source code branch, it conflicts with `MySQL`. Therefore, if a conflict error with `mariadb-libs` occurs, run the following code:
```bash
yum remove -y mariadb-libs
```
Then continue and complete the installation.

4. Start the `MySQL` service
```bash
systemctl start mysqld;
systemctl enable mysqld;
systemctl status mysqld;
```
5. Check whether the installation is complete:
`mysql --version`

## Other issues
### Database initialization
1. View the initialization password by entering the following command: \
`cat /var/log/mysqld.log` \
Find `A temporary password is generated for rootalocalhost: *******`
(Here `*******` is the initial password; copy it.) 
2. Log in to MySQL: \
`mysql -uroot -p` \
Then paste the initial password to log in.
3. Change the password: \
After entering, you need to change the password before you are allowed to continue. Run the following code:
```sql
alter user root'@'localhost' identified by '******';
```
Here `******` is the new password.

### Remote login
If you use a client to log in to `MySQL` remotely, you need to log in to `MySQL` and enter the following code to modify permissions:
```sql
USE mysql;
update user set host = '######' where user = 'root';
ALTER USER 'root'@'######' IDENTIFIED WITH mysql_native_password BY '******';
flush privileges;
```
(Here `######` is the address granted permissions; if it is only for learning, you can directly enter: `%`, and `******` is the new password)
Then log in from the client.
### Permission error
If `MySQL` permissions are modified incorrectly and you cannot log in to `MySQL`, you can run the following commands to skip permission checks
(To prevent the root user from damaging MySQL, you cannot directly use the root user to log in while skipping permissions):
```bash
systemctl stop mysqld;
useradd -r -s /bin/false mysql
chown -R mysql:mysql /var/lib/mysql
su -s /bin/bash mysql
mysqld --skip-grant-tables &
```
Then log in directly to MySQL and modify permissions.

## Summary
The above is my method for setting up MySQL on Linux. If you have any questions, please leave a comment in the comment section below.

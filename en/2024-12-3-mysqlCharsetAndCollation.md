---
layout: post
title: MySQL Character Sets and Collations
subtitle: A systematic discussion of MySQL character sets and collations
date: 2024-12-3
author: Byolio
header-img: img/MySQL.jpg
catalog: true
tags:
  - mysql
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2024/12/03/mysqlCharsetAndCollation/
---
> 🌐 [中文](https://www.byolio.blog/2024/12/03/mysqlCharsetAndCollation/) | [English](https://www.byolio.blog/en/2024/12/03/mysqlCharsetAndCollation/)

> This article aims to provide a systematic discussion of MySQL character sets and collations.

## What Are MySQL Character Sets and Collations
Character set: A character set defines the characters stored and their encoding. For example, `utf8mb4` is a character set that uses 4 bytes per character and is based on the Unicode character standard, while `latin1` is a Western European character set that uses 1 byte per character and is based on the ISO-8859-1 standard.
Collation: A collation defines, based on a character set, how strings are compared for sorting and size. For example, `utf8mb4_general_ci` (the collation in MySQL 5.7; MySQL 8.0 mainly uses `utf8mb4_0900_ai_ci`) is a collation based on the `utf8mb4` character set; it is case-insensitive and accent-insensitive.


## Classification of Character Sets and Collations
### Classification of Character Sets
1. Single-byte character sets: such as `latin1`, `cp1252`, etc.; each character occupies 1 byte.
2. Multi-byte character sets: such as `utf8`, `utf16`, etc.; each character occupies 1-4 bytes.
3. Variants of multi-byte character sets: such as `utf8`, `utf8mb4`; each character occupies 1-4 bytes and supports more Unicode characters.
4. Non-Unicode character sets: such as `gbk`, `big5`, etc.; each character occupies 2 bytes.

### Classification of Collations
1. `_ai`: Accent Insensitive
2. `_as`: Accent Sensitive
3. `_ci`: Case Insensitive
4. `_cs`: Case Sensitive
5. `_bin`: Binary
6. `_general`: looser collation (does not strictly follow the Unicode standard)
7. `unicode`: stricter collation (strictly follows the Unicode standard)
(Note: `_ai` and `_as` are collation rules for accents, `_ci` and `_cs` are collation rules for case, and `_bin` is a collation rule for binary comparison; compared with `_bin`, `_as_cs` has advantages in local language comparison.)

## Levels of Collations
```sql
# 存在四个级别的字符集和比较规则: (从高到低)
# 1. 服务器级别  server
# 2. 数据库级别  database
# 3. 表级别      table
# 4. 列级别      column
```
If character sets and collations are not specified, lower-level character sets and collations default to those of the higher level.

## Useful MySQL Commands
1. View character sets and collations
```sql
SHOW variables like '%character%';;
```
2. View the character set and collation of the current database and table
```sql
SHOW CREATE DATABASE db_name;
SHOW CREATE TABLE table_name;
```
3. Modify character sets and collations
```sql
# 修改数据库的字符集和比较规则
ALTER DATABASE db_name DEFAULT CHARACTER SET = utf8mb4 DEFAULT COLLATE = utf8mb4_general_ci;
# 修改表的字符集和比较规则
ALTER TABLE table_name CONVERT TO CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci;
# 修改列的字符集和比较规则
ALTER TABLE table_name MODIFY COLUMN column_name VARCHAR(255) CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci;
# 修改character_set_client, character_set_connection, character_set_results的字符集
(在会话层面修改字符集, global需要在配置文件中修改或直接在MySQL命令行中一个个指定修改)
SET NAMES utf8mb4;
# 指定修改会话字符集变量
SET @@session.character_set_client = utf8mb4;
# 指定修改会话比较规则变量
SET @@session.collation_connection = utf8mb4_general_ci;
# 指定修改全局字符集变量
SET GLOBAL character_set_server = utf8mb4;
# 指定修改全局比较规则变量
SET @@global.collation_server = utf8mb4_general_ci;
```
Because properly planning character sets, collations, and field defaults from the beginning when designing a database is a best practice, it can reduce modification costs and potential risks during subsequent maintenance; therefore, it is generally not recommended to modify the character sets and collations of databases and tables.
4. Specify character sets and collations at creation time
```sql
# 在创建数据库时指定字符集和比较规则
CREATE DATABASE db_name CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci;
# 在创建表时指定列的字符集和比较规则
CREATE TABLE table_name (
    column_name VARCHAR(255) CHARACTER SET = utf8mb4 COLLATE = utf8mb4_general_ci
);
```

## Summary
1. Character sets and collations are important concepts in MySQL database design; they determine how data is stored and compared.
2. When designing a database, choosing appropriate character sets and collations can improve database performance and reliability.
3. When modifying the character sets and collations of databases and tables, data migration and compatibility issues need to be carefully considered.
4. When creating databases and tables, character sets and collations can be specified at creation time to ensure data consistency and reliability.
5. When modifying character sets and collations, note the difference between session-level and global-level settings. \
The above is my systematic discussion of MySQL character sets and collations.

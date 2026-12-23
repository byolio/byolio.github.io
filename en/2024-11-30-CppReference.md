---
layout: post
title: Extensions of C++ References
subtitle: Differences Between C++ Lvalue and Rvalue References
date: 2024-11-30T00:00:00.000Z
author: Byolio
header-img: img/CppReference.jpg
catalog: true
tags:
  - c++
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2024/11/30/CppReference/
---

> 🌐 [中文](https://www.byolio.blog/2024/11/30/CppReference/) | [English](https://www.byolio.blog/en/2024/11/30/CppReference/)

> What are lvalues and rvalues? Referencing the differences between C++ lvalue and rvalue references

## Differences Between Lvalues and Rvalues
An lvalue is an expression that can appear on the left side of an assignment statement, while an rvalue is an expression that can only appear on the right side of an assignment statement.
```c++
a = 10; // 10是右值，a是左值
vector<int> v;
v = vector<int>(10, 0); // vector<int>(10, 0)是右值，v是左值
```
Simply put, an lvalue can be assigned to, while an rvalue cannot be assigned to (that is, the left side of = is an lvalue, and the right side of = is an rvalue).

## Differences Between Lvalue References and Rvalue References (Rvalue References Were Introduced in C++11)
Now that we understand the difference between lvalues and rvalues, we can look at the difference between lvalue references and rvalue references. As the name suggests, an lvalue reference is a reference bound to an lvalue, and an rvalue reference is a reference bound to an rvalue. \
The syntax for an lvalue reference is `类型&`, and the syntax for an rvalue reference is `类型&&`. Examples are as follows:
```c++
int a = 10;      // 赋值
int &b = a;      // 左值引用
int &&c = 10;    // 右值引用

vector<int> v = vector<int>(10, 0);    // 赋值
vector<int> &v1 = v;                   // 左值引用
vector<int> &&v2 = vector<int>(10, 0); // 右值引用
```

## Difference Between const Lvalue References and const Rvalue References
The difference between const lvalue references and const rvalue references is that a const lvalue reference can bind to an rvalue, while a const rvalue reference cannot bind to an lvalue.
```c++
int a = 10;
const int&& b = a;  // 错误
const int& c = a;   // 左值
const int& d = 10;  // 右值
```

## Summary
1. The difference between lvalue references and rvalue references is that an lvalue reference can bind to an lvalue, while an rvalue reference can bind to an rvalue.
2. The difference between const lvalue references and const rvalue references is that a const lvalue reference can bind to an rvalue, while a const rvalue reference cannot bind to an lvalue.

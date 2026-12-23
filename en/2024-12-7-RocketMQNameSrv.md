---
layout: post
title: Working Principles of RocketMQ's NameSrv
subtitle: Explanation of RocketMQ NameSrv Principles
date: 2024-12-7
author: Byolio
header-img: img/RocketMQNameSrv.jpg
catalog: true
tags:
  - RocketMQ
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2024/12/07/RocketMQNameSrv/
---

> 🌐 [中文](https://www.byolio.blog/2024/12/07/RocketMQNameSrv/) | [English](https://www.byolio.blog/en/2024/12/07/RocketMQNameSrv/)

> This article aims to introduce the working principles of RocketMQ's NameSrv.

## What is NameSrv
NameSrv is an important component of RocketMQ. Like a dashboard, it is responsible for managing and maintaining RocketMQ's metadata information, including Broker registration, routing information maintenance, and so on. NameSrv provides a centralized service for storing and managing RocketMQ's configuration information and metadata so that other components can retrieve this information through NameSrv. Therefore, it needs to be started before the Broker.

## NameSrv and Broker
When the Broker starts, it reports its own information to NameSrv every 30s. NameSrv scans the recorded broker information every 10s and removes brokers that have not reported for more than 120s. \
The reported information includes:
1. topicQueueTable
It describes the queueData information for each topic, including the Broker's name, the corresponding number of queues, and so on.
2. brokerAddrTable
It describes the information for each brokerName, including the Broker's name, the corresponding IP address, and so on.
3. clusterAddrTable
Brokers have the concept of clusters. This map records the association between clusters and the corresponding Brokers; through the cluster name, you can find all Brokers under that cluster.
4. brokerLiveTable
This map records the live status of each Broker. Through BrokerAddr, you can find the corresponding Broker's latest reported update time, version number, read/write channel, and so on.
5. filterServerTable
This map records the address of each Broker's filter service. Through BrokerAddr, you can find the address of the corresponding filter service.

## The Role of NameSrv for Producer and Consumer
The information that the Broker reports to NameSrv is intended for use by Producer and Consumer.\
The Producer retrieves routing information about a Topic from NameSrv every 30s, then establishes a persistent connection with the corresponding Broker and caches the routing information in memory (the cache is lost on restart); afterward, it directly sends messages to the corresponding Topic.\
When the Consumer starts, it needs to connect to NameSrv, establish a persistent connection with it, retrieve the mapping relationship between topics and brokers from it, establish persistent connections with the relevant Brokers, and then subscribe to the corresponding Topic. When messages are sent, they are pushed to the Consumer.

## How to Handle NameSrv Failures
To handle NameSrv failures, multiple NameSrv instances need to be deployed to form a NameSrv cluster. \
Because the NameSrv implemented by Rocket is very lightweight, NameSrv instances in the cluster do not exchange any information with each other. Therefore, the Broker needs to report routing information to every NameSrv in the cluster, so that each NameSrv stores complete routing information. \
For Producer and Consumer, because the data on multiple NameSrv instances is the same, they only need to randomly select one NameSrv in the cluster for a persistent connection to obtain the full set of routing information.

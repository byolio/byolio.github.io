---
layout: post
title: Deployment and Usage of OpenManus
subtitle: Let's deploy and use OpenManus
date: 2025-3-9
author: Byolio
header-img: img/deployOpenManus.jpg
catalog: true
tags:
  - AI
  - OpenManus
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/03/09/deployOpenManus/
---

> 🌐 [中文](https://www.byolio.blog/2025/03/09/deployOpenManus/) | [English](https://www.byolio.blog/en/2025/03/09/deployOpenManus/)

> This chapter mainly introduces the deployment and usage of OpenManus. (Please deploy and use OpenManus on an external network; otherwise, there will be issues with installing dependencies and using Google search.)
> OpenManus GitHub address: [https://github.com/mannaandpoem/OpenManus](https://github.com/mannaandpoem/OpenManus)

## Introduction
With the global first general-purpose agent AI [Manus](https://manus.im/) going viral last week, its invite codes became extremely hard to get. Therefore, five experts spent 3 hours replicating an open-source general-purpose agent AI and named it OpenManus, hoping to help more people use general-purpose agents. So in this chapter, I will introduce the deployment and usage of OpenManus.

## Deploying OpenManus
### Install conda dependencies
Using OpenManus requires installing conda dependencies, so we need to install the conda environment first. I mentioned this in a previous [article](https://byolio.top/2024/10/03/conda/), so I will not repeat it here.
### Install OpenManus and its dependencies
Open a terminal and enter the following commands:
```cmd
conda create -n open_manus python=3.12
conda activate open_manus
```
After the environment configuration is complete, enter the following command to download OpenManus:
```cmd
git clone https://github.com/mannaandpoem/OpenManus.git
```
After the download is complete, enter the following commands to install OpenManus's conda dependencies:
```cmd
cd OpenManus
pip install -r requirements.txt
```
### Install the Playwright browser
Using OpenManus requires installing the Playwright browser, so we need to install the Playwright browser first. Enter the following command:
```cmd
playwright install
```
Wait for the download to complete, then proceed to the next step.

### Configure OpenManus
Open the `config` folder in the downloaded project folder `OpenManus`, copy the `config.example.toml` file and rename it to config.toml, then open config.toml and modify its contents to the following according to the project requirements:
![configOpenManus](https://cdn.jsdelivr.net/gh/byolio/tc3@main/img/configOpenManus.png)
Note: model, base_url, and api_key need to be configured according to actual conditions.

### Start OpenManus
In the terminal opened earlier, enter the following command:
```cmd
python main.py
```
If the following information appears, OpenManus has started successfully.
```cmd
INFO     [browser_use] BrowserUse logging setup complete with level info
INFO     [root] Anonymized telemetry enabled. See https://docs.browser-use.com/development/telemetry for more information.
Enter your prompt (or 'exit' to quit):
```
Enter the question you want to ask below and press Enter to get OpenManus's answer.

Note: During use, OpenManus may invoke a browser and pop up web pages. This is normal behavior as the agent AI is searching for information. Please do not close the web pages; otherwise, OpenManus will skip the information it is looking for.

### Summary
This chapter mainly introduces the deployment and usage of OpenManus, and I hope it helps you start using OpenManus.

---
layout: post
title: How to Deploy IndexTTS
subtitle: Let's deploy the IndexTTS voice generation model
date: 2025-4-20
author: Byolio
header-img: img/IndexTTSModel.png
catalog: true
tags:
  - AI
  - IndexTTS
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2025/04/20/deployIndexTTS/
---

> 🌐 [中文](https://www.byolio.blog/2025/04/20/deployIndexTTS/) | [English](https://www.byolio.blog/en/2025/04/20/deployIndexTTS/)

> This article introduces how to deploy the IndexTTS model on the Windows platform.

## What Is IndexTTS
IndexTTS is Alibaba's latest open-source voice generation model, which can synthesize different voices by inputting different voice libraries and text.

## Deploying IndexTTS
Open a terminal and clone the repository:
```bash
git clone https://github.com/index-tts/index-tts.git
```
Enter the IndexTTS project repository, open a terminal, and run the following commands:
```bash
conda create -n index-tts python=3.10
conda activate index-tts
pip install -r requirements.txt
```
Because deploying on the Windows platform with `pip install -r requirements.txt` will cause the following problem:
```bash
Successfully built jieba encodec antlr4-python3-runtime distance
Failed to build pynini
ERROR: Failed to build installable wheels for some pyproject.toml based projects (pynini)
```
The solution is (note that you need to run `pip install -r requirements.txt` first to install other dependencies):
```bash
conda install -c conda-forge pynini==2.1.5
pip install WeTextProcessing==1.0.3
pip install -e ".[webui]"
```
Download the model (you need a VPN/proxy for internet access, and you need to open a terminal in the root directory of the project repository and run the following commands):
```bash
wget https://huggingface.co/IndexTeam/Index-TTS/resolve/main/bigvgan_discriminator.pth -P checkpoints
wget https://huggingface.co/IndexTeam/Index-TTS/resolve/main/bigvgan_generator.pth -P checkpoints
wget https://huggingface.co/IndexTeam/Index-TTS/resolve/main/bpe.model -P checkpoints
wget https://huggingface.co/IndexTeam/Index-TTS/resolve/main/dvae.pth -P checkpoints
wget https://huggingface.co/IndexTeam/Index-TTS/resolve/main/gpt.pth -P checkpoints
wget https://huggingface.co/IndexTeam/Index-TTS/resolve/main/unigram_12000.vocab -P checkpoints
```

## Using IndexTTS
Open a terminal in the root directory of the project repository and run the following command:
```bash
python webui.py
```
By default, it returns a link when running, as shown below:
```bash
>> TextNormalizer loaded
* Running on local URL:  http://127.0.0.1:7860
```
Copy and paste `http://127.0.0.1:7860` into your browser to access the IndexTTS WebUI.
Then enter text, select a voice library, and click Generate to generate the corresponding voice.

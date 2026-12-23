---
layout: post
title: Accelerate PyTorch Model Training with GPU
subtitle: Accelerate PyTorch deep learning model training with CUDA
date: 2024-12-15T00:00:00.000Z
author: Byolio
header-img: img/post-cudaPyTorch.jpg
catalog: true
tags:
  - python
  - PyTorch
  - cuda
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2024/12/15/cudaPyTorch/
---

> 🌐 [中文](https://www.byolio.blog/2024/12/15/cudaPyTorch/) | [English](https://www.byolio.blog/en/2024/12/15/cudaPyTorch/)

> This article introduces how to accelerate PyTorch deep learning model training with CUDA (this article requires an NVIDIA GPU with CUDA, and the CUDA driver version must be compatible with the PyTorch version)

## What is CUDA?
CUDA (Compute Unified Device Architecture) is a parallel computing platform and programming model developed by NVIDIA, allowing developers to use the powerful computing capabilities of NVIDIA GPUs to accelerate various high-performance computing tasks. Its core idea is to distribute compute-intensive tasks across multiple GPU cores for parallel processing, thereby significantly improving computational efficiency. Key features of CUDA include:
1. High parallelism: GPUs have thousands of computing cores and can process large amounts of data simultaneously, while traditional CPUs have fewer cores.
2. Flexible programming: CUDA provides a programming interface similar to C/C++, allowing developers to directly control GPU parallel computing.
3. Broad support: CUDA supports deep learning frameworks (such as PyTorch and TensorFlow), scientific computing libraries (such as cuBLAS and cuFFT), and image processing libraries (such as OpenCV).

Therefore, by using CUDA, developers can leverage the parallel computing capabilities of GPU TensorCores to accelerate the training and inference processes of deep learning models, thereby improving computational efficiency and model training speed.

## Configure the required environment
I have previously written a corresponding [article](https://byolio.top/2024/11/30/torch/), so I will not elaborate too much here.

## Libraries required for CUDA acceleration
When using CUDA to accelerate PyTorch model training, the following libraries are required:
1. torch: the core library of PyTorch, used to build and train deep learning models.
```python
import torch
```
2. torch.cuda: provides CUDA-related functions and operations.
```python
import torch.cuda
```
## CUDA-related information and detection functions (only commonly used functions are listed)
These functions are mainly in torch.cuda and can be called as follows:
1. Check whether CUDA is available:
```python
print(torch.cuda.is_available())
```
2. Get the number of currently available GPUs:
```python
print(torch.cuda.device_count())
```
3. Get the device number of the current default GPU:
```python
print(torch.cuda.current_device())
```
4. Get the name of the corresponding GPU device number:
```python
print(torch.cuda.get_device_name(0))  # 0为GPU设备编号
```
5. Check device memory allocation (accurate only when tensors have been allocated to the GPU):
```python
print(torch.cuda.memory_allocated(0))  # 0号设备已分配的显存 (bytes)
print(torch.cuda.memory_reserved(0))   # 0号设备保留的显存 (bytes)
```
6. Check the maximum device memory:
```python
print(torch.cuda.max_memory_allocated(0))  # 0号设备已分配的最大显存 (bytes)
print(torch.cuda.max_memory_reserved(0))   # 0号设备保留的最大显存 (bytes)
```
7. Manage devices:
```python
torch.cuda.set_device(0)                  # 设置默认设备为0号设备
torch.cuda.empty_cache()                  # 清空未使用的缓存
torch.cuda.reset_max_memory_allocated(0)  # 重置0号设备最大分配内存统计
torch.cuda.reset_max_memory_reserved(0)   # 重置0号设备最大保留内存统计
```

## Methods and approaches for CUDA-accelerated model training
Before acceleration, you need to ensure that you have already built the corresponding model. For details, refer to the previous [article](https://byolio.top/2024/12/14/PyTorchModel/), which I will not elaborate on too much here. \
In PyTorch, using CUDA to accelerate model training mainly involves moving the following to the GPU:
1. Model
2. Data and labels
3. Loss function

The specific usage is as follows (the to() function method is used here, which is more flexible):
```python
# 定义模型
model = ByolioModel()
# 将模型移动到GPU上
model = model.to('cuda')
# 定义损失函数
loss_fn = nn.CrossEntropyLoss()
# 将损失函数移动到GPU上
loss_fn = loss_fn.to('cuda')
# 将数据和标签移动到GPU上(使用Dataloader进行加载data后)
imgs, targets = imgs.to('cuda'), targets.to('cuda')
```
## Advanced CUDA usage
1. Automatically select the device (enhances code portability and flexibility):
```python
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = model.to(device)
```
2. Call pin_memory=True in PyTorch's DataLoader to load data into pinned memory:
Pinned/Locked Memory: a special type of memory that is locked in physical memory; the operating system does not swap it to disk, thus allowing faster data transfer to the GPU (direct transfer through DMA channels).
3. Use Automatic Mixed Precision (AMP) training in PyTorch, perform gradient scaling, update optimizer parameters, and update the scaling factor
4. GPU memory can be appropriately warmed up

## How to perform multi-GPU training
There are two methods:
1. DataParallel (DP)
```python
import torch.nn as nn
model = nn.DataParallel(model).cuda()   # 自动分发到多个 GPU
```
This method is relatively simple and suitable for quick validation and small tasks, but it may encounter out-of-memory issues in large tasks.
2. DistributedDataParallel (DDP)
This method requires multiprocessing for training and is more complex. Because there is no main GPU load bottleneck, its performance is better, so it is often used in large tasks. \
Because it involves operations such as initializing the process group, configuring GPUs, and cleaning up the distributed environment, I will not discuss it here.

## Summary
The above are the methods for using CUDA to accelerate PyTorch model training. I hope this article is helpful to you.

---
layout: post
title: What Modules Are Needed to Build an AI Model with PyTorch
subtitle: >-
  Let's quickly understand what modules are needed to build an AI model with
  PyTorch
date: 2024-12-14T00:00:00.000Z
author: Byolio
header-img: img/Post-PyTorchModel.jpg
catalog: true
tags:
  - AI
  - PyTorch
lang: en
hide-in-nav: true
sitemap: false
permalink: /en/2024/12/14/PyTorchModel/
---

> 🌐 [中文](https://www.byolio.blog/2024/12/14/PyTorchModel/) | [English](https://www.byolio.blog/en/2024/12/14/PyTorchModel/)

> This article aims to introduce the modules needed to efficiently build an AI model with PyTorch. It does not cover data preprocessing, model training, etc., and only involves model construction, serving as a quick introduction to the modules required to build an AI model with PyTorch.

## Environment needed to build an AI model with PyTorch
You can check the [article](https://byolio.top/2024/11/30/torch/) I wrote earlier; I won't spend time repeating it here.

## Libraries needed to build an AI model with PyTorch (only some commonly used libraries are introduced)
### 1. torch
torch is the core library of PyTorch, providing various functions for building and training neural networks. The torch library contains many classes and functions for building neural networks, including tensors, automatic differentiation, neural network modules, optimizers, etc.
```python
import torch
```
### 2. torch.nn
torch.nn is the model skeleton in PyTorch used for building neural networks. It provides many classes and functions for building neural networks, including linear layers, convolutional layers, activation functions, loss functions, etc.
```python
import torch.nn as nn
```
### 3. torch.optim
torch.optim is the optimizer module in PyTorch for neural networks. It provides many classes and functions for optimizing neural networks for backpropagation, including the Adam optimizer, SGD optimizer, etc.
```python
import torch.optim as optim
```

## Modules needed to build an AI model with PyTorch (only some commonly used modules and their corresponding parameters are introduced)
After understanding these basic libraries, we can start learning about the modules needed to build a simple model.
### nn.Module
First is our most important model skeleton: nn.Module. \
nn.Module is the base class and skeleton in PyTorch used for building neural networks. It is used to define the structure and parameters of neural networks. In a subclass of nn.Module, we can define the layers, parameters, and forward propagation process of the neural network.
```python
import torch.nn as nn
class ByolioModel(nn.Module):
    def __init__(self):
        super(MyModel, self).__init__()
        # 定义模型的层, 在下面的例子中, 定义了一个线性层
        self.fc = nn.Linear(10, 1)
    def forward(self, x):
        # 定义前向传播的过程
        x = self.fc(x)
        return x
```
How to call it:
```python
model = ByolioModel()
outputs = model(inputs)         # 通过__call__方法调用模型
```
### Convolutional Layer:
#### nn.Conv2d
nn.Conv2d is the class in PyTorch used to define a two-dimensional convolutional layer. It accepts parameters such as the number of input channels, number of output channels, kernel size, stride, and padding, and internally creates a convolution kernel and a bias vector. During forward propagation, it performs a convolution operation between the input and the kernel, adds the bias vector, and then applies a nonlinear transformation through an activation function.
```python
conv2d = nn.Conv2d(in_channels, out_channels, kernel_size, stride=1, padding=0, dilation=1, groups=1, bias=True)
```
Parameters:
* in_channels: number of input channels
* out_channels: number of output channels
* kernel_size: size of the convolution kernel
* stride: stride of the convolution
* padding: size of the padding
* dilation: dilation rate of the convolution kernel
* groups: number of groups for grouped convolution
* bias: whether to use a bias vector (defaults to True)
### Fully Connected Layer:
#### nn.Linear
nn.Linear is the class in PyTorch used to define a fully connected layer. It accepts the input and output dimensions as parameters, and internally creates a weight matrix and a bias vector. During forward propagation, it multiplies the input by the weight matrix, adds the bias vector, and then applies a nonlinear transformation through an activation function.
```python
linear = nn.Linear(in_features, out_features, bias=True)
```
Parameters:
* in_features: dimension of the input features
* out_features: dimension of the output features
* bias: whether to use a bias vector (defaults to True)
### Activation Layer:
#### nn.ReLU
nn.ReLU is the class in PyTorch used to define the ReLU activation function. It accepts the input as a parameter and internally computes the value of the ReLU function. During forward propagation, it applies the ReLU function to the input, and then applies a nonlinear transformation through an activation function.
```python
relu = nn.ReLU(inplace=False)
```
Parameters:
* inplace: directly replace the value of the input tensor (defaults to False)
#### nn.Softmax
nn.Softmax is the class in PyTorch used to define the Softmax activation function. It accepts the input as a parameter and internally computes the value of the Softmax function. During forward propagation, it applies the Softmax function to the input, and then applies a nonlinear transformation through an activation function.
```python
softmax = nn.Softmax(dim=None)
```
Parameters:
* dim: dimension along which Softmax is computed (defaults to None)
#### nn.Sigmoid
nn.Sigmoid is the class in PyTorch used to define the Sigmoid activation function. It accepts the input as a parameter and internally computes the value of the Sigmoid function. During forward propagation, it applies the Sigmoid function to the input, and then applies a nonlinear transformation through an activation function.
```python
sigmoid = nn.Sigmoid()
```
### Pooling Layer:
#### nn.MaxPool2d
nn.MaxPool2d is the class in PyTorch used to define a max pooling layer. It accepts parameters such as the pooling window size, stride, and padding, and internally computes the max pooling operation. During forward propagation, it applies the pooling window to the input, and then performs downsampling through the pooling operation.
```python
maxpool2d = nn.MaxPool2d(kernel_size, stride=None, padding=0, dilation=1, return_indices=False, ceil_mode=False)
```
Parameters:
* kernel_size: size of the pooling window
* stride: stride of the pooling operation (defaults to kernel_size)
* padding: size of the padding
* dilation: dilation rate of the pooling operation
* return_indices: whether to return the indices of the pooling operation (defaults to False)
* ceil_mode: whether to use ceiling mode for the pooling operation (defaults to False)
### Batch Normalization Layer:
#### nn.BatchNorm2d (set the model to training mode during training, and set the model to evaluation mode during testing)
nn.BatchNorm2d is the class in PyTorch used to define a batch normalization layer. It accepts the number of input channels as a parameter and internally computes the batch normalization operation. During forward propagation, it applies the batch normalization operation to the input, and then performs normalization through the batch normalization operation.
```python
batchnorm2d = nn.BatchNorm2d(num_features, eps=1e-05, momentum=0.1, affine=True, track_running_stats=True)
```
Parameters:
* num_features: number of input channels
* eps: a small value used for numerical stability
* momentum: momentum used to compute the running mean and variance
* affine: whether to use a learnable affine transformation (defaults to True)
* track_running_stats: whether to track the running mean and variance (defaults to True)
### Flatten Layer:
#### nn.Flatten
nn.Flatten is the class in PyTorch used to define a flatten layer. It accepts the input dimensions as parameters and internally flattens the input into a one-dimensional vector. During forward propagation, it flattens the input into a one-dimensional vector, and then performs downsampling through the flatten operation.
```python
flatten = nn.Flatten(start_dim=1, end_dim=-1)
```
Parameters:
* start_dim: starting dimension of flattening
* end_dim: ending dimension of flattening (defaults to -1), flattened up to the last dimension
### Loss Function:
#### nn.CrossEntropyLoss
nn.CrossEntropyLoss is the class in PyTorch used to define the cross-entropy loss function. It accepts the input and target labels as parameters and internally computes the cross-entropy loss. During forward propagation, it applies the target labels to the input, and then computes the loss through the loss function.
```python
crossentropyloss = nn.CrossEntropyLoss(weight=None, size_average=None, ignore_index=-100, reduce=None, reduction='mean')
```
Parameters:
* weight: weight for each class (defaults to None)
* size_average: whether to compute the average loss (defaults to None)
* ignore_index: target label index to ignore (defaults to -100)
* reduce: whether to reduce the dimension of the loss (defaults to None)
* reduction: reduction method for the loss (defaults to 'mean')
#### nn.MSELoss
nn.MSELoss is the class in PyTorch used to define the mean squared error loss function. It accepts the input and target labels as parameters and internally computes the mean squared error loss. During forward propagation, it applies the target labels to the input, and then computes the loss through the loss function.
```python
mse = nn.MSELoss(size_average=None, reduce=None, reduction='mean')
```
Parameters:
* size_average: whether to compute the average loss (defaults to None)
* reduce: whether to reduce the dimension of the loss (defaults to None)
* reduction: reduction method for the loss (defaults to 'mean')
### Optimizer:
#### torch.optim.SGD
torch.optim.SGD is the class in PyTorch used to define the stochastic gradient descent optimizer. It accepts hyperparameters such as the model parameters and learning rate, and updates the model parameters according to the rules of stochastic gradient descent. After backpropagation, the optimizer uses the gradient information of the model parameters to perform parameter updates, thereby minimizing the loss function.
```python
optimizer = torch.optim.SGD(model.parameters(), lr=0.01, momentum=0.9)
```
Parameters:
* model.parameters(): parameters of the model
* lr: learning rate
* momentum: momentum (defaults to 0)

## How to use these modules (does not include data preprocessing, model training, etc., and only involves model construction)
1. Parts defined in a subclass of nn.Module and their order:
    1. Repeating part (layers that are not needed can be removed; remember to adjust the parameters): \
        Convolutional layer + Activation layer + Pooling layer + Batch normalization layer
    2. Non-repeating part:
        Fully connected layer + Activation layer
2. Parts not defined in a subclass of nn.Module: \
    Loss function + Optimizer \
    The steps for using them are as follows (they can be optimized; the version below is the unoptimized one):
    1. Define:
    ```python
    # 损失函数(以交叉熵为例)
    loss_fn = nn.CrossEntropyLoss()
    # 优化器(以SGD为例)
    optimizer = torch.optim.SGD(model.parameters(), lr=0.01, momentum=0.9)
    ```
    2. Use (after calling the forward propagation function):
    ```python
    # 损失函数
    loss = loss_fn(outputs, labels)
    # 优化器
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
    ```
## Example (this example is used to indicate the order of model construction; the modules will differ when training different models):

```python

class ByolioModel(nn.Module):
    def __init__(self):
        super(MyModel, self).__init__()
        # 使用序列化模型定义
        self.model = nn.Sequential(
        nn.Conv2d(1, 10, kernel_size=3, stride=1, padding=1),
        nn.MaxPool2d(2),
        nn.BatchNorm2d(10),
        nn.Flatten(),
        nn.Linear(10, 10),
        nn.Linear(10, 1),
        nn.Sigmoid()
        )
    def forward(self, x):
        # 定义前向传播的过程
        x = self.model(x)
        return x

if __name__ == '__main__':  
    # 定义模型
    model = ByolioModel()
    loss_fn = nn.CrossEntropyLoss()
    optimizer = torch.optim.SGD(model.parameters(), lr=0.01, momentum=0.9)

```

## Summary
The above are the modules needed to build an AI model with PyTorch. I hope this article can help you.

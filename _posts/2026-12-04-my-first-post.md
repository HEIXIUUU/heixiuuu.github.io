---
layout: post
title: "Agent开发"
date: 2026-12-04
categories: 随笔
---


## 神经网络结构&基本原理

训练模型的难点，就是如何去找出正确的权重参数。
->反向传播

反向传播的基本流程：
· 前向传播
· 计算误差
· 反问追责
· 调整权重

## 大语言模型原理
词向量Word Embedding
token
向量坐标
目标：使词向量在多维空间中的不同方向表达不同的语义
### Transformer
自注意力机制self-attention
word embedding -- Attention -- MLP多层感知机 -- Attention -- MLP -- ... -- softmax
softmax概率分布，temperature参数对于模型推理的影响

模型参数规模大
训练数据量大

temperature

## 大模型应用（Hybrid AI）
大模型应用是基于大模型的推理、分析、生成能力，结合传统编程精确计算控制能力，开发出的各种应用。
- 传统程序：确定性逻辑处理；精确控制和高可靠性
  - 数学计算；
  - 订单支付；
- AI大模型：模糊问题处理；复杂模式识别
  - 帮我写一首关于秋天的诗；
  - 判断一张图片是“猫”还是“狗”；
 
### 大模型应用结构
  大模型应用通常是由传统web应用作为入口，再由传统应用调用大模型服务提供的基于HTTP协议的API接口，实现用户与大模型的交互
  
## 大模型服务
### 大模型云服务
常见的获取大模型服务的方式：云平台提供的大模型的API开放服务
### 私有部署
定制化部署
ollama工具平台（https://ollama.com）--本地部署，提供可访问的接口（类似docker）
发起Http请求就能调用API

可以发送请求的平台：HOPPSCOTCH、Apifox、postman


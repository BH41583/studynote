---
title: "Attention(Q,K,V)"
summary: ''
pinned: false
created: 2026-12-18 01:37
updated: 2026-12-18 01:37
---

## 注意力机制的起点：

> I sat on the bank of the river

在理解 **bank** 这个单词的时候，参考了句子中其他单词提供的信息，而且不同单词对你的帮助程度似乎并不相同。

- 帮助程度 -> **Attention Weight 注意力权重**
- 如何利用注意力权重？ -> **Weight Sum 加权求和**

一个单词包含很多丰富的信息 -> **vector 向量**

> The output is computed as a weighted sum of the values.

输出是通过对各个值进行加权求和计算得到的。

value -> **V**

## 余弦相似度 Cosine Similarity

\[
\cos\theta=\frac{A\cdot B}{\|A\|\|B\|}
\]

比较两个向量方向的相似程度，同时避免点积模长的影响

## 缩放 scalling

除以 \(\sqrt{d_k}\) -> 标准差

其中 \(d_k\) 代表 K 的维度

假设 Q 和 K 的均值为 0，方差为 1，可得点积的方差为 $d_k$, 缩放后的点击方差为 1

- 维度越高，点积的波动通常越大。
- 分数差距过大，容易导致 Softmax 饱和。
- 除以 \(\sqrt{d_k}\)，可以减轻这种现象。

**梯度消失** Vanishing Gradient

**饱和** Saturation

## softmax

把数值限制在 0-1 之间，并且加和为 1

\[
\operatorname{Softmax}(x_i)=\frac{e^{x_i}}{\sum_{j=1}^{n}e^{x_j}}
\]

**指数的作用**：消除负数的影响 -> 信息分配比例不能解释负数，同时避免分母为 0

- 消除了负数。
- 保留了原本的大小顺序。
- 让高分项能够获得明显更大的相对权重。

## 回顾：

\[
{\operatorname{Attention}(Q,K,V)=
\operatorname{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V}
\]

相信这一块已经明白了，那么这个公式已经基本 OK 了

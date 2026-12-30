# 第一博雷尔–康泰利引理

First Borel–Cantelli lemma，BC1，第一 B-C 引理

**要解决的困难**　如何用坏集的体积估计排除反复命中，证明几乎每个点只落入有限多个坏集？

**适用条件**　在同一测度空间中，$E_n$ 可测且 $\sum_{n=1}^\infty \mu(E_n)<\infty$。无需独立性。

**结论与用法**　对每个 $N$，无穷多次命中的点都属于从第 $N$ 项开始的尾并集。因此

$$
\mu\left(\limsup_{n\to\infty} E_n\right)
\leq \mu\left(\bigcup_{n\geq N} E_n\right)
\leq \sum_{n\geq N}\mu(E_n)\longrightarrow 0.
$$

**小例子**　若 $\mu(E_n)\leq n^{-2}$，则几乎每个点只落入有限多个坏集。最后一次命中的时间可以随点变化。

**容易误用的情形**　把 $[0,1)$ 依次等分成 $2,4,8,\ldots$ 个左闭右开区间，逐层列出全部区间。区间长度趋零，但每个点每层恰好命中一次。

**参考**　Rick Durrett，*Probability: Theory and Examples*，Borel–Cantelli 引理的概率空间版本。这里用尾和估计直接给出一般测度空间版本。

[返回目录](../README.md)

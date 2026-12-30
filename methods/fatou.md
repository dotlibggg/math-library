# 法图引理

Fatou’s lemma，Fatou，法图下极限不等式

**要解决的困难**　只有逐点收敛和积分上界，找不到可积的控制函数，怎样把上界传给极限？

**适用条件**　同一测度空间上的函数 $f_n$ 均可测且非负。若有共同的可积下界 $h$，可先对 $f_n-h$ 使用本引理。

**结论与用法**　对非负函数列有

$$
\int \liminf_{n\to\infty} f_n\,d\mu\leq\liminf_{n\to\infty}\int f_n\,d\mu.
$$

若 $f_n$ 几乎处处收敛到 $f$，左端就是 $\int f\,d\mu$。

**小例子**　若 $f_n\to f$ 几乎处处且 $\int |f_n|^2\,d\mu\leq 4$，对 $|f_n|^2$ 使用引理即可得到 $\|f\|_2\leq 2$。

**容易误用的情形**　在 $(0,1)$ 上取 $f_n=n\mathbf{1}_{(0,1/n)}$。每项积分都是 1，逐点极限的积分却为 0。

**参考**　Gerald B. Folland，*Real Analysis: Modern Techniques and Their Applications*，第 2 章，Fatou 引理。

[返回目录](../README.md)

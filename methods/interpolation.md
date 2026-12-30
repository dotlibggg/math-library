# 勒贝格空间范数插值

Lᵖ interpolation，Lᵖ 插值，范数对数凸性

**要解决的困难**　已知同一函数的两个端点范数，怎样估计中间指数的范数？

**适用条件**　在同一测度空间上，$f\in L^p\cap L^r$，$1\leq p<q<r\leq\infty$。取 $0<\theta<1$ 满足 $1/q=\theta/p+(1-\theta)/r$，约定 $1/\infty=0$。

**结论与用法**　由 Hölder 不等式（右端点为无穷时用本质上确界）得到

$$
\|f\|_q\leq \|f\|_p^\theta\,\|f\|_r^{1-\theta}.
$$

若某一端点范数趋零且另一端点范数有界，则每个固定的中间范数也趋零。

**小例子**　取 $p=1,q=2,r=\infty$，有 $\theta=1/2$。若 $\|f\|_1\leq 1/9$ 且 $\|f\|_\infty\leq 4$，则 $\|f\|_2\leq 2/3$。

**容易误用的情形**　中间指数的结论不能直接推到另一端点。取 $f_n=\mathbf{1}_{(0,1/n)}$，每个有限指数的范数都趋零，但 $\|f_n\|_\infty=1$。

**参考**　Gerald B. Folland，*Real Analysis: Modern Techniques and Their Applications*，第 6 章，Hölder 不等式。上述插值估计是它的推论。

[返回目录](../README.md)

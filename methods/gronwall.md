# 格朗沃尔不等式

Grönwall’s inequality，Gronwall，格氏不等式

**要解决的困难**　误差估计右端又出现误差的时间积分，怎样控制增长或证明解的唯一性？

**适用条件**　设 $u,b$ 在 $[0,T]$ 上连续非负，$A\geq 0$ 为常数，且对所有 $t\in[0,T]$ 有

$$
u(t)\leq A+\int_0^t b(s)u(s)\,ds.
$$

**结论与用法**　把右端记作 $v(t)$。由 $v'(t)=b(t)u(t)\leq b(t)v(t)$，乘以积分因子可得 $u(t)\leq A\exp(\int_0^t b(s)\,ds)$。若 $A=0$，则 $u$ 恒为零。

**小例子**　若 $u(t)\leq \varepsilon+2\int_0^t u(s)\,ds$，则 $\sup_{0\leq t\leq T}u(t)\leq \varepsilon e^{2T}$。在固定时间区间上，初始误差趋零即可推出一致收敛。

**容易误用的情形**　若首项是递减的 $A(t)$，不能直接得到 $u(t)\leq A(t)e^t$。例如 $u(t)=1$ 在 $[0,1]$ 上满足 $u(t)=1-t+\int_0^t u(s)\,ds$，但 $t=1$ 时猜测的上界为零。

**参考**　Lawrence C. Evans，*Partial Differential Equations*，附录 B，Grönwall 不等式。这里给出可变系数情形的积分因子推导。

[返回目录](../README.md)

# 余面积公式

Coarea formula，Coarea，余面积分公式

**要解决的困难**　怎样把区域上的体积分拆成沿等值面的面积分，再对高度积分？

**适用条件**　在 $\mathbb{R}^d$ 上，$u$ 是实值 Lipschitz 函数，$g$ 是非负 Borel 函数。

**结论与用法**　下式把空间积分写成对高度 $t$ 的积分，内层按 $(d-1)$ 维 Hausdorff 测度计算。

$$
\int_{\mathbb{R}^d}g(x)|\nabla u(x)|\,dx
=\int_{\mathbb{R}}\left(\int_{\{u=t\}}g\,d\mathcal H^{d-1}\right)dt.
$$

取 $g=\mathbf{1}_{\{a<u<b\}}$ 且 $a<b$。若左侧有限，则存在 $t\in(a,b)$ 使等值面测度不超过左侧除以 $b-a$。

**小例子**　在平面取 $u(x)=|x|$，$g$ 为半径 $R$ 的开圆盘的示性函数。梯度模几乎处处为 1，因此圆盘面积等于 $\int_0^R 2\pi t\,dt=\pi R^2$。

**容易误用的情形**　想消去梯度权重时，须单独处理 $\nabla u=0$ 的区域。若 $u$ 在某个球上为常数，该球对加权积分贡献为零，但体积为正。

**参考**　Lawrence C. Evans 与 Ronald F. Gariepy，*Measure Theory and Fine Properties of Functions*，第 3 章，余面积公式。

[返回目录](../README.md)

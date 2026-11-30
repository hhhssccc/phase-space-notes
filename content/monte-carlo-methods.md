---
title: MC
description: 从在正方形内均匀投点估计圆周率出发，讨论怎样选择采样分布，以及怎样用 Metropolis 的接受概率构造满足细致平衡的马尔可夫链。
date: 2026-11-30
type: note
category: 统计物理
tags:
  - 蒙特卡洛方法
  - 重要性采样
  - 马尔可夫链
  - Metropolis 算法
featured: false
homeLeadEligible: false
draft: false
related: []
backlinks: []
mathDisplay: auto
sidenotes: []
---

<img src="../../figures/monte-carlo-methods/mc_261130_quarter_disk.svg" width="208" height="184" alt="四分之一圆落在外接正方形内。" loading="lazy" decoding="async" />

在图中的正方形内独立、均匀地投 $b$ 个点，其中 $a$ 个落在四分之一圆内。用圆内点数占总投点数的比例估计面积比：

$$
\frac{a}{b}\approx\frac{\pi}{4}.
$$

$\sum$、$\int$　hard to compute　→　期望。

> [!question]
> 如何选有代表性样本？

随机采样、重要性采样、拒绝采样。反演法。MCMC。取样 → 估计期望。

**insight**　用随机性解决确定性问题。

**tradeoff**　慢收敛 ↔ 高维不必遍历。优势在高维空间。

对 $N$ 个独立同分布的样本取平均，若单次采样值的标准差为 $\sigma$，则

$$
\operatorname{SE}(\hat I_N)=\frac{\sigma}{\sqrt N}.
$$

考虑自相关修正：对平稳马尔可夫链，记 $\rho_A(t)$ 为观测量 $A$ 相隔 $t$ 步的归一化自相关函数。若自相关可求和，取积分自相关时间 $\tau_{\mathrm{int}}=\tfrac12+\sum_{t=1}^{\infty}\rho_A(t)$。当采样序列足够长时，样本均值 $\bar A$ 的标准误差近似为

$$
\sigma_{\bar A}\simeq\sigma_A\sqrt{\frac{2\tau_{\mathrm{int}}}{N}}.
$$


## 重要性采样

<img src="../../figures/monte-carlo-methods/mc_261130_sampling.svg" width="516" height="183" alt="good 的采样位置集中在峰附近，bad 的采样位置落在两侧。" loading="lazy" decoding="async" />

$$
\begin{aligned}
I
&=\int_\Omega f(x)\,\mathrm dx\\
&=\int_\Omega \frac{f(x)}{p(x)}\,p(x)\,\mathrm dx\\
&=\mathbb E_p\!\left[\frac{f(x)}{p(x)}\right].
\end{aligned}
$$

$p(x)$ 集中在“大贡献”处。$p(x)$ → decide 计算资源的分配 → 按 $p(x)$ 采样。

用抽到的 $N$ 个样本 $x_1,\ldots,x_N$ 估计积分 $I$：

$$
\hat I_N=\frac{1}{N}\sum_{i=1}^N\frac{f(x_i)}{p(x_i)}.
$$

$$
\begin{aligned}
\operatorname{Var}_p\!\left(\frac f p\right)
&=\left\langle\left(\frac f p\right)^2\right\rangle_p
 -\left\langle\frac f p\right\rangle_p^2\\
&=\int\frac{f^2}{p}\,\mathrm dx-I^2.
\end{aligned}
$$

若 $f(x)\geq 0$ 且 $0<I<\infty$，可取 $p(x)=f(x)/I$ 作为采样密度。这样每次抽到的点都给出相同的值：

$$
\frac{f(x_i)}{p(x_i)}=I
\quad\Longrightarrow\quad
\operatorname{Var}_p\!\left(\frac{f}{p}\right)=0.
$$

## $p(x)$ → 取样

> [!question]
> 怎么构造这样的随机变量？

→ 构造随机过程 $X_t$，使 $X_t$ 的分布在 $t\to\infty$ 时趋于目标分布 $p$。达到平衡后，单条轨迹仍会在状态之间跳转。

中间过程：热化，需舍弃。演化产生统计结构。

### Markov chain

无记忆性：

$$
P(x_{t+1}\mid x_t,\ldots,x_0)=P(x_{t+1}\mid x_t).
$$

$$
T=
\begin{pmatrix}
p(a\to a) & \cdots & \cdots\\
p(a\to b) & \cdots & \cdots\\
p(a\to c) & \cdots & \cdots
\end{pmatrix}
$$

列相加 $=1$。

$$
P_{t+1}=T P_t,\qquad P_t=T^t P_0.
$$

$$
T P_*=P_*,\qquad \lambda=1.
$$

Stationary Distribution。非平稳本征模式指数衰减。

- $T$ → irreducibility：态之间相互连通。
- $T$ → aperiodicity：无周期循环。

Markov chain Monte Carlo（MCMC）。

### Metropolis

全局上难计算的分布，用局部相对概率关系来采样。

**detailed balance**

<img src="../../figures/monte-carlo-methods/mc_261130_detailed_balance.svg" width="250" height="166" alt="状态 a、b、c 两两之间各有一对反向箭头。" loading="lazy" decoding="async" />

$$
p(s)\,T(s\to s')=p(s')\,T(s'\to s).
$$

对玻尔兹曼分布 $p(s)=e^{-\beta E_s}/Z$，取比值时配分函数 $Z$ 消去：

$$
\frac{p(s')}{p(s)}=e^{-\beta(E_{s'}-E_s)}.
$$

从状态 $a$ 出发，以概率 $q(b\mid a)$ 提议状态 $b$。若提议对称，即 $q(b\mid a)=q(a\mid b)$，Metropolis 的**接受概率**为

$$
A(a\to b)=\min\!\left(1,e^{-\beta\delta E}\right),
\qquad \delta E=E_b-E_a.
$$

对不同状态 $a,b$，一步转移概率为 $T(a\to b)=q(b\mid a)A(a\to b)$。当 $E_b>E_a$ 时，正向接受概率为 $e^{-\beta(E_b-E_a)}$，反向接受概率 $A(b\to a)=1$。代入可验证细致平衡：

$$
\begin{aligned}
p(a)\,T(a\to b)
&=\frac{e^{-\beta E_a}}{Z}\,q(b\mid a)\,e^{-\beta(E_b-E_a)}\\
&=\frac{e^{-\beta E_b}}{Z}\,q(a\mid b)\\
&=p(b)\,q(a\mid b)\,A(b\to a)\\
&=p(b)\,T(b\to a).
\end{aligned}
$$

**global balance**　hard to achieve.

<img src="../../figures/monte-carlo-methods/mc_261130_global_balance.svg" width="250" height="166" alt="单向箭头从 a 到 b、从 b 到 c、再从 c 回到 a。" loading="lazy" decoding="async" />

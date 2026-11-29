---
title: "TDCP 模型选择：端点位移模型与速度模型的区别"
layout: article
date: 2026-10-23
category: "GNSS 定位算法"
author: "Andy"
summary: "从同一份 TDCP 观测出发，区分端点位移、等价的区间平均速度参数化和单点距离率近似，说明它们在运动假设、初始位置敏感性与误差上的真正差异。"
published: false
---

TDCP（Time-Differenced Carrier Phase）利用同一卫星相邻历元的载波相位差消除连续跟踪弧内的常数整周模糊度，可估计短时间内的高精度运动增量。

**先给结论：若输入是两历元载波相位，优先用“两端几何距离之差”建立观测方程，直接估计位移；需要区间平均速度时再除以时间间隔。** 但这并非因为“米”比“米每秒”更准确，而是因为常见的单点速度模型额外引入了距离率的时间近似。

## 1. 先分清三个经常混用的模型

设历元为 $t_1,t_2$， $h=t_2-t_1>0$，接收机位移为 $\Delta\mathbf x=\mathbf x_2-\mathbf x_1$，区间平均速度为 $\bar{\mathbf v}=\Delta\mathbf x/h$。对卫星 $s$，记 $\rho_k^s(\mathbf x_k)$ 为对应历元的站星几何距离。

| 模型 | 使用同一份 TDCP 时的几何表达 | 核心区别 |
| --- | --- | --- |
| **A：端点位移** | $\rho_2^s(\mathbf x_1+\Delta\mathbf x)-\rho_1^s(\mathbf x_1)$ | 直接建模两端距离差，不假设区间匀速 |
| **B：精确平均速度** | $[\rho_2^s(\mathbf x_1+h\bar{\mathbf v})-\rho_1^s(\mathbf x_1)]/h$ | 只是 A 除以 $h$，与 A 数学等价 |
| **C：单点距离率近似** | $(\mathbf u_m^s)^T(\mathbf v_m^s-\mathbf v_m)$ | 用一个时刻的 LOS 与相对速度代替整段距离变化，存在时间近似 |

这里的 C 是**用 Doppler 风格距离率方程处理 TDCP**，不是直接使用接收机输出的 Doppler 观测；两者的原始观测及噪声来源不能混为一谈（参考资料 [2]）。

因此，工程选型真正要比较的是 **A 与 C**。把 A 改写成 B 并不会天然提高或降低精度。

## 2. 端点位移模型：直接对应相位差

将载波相位乘波长转换成米。在同一连续跟踪弧内、没有周跳时，两个历元的整数模糊度相减为零。按统一约定改正卫星钟、大气、相位 wind-up 等项后，TDCP 观测可写为

$$
y^s=\rho_2^s(\mathbf x_1+\Delta\mathbf x)
-\rho_1^s(\mathbf x_1)+\Delta b+\eta^s,
$$

其中 $\Delta b$ 是**米单位**的接收机钟差增量， $\eta^s$ 包含差分后的噪声及残余模型误差。两端距离为

$$
\rho_k^s(\mathbf x_k)
=\left\|\mathbf s_k^s-\mathbf x_k\right\|.
$$

实际计算的 $\mathbf s_k^s$ 必须与对应发射时刻、地球自转及坐标系约定一致，不能直接把接收时刻星历坐标代入上式（参考资料 [3]）。

以第一历元位置 $\mathbf x_1$ 为给定参考，待估状态为 $[\Delta\mathbf x^{T},\Delta b]^T$。定义从接收机指向卫星的视线单位向量 $\mathbf u_2^s$，其几何主 Jacobian 为

$$
H_s=\begin{bmatrix}-(\mathbf u_2^s)^T&1\end{bmatrix}.
$$

多星联合估计三维位移和一个钟差增量，需至少四个独立且几何满秩的方程；若引入额外系统间钟差，未知数也随之增加。这里的 Jacobian 是固定有效卫星坐标时的几何主项；高精度实现还须随光行时与状态更新相关量。

这个模型**只需要两端位置**。无论区间内加速、减速还是转弯，只要两端相位连续且模型改正有效，观测方程都成立；它并不要求先生成接收机中点位置或假定匀速。

## 3. 精确平均速度与位移模型完全等价

令 $\bar{\mathbf v}=\Delta\mathbf x/h$、 $\bar\beta=\Delta b/h$。将上一式整体除以真实时间间隔 $h$：

$$
\frac{y^s}{h}
=\frac{\rho_2^s(\mathbf x_1+h\bar{\mathbf v})
-\rho_1^s(\mathbf x_1)}{h}
+\bar\beta+\frac{\eta^s}{h}.
$$

若位移域观测噪声协方差为 $R_\Delta$，则速度域必须同步换算：

$$
R_v=\frac{R_\Delta}{h^2},
\qquad
P_{\Delta\mathbf x}=h^2P_{\bar{\mathbf v}}.
$$

相同观测和改正、权重与先验也完成相应参数变换时，A、B 的最优解与统计信息完全一致。A 是“估计位移再求平均速度”，B 是“直接以平均速度为未知量”；**状态单位不同，不是两种不同精度的物理模型**。

还要注意： $\bar{\mathbf v}$ 是 $[t_1,t_2]$ 的**区间平均速度**，不是 $t_2$ 时刻的瞬时速度。若要求输出终点瞬时速度，还需要运动学模型或其他观测信息。

## 4. 单点速度近似究竟损失了什么？

设简化几何的 LOS 为 $\mathbf u(t)$，卫星与接收机速度分别为 $\mathbf v^s(t)$、 $\mathbf v_r(t)$。精确的距离变化满足

$$
\rho_2-\rho_1
=\int_{t_1}^{t_2}
\mathbf u(t)^T\!\left[\mathbf v^s(t)-\mathbf v_r(t)\right]dt.
$$

单点模型把积分近似成中点（或某个端点）的距离率乘 $h$：

$$
\rho_2-\rho_1
\approx h\,\mathbf u_m^T(\mathbf v_m^s-\mathbf v_m).
$$

这一步才引入额外误差。若 $\rho(t)$ 足够光滑，**中点距离率近似**的位移域误差主阶为 $O(h^3)$，除以 $h$ 后的速度域误差主阶为 $O(h^2)$；改用左、右端点距离率，位移域通常已有 $O(h^2)$ 误差。实际大小取决于视线方向变化、相对加速度及更高阶动态，不能只由采样率或“有无加速度”判断。

| 对比维度 | 端点位移模型 A | 单点距离率模型 C |
| --- | --- | --- |
| 几何 | 两端完整距离差 | 单时刻 LOS 与相对速度 |
| 接收机运动 | 不需要区间匀速假设 | 需解释代表时刻的速度与整段运动关系 |
| 中点状态 | 不需要构造 | 用中点时通常需要中点位置、速度或近似 |
| 卫星信息 | 两端位置、钟差和传播改正 | 单点位置与速度，或一致的距离率模型 |
| 主要差异 | 避免额外时间离散化 | 需验证近似误差是否小于预算 |
| 输出含义 | 位移，可换算区间平均速度 | 单时刻速度或区间平均速度的近似 |

如果已经对距离率做了**准确积分**并处理一致的改正，那不再是上表所说的单点近似；其结果可与端点距离差等价。

## 5. 两个不能夸大的“优势”

**其一：初始位置不敏感，不等于初始位置误差消失。**

若给定的第一历元位置有共同误差 $\mathbf e$，并把该偏差同时带入两个端点，则端点距离差的一阶模型偏差约为

$$
\delta f^s
\approx(\mathbf u_1^s-\mathbf u_2^s)^T\mathbf e.
$$

短间隔内 LOS 变化通常较小，所以共同位置误差的影响被抑制；但间隔变长、卫星几何变差或两端位置误差不一致时，这一性质不能直接保证精度。将位移误差除以 $h$ 后，其速度域敏感度仍是同一误差的单位换算，不能据此宣称 A 比精确 B 对初始位置更稳健。Cherfi 等对此类首历元位置不确定性做了专门分析（参考资料 [1]）。

**其二：噪声优势来自建模，不来自单位。**

设两端相位噪声协方差为 $R_1,R_2$，交叉协方差为 $C_{21}$，则

$$
R_\Delta=R_2+R_1-C_{21}-C_{21}^T.
$$

若两端独立且同方差，TDCP 标准差是单历元相位标准差的 $\sqrt2$ 倍；A、B 按 $h$ 正确换算后没有噪声精度差异。相邻 TDCP 还共享一个历元的相位：对白噪声，相邻差分的相关系数为 $-1/2$，不能在连续估计时简单当成独立观测。

同时，端点模型并不消除周跳、时标错误、星历/钟差残差、多路径或高动态跟踪问题；这些需要独立的质量控制。

## 6. 工程选择建议

1. **TDCP 位移/里程计的基础模型**：优先 A。按两端真实时刻计算完整几何和改正，联合估计 $\Delta\mathbf x,\Delta b$；输出平均速度时用真实 $h$ 缩放结果与协方差。
2. **已有“速度模型”实现**：先确认它属于 B 还是 C。若是 B，只需统一状态接口和单位，不必为“位移更优”重写算法；若是 C，重点评估时间离散化误差及中点状态来源。
3. **最小验证**：用相同的相位、改正和权重验证 A/B 等价；扫描时间间隔与动态，对比 A/C 的无噪声模型偏差；再加入初始位置扰动、相位噪声、周跳和时标误差。

一句话概括：**直接估计位移的价值，是忠实使用 TDCP 的“两端相位差—两端几何差”结构；它避免了单点速度近似，却不比数学等价的精确平均速度模型拥有额外信息。**

## 参考资料

1. Cherfi, Lesouple, Solà & Thevenon, [*Uncertainty Quantification of First Fix in a Time-Differenced Carrier Phase Observation Model*](https://pmc.ncbi.nlm.nih.gov/articles/PMC12158280/)，*Sensors*, 2025, 25(11), 3480；端点 TDCP 与初始位置误差。
2. [GNSS-SDR：Observables](https://gnss-sdr.org/docs/sp-blocks/observables/)；载波相位与 Doppler 的观测定义。
3. [GNSS-SDR：PVT](https://gnss-sdr.org/docs/sp-blocks/pvt/)；发射时刻几何、地球自转及坐标改正。
4. Lass & Ziebold, [*Development of Precise Point Positioning Algorithm to Support Advanced Driver Assistant Functions for Inland Vessel Navigation*](https://elib.dlr.de/146591/1/TransNav%202021.pdf)，TransNav 2021；单点/中点距离率近似的工程示例。

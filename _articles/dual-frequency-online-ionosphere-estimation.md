---
title: "双频 GNSS 接收机在线电离层延迟估计：Geometry-Free 组合、CV 滤波与 SPP 连续性"
layout: article
date: 2026-12-03
category: "GNSS 定位算法"
author: "Andy"
summary: "从双频伪距 Geometry-Free 组合出发，分析接收机频间偏差的可观测性、逐星 CV 滤波和星间鲁棒统计，并讨论电离层改正初始化、双频退化及 SPP Kalman Filter 的统计一致性。"
published: false
---

双频 GNSS 接收机可以利用电离层一阶延迟的频率色散特性消除大部分电离层误差。但直接构造 Ionosphere-Free（IF）伪距会放大码观测噪声，对于主要依赖伪距的低成本接收机，尤其是在低信噪比和城市环境下，未必总能获得更好的定位结果。

另一种做法是将电离层估计从 SPP 主滤波器中独立出来：利用双频伪距 Geometry-Free（GF）组合获得电离层与接收机频间偏差的混合观测，对其逐星进行时间域滤波，再利用星间统计建立公共偏差基准，最后改正原始伪距。

**这套架构的价值不在于 GF 比 IF 多提供了信息，而在于电离层变化通常具有时间连续性，可以用动态模型降低码噪声，同时保留现有 SPP 主滤波器的结构。** 代价是需要处理公共偏差不可观测、改正模式切换以及两个滤波器之间的相关性。

本文讨论仅依赖伪距（Code-only）的实现，不依赖载波相位连续性，也不以恢复绝对 TEC 或物理意义上的接收机 DCB 为必要目标。相关的独立改正量滤波、延迟及变化率递推估计、频间偏差统计和模型切换已有公开专利（参考资料 [1–6]）；本文是对这些技术及其模型衔接的分析，而非新颖性声明。

## 1. 双频伪距的 GF 与 IF 组合

对同一卫星 $$ s $$ 的同历元双频伪距，先依据相应信号、卫星钟参考和广播电文完成卫星端码偏差改正。用米作为单位，忽略高阶电离层项，可写为

$$
\begin{aligned}
P_1^s &= \rho^s+b_r-b^s+T^s+I^s+d_1+\epsilon_1^s,\\
P_2^s &= \rho^s+b_r-b^s+T^s+\gamma I^s+d_2+\epsilon_2^s,
\end{aligned}
$$

其中 $$ I^s $$ 是参考频率 $$ f_1 $$ 上的斜向一阶电离层延迟， $$ \gamma=(f_1/f_2)^2 $$， $$ d_1,d_2 $$ 为相应接收机码偏差； $$ b_r,b^s $$ 为接收机与卫星钟差。假定同组双频信号具有一致的时间基准，且观测已对齐。卫星端偏差改正的符号与基准必须按具体 ICD 确定，不能重复应用 TGD、ISC 或外部 DCB。

令 $$ \alpha=\gamma-1 $$、 $$ B=d_2-d_1 $$，则 GF 组合为

$$
z^s=P_2^s-P_1^s=\alpha I^s+B+\eta^s,
\qquad
\eta^s=\epsilon_2^s-\epsilon_1^s.
$$

GF 消去了几何距离、钟差和近似非色散的对流层延迟，保留一阶电离层频间差、接收机差分码偏差和噪声。这里的 $$ B $$ 是**同一信号对、同一接收机偏差组**的公共量，不宜直接假定相同物理频率的所有 GNSS 信号共享相同偏差。

传统 IF 伪距为

$$
P_{\mathrm{IF}}^s=\frac{\gamma P_1^s-P_2^s}{\alpha}
=P_1^s-\frac{z^s}{\alpha}.
$$

所以从 IF 伪距与原始伪距之差提取电离层改正，与缩放 GF 组合完全等价。如果不进行时间滤波，GF 改正原始伪距不会比直接 IF 组合具有额外噪声优势。

一般地，令 $$ R_{ij}=\operatorname{Cov}(\epsilon_i,\epsilon_j) $$，则

$$
\begin{aligned}
R_{\mathrm{GF}}&=R_{11}+R_{22}-2R_{12},\\
R_{\mathrm{IF}}&=\frac{\gamma^2R_{11}+R_{22}-2\gamma R_{12}}{\alpha^2}.
\end{aligned}
$$

当两频码噪声独立且标准差相同为 $$ \sigma $$ 时，IF 标准差为 $$ \sigma\sqrt{\gamma^2+1}/\lvert\alpha\rvert $$。GPS L1/L5 的 $$ \alpha\approx0.793 $$，放大倍数约为 2.59；GPS L1/L2 约为 2.98。这个结论依赖等噪声、独立观测假设，真实接收机不同信号的码噪声和多路径特性并不相同。

## 2. 为什么不直接估计接收机 DCB 与电离层延迟？

假设一个信号对下有 $$ n $$ 颗卫星，所有卫星使用相同的 $$ \alpha $$ 和公共偏差 $$ B $$。若将每颗卫星的电离层延迟及 DCB 一起作为状态，则

$$
\mathbf z=
\begin{bmatrix}\alpha\mathbf I_n&\mathbf 1\end{bmatrix}
\begin{bmatrix}\mathbf i\\B\end{bmatrix}+\boldsymbol\eta.
$$

这里 $$ \mathbf I_n $$ 为单位矩阵， $$ \mathbf i $$ 是各卫星斜向延迟构成的向量。观测矩阵的秩为 $$ n $$，未知数有 $$ n+1 $$ 个，其零空间包含

$$
\mathbf v=\begin{bmatrix}\mathbf 1\\-\alpha\end{bmatrix}.
$$

对于任意 $$ \lambda $$，将所有电离层延迟增加 $$ \lambda $$、同时将 $$ B $$ 减去 $$ \alpha\lambda $$，GF 观测保持不变。增加同组卫星数量并不能消除这一秩亏；在逐星独立的 CV 模型中，常量偏移同样不会因为增加历元而自动变得可观测。

因此，先估计可观测组合量

$$
u^s=\alpha I^s+B
$$

比直接为每颗卫星的 $$ I^s $$ 和公共 $$ B $$ 建立无约束联合状态更自然。要恢复绝对电离层延迟，仍需外部 DCB、广播/格网电离层先验，或局部 VTEC 及映射函数等额外约束。

## 3. 第一级：逐卫星二状态 Scalar KF

对于每颗卫星，维护组合延迟和组合延迟变化率：

$$
\mathbf x_k^s=
\begin{bmatrix}u_k^s&\dot u_k^s\end{bmatrix}^{T}.
$$

CV（Constant Velocity）在这里描述的是**组合延迟的局部变化趋势**，不是接收机的运动学模型。设真实历元间隔为 $$ h $$，采用连续白噪声驱动变化率的模型：

$$
F=\begin{bmatrix}1&h\\0&1\end{bmatrix},
\qquad
Q=q\begin{bmatrix}\frac{h^3}{3}&\frac{h^2}{2}\\[3pt]\frac{h^2}{2}&h\end{bmatrix}.
$$

$$ q $$ 为连续过程噪声谱密度，单位为 $$ \mathrm{m}^2/\mathrm{s}^3 $$。观测方程为

$$
z_k^s=H\mathbf x_k^s+\eta_k^s,
\qquad H=\begin{bmatrix}1&0\end{bmatrix}.
$$

预测和更新为

$$
\begin{aligned}
\hat{\mathbf x}^{-}_k&=F\hat{\mathbf x}^{+}_{k-1},\\
P_k^-&=FP_{k-1}^+F^T+Q,\\
\nu_k&=z_k-H\hat{\mathbf x}_k^-,\\
S_k&=HP_k^-H^T+R_{\mathrm{GF},k},\\
K_k&=P_k^-H^T/S_k,\\
\hat{\mathbf x}_k^+&=\hat{\mathbf x}_k^-+K_k\nu_k,\\
P_k^+&=(\mathbf I_2-K_kH)P_k^-(\mathbf I_2-K_kH)^T\\
&\quad+K_kR_{\mathrm{GF},k}K_k^T.
\end{aligned}
$$

由于每次更新只有一个标量观测，创新方差是标量，不需要矩阵求逆；但状态仍是二维，必须保留延迟与变化率之间的交叉协方差。每颗卫星只需维护两个状态及对称 $$ 2\times2 $$ 协方差的三个独立元素。

### 3.1 为什么需要变化率状态？

在薄壳电离层近似下，斜向延迟可写为 $$ I^s=M(E^s)V^s $$，其中 $$ M $$ 为映射函数， $$ E^s $$ 为卫星仰角， $$ V^s $$ 为穿刺点处的垂直延迟。其变化率包含

$$
\dot I^s=\frac{\partial M}{\partial E}\dot E^sV^s+M(E^s)\dot V^s.
$$

即使垂直延迟保持不变，卫星升降也会改变斜向延迟。接收机移动导致的穿刺点变化可进一步反映在 $$ \dot V^s $$ 中。组合状态的变化率为 $$ \dot u^s=\alpha\dot I^s+\dot B $$，不能简单解释为纯电离层变化率。

相对于 Random Walk 或固定时间常数的低通滤波，CV 模型具有预测局部趋势的能力，有望在同等降噪目标下减小持续斜坡的跟踪滞后。其优势并非无条件成立：电离层曲率、接收机硬件跳变以及持续多路径均可能破坏模型。

CN120446982A 已提出同时递推估计延迟及变化率的思路，并讨论变化率的一阶 Gauss-Markov 模型（参考资料 [1]）。若对变化率采用衰减参数 $$ \lambda $$，相应状态转移为

$$
F_{\mathrm{GM}}=
\begin{bmatrix}
1&(1-e^{-\lambda h})/\lambda\\
0&e^{-\lambda h}
\end{bmatrix}.
$$

当 $$ \lambda $$ 趋于零时，得到 CV 的状态转移。两者是相关的动态模型，不应把更换状态转移矩阵本身视为独立创新。

### 3.2 初始化与观测质量控制

首次双频观测可用 $$ \hat u_0=z_0 $$、 $$ \hat{\dot u}_0=0 $$ 初始化。初始 $$ P_{uu} $$ 应反映首个 GF 观测的不确定度； $$ P_{\dot u\dot u} $$ 由允许的变化率范围决定，若使用单次观测初始化，不能再把同一观测当成独立新信息更新一次。

$$ R_{\mathrm{GF}} $$ 可随两频 C/N0、仰角及跟踪质量变化， $$ q $$ 则控制电离层动态跟踪能力。可用归一化创新平方 $$ \nu_k^2/S_k $$ 辅助剔除异常观测，但应区分单星异常与多个信号同时出现的公共跳变。单星长期多路径不一定能通过时间滤波消除；公共码偏差跳变也不宜简单当作各卫星独立的测量异常。

可先标定固定 $$ q $$ 和按观测质量确定的 $$ R_{\mathrm{GF}} $$，再评估是否需要仰角变化率或创新驱动的自适应 $$ q $$。

## 4. 第二级：星间鲁棒统计与公共偏差基准

### 4.1 直接中位数不能恢复绝对 DCB

假设逐星 KF 已经收敛，忽略剩余估计噪声。若直接令

$$
\hat B_{\mathrm{med}}=\operatorname{median}_s(\hat u^s),
$$

则

$$
\hat B_{\mathrm{med}}\approx B+\alpha\operatorname{median}_s(I^s).
$$

再计算 $$ \hat I^s=(\hat u^s-\hat B_{\mathrm{med}})/\alpha $$，得到的实际上是

$$
\hat I^s\approx I^s-\operatorname{median}_j(I^j).
$$

这不是绝对电离层延迟，部分结果为负也并不表示真实传播延迟为负。中位数只是固定了一个公共基准（gauge），没有增加新的物理观测。卫星电离层延迟并非独立零均值噪声，因此不能依靠增加卫星数量使这一公共偏移消失。

### 4.2 定位等效电离层改正

若同一偏差组的 SPP 观测均使用参考频率 $$ f_1 $$ 和相同的改正基准，设 $$ m=\operatorname{median}_s(I^s) $$，则

$$
P_{1,\mathrm{corr}}^s=P_1^s-\hat I^s
\approx\rho^s+b_r-b^s+T^s+d_1+m+\epsilon_1^s.
$$

公共量 $$ d_1+m $$ 可以由对应的接收机钟差或组间偏差吸收。在每历元允许该公共参数自由估计时，公共偏移不改变相应加权最小二乘位置解。

但对于有钟差先验和过程模型的 SPP KF，这一性质并非自动成立：公共偏移随卫星集合变化而跳变时，钟差先验可能限制吸收能力，并通过位置—钟差互协方差影响位置。若只对部分卫星应用在线改正，或者同时将不同频点伪距纳入一个共享钟差的系统，也不能直接利用上述等价性。

更一般地，设 $$ C $$ 为 SPP 中钟差及偏差组的设计矩阵。只有位于 $$ \operatorname{Col}(C) $$ 中的改正基准差才能被这些状态完整吸收。不同频点的电离层缩放和接收机码偏差必须一并处理。

### 4.3 广播模型辅助的中位数

为避免直接以星间真实延迟的中位数为零点，可先减去每颗卫星在参考频点的广播模型延迟 $$ I_{\mathrm{brd}}^s $$：

$$
r^s=\hat u^s-\alpha I_{\mathrm{brd}}^s.
$$

再使用有效双频卫星计算

$$
\tilde B_k=\operatorname{median}_{s\in\mathcal{S}_k}(r^s).
$$

若需要降低低仰角、多路径或未收敛卫星的影响，可以改为加权中位数，权重综合观测质量、 $$ P_{uu}^s $$ 和连续跟踪时间。这里的星间统计与广播模型辅助思想已有相关技术，例如 CA2697963C（参考资料 [3]）。

输出的公共量可进一步在时间域平滑：

$$
\hat B_k=(1-\kappa_k)\hat B_{k-1}+\kappa_k\tilde B_k,
\qquad 0\leq\kappa_k\leq1.
$$

卫星不足或统计离散程度过大时停止更新，保持此前估计并增加其不确定度。对明显的公共硬件偏差跳变，应另行检测并重建基准，避免缓慢平滑将跳变长期残留在改正值中。

在线改正为

$$
I_{\mathrm{on}}^s=\frac{\hat u^s-\hat B}{\alpha}.
$$

在理想无噪声、且不考虑时间平滑时， $$ \tilde B=B+\alpha\operatorname{median}_s(I^s-I_{\mathrm{brd}}^s) $$。因此，它估计的是带有广播模型公共误差的等效 DCB，而非经过物理校准的 DCB。广播模型在这里提供改正基准，并不保证绝对精度。

不宜仅按 $$ P_{uu} $$ 计算公共量的不确定度：广播模型误差具有空间相关性，而中位数又是非线性统计量。有效卫星数量、MAD（Median Absolute Deviation）、模型误差下限以及随时间增长的偏差不确定度均应纳入质量管理。MAD 小只说明星间一致性较好，不能证明公共偏差估计准确。

### 4.4 若确实需要绝对延迟

另一条路线是在有限区域内假设垂直延迟近似相同：

$$
u^s=\alpha M(E^s)V+B+\eta^s.
$$

只要各卫星的映射函数有足够差异，模型中的 $$ V $$ 与 $$ B $$ 就具有独立估计条件。它以空间电离层模型换取可观测性，但也会引入空间均匀性误差；仰角分布过于集中时条件数会恶化。它适合作为对照或外部基准估计方法，不是本文逐星独立滤波必须依赖的假设。

## 5. 初始化、双频退化与广播模型衔接

在线估计模块应独立维护逐星状态和按信号对分组的公共偏差状态。冷启动先使用适用信号的 Klobuchar、BDGIM、NeQuick 等广播模型，不必阻塞 SPP。双频 GF 观测可用后，在后台积累滤波状态，待收敛才逐步接管改正。

| 阶段 | 电离层估计器行为 | SPP 使用的改正 |
| --- | --- | --- |
| INIT | 初始化逐星状态、公共基准 | 广播模型 |
| CONVERGING | 连续更新 GF KF；评估有效卫星数、创新和公共偏差质量 | 广播模型或小权重融合 |
| TRACKING | GF KF 与公共偏差持续更新 | 在线估计为主 |
| HOLDOVER | 缺失第二频点时仅做预测；公共量独立管理 | 预测结果与广播模型融合 |
| FALLBACK | 预测超出有效范围、状态不可信 | 广播模型；恢复双频后重新检验 |

不应仅以固定收敛时间作为接管条件。至少检查逐星估计方差、双频观测连续性、创新统计、偏差组中有效卫星数及公共偏差的稳定性。

### 5.1 双频丢失后的预测

当第一频点仍可参与 SPP，而第二频点暂时失锁时，GF KF 无新观测，但可继续 CV 预测。距离最后一次有效观测时间为 $$ t $$ 时，

$$
\begin{aligned}
\hat u(t)&=\hat u(0)+t\hat{\dot u}(0),\\
P_{uu}(t)&=P_{uu}(0)+2tP_{u\dot u}(0)\\
&\quad+t^2P_{\dot u\dot u}(0)+\frac{qt^3}{3}.
\end{aligned}
$$

预测不确定度随时间增长，可以据此决定是否继续使用历史信息。电离层改正方差还必须考虑公共偏差误差及其与逐星状态的相关性：

$$
\sigma_{I,\mathrm{on}}^2=
\frac{P_{uu}+\sigma_B^2-2\operatorname{Cov}(\delta u,\delta B)}
{\alpha^2},
$$

其中 $$ \delta u,\delta B $$ 指相对于对应模型基准的估计误差；若公共基准来自广播模型，还需评估广播公共误差未被 SPP 钟差吸收时的影响。

对于较长失锁，可将 CV 预测与广播模型变化趋势结合。例如在最后有效时刻 $$ t_0 $$ 保留改正残差

$$
e_0^s=I_{\mathrm{on}}^s(t_0)-I_{\mathrm{brd}}^s(t_0),
$$

再以当前广播模型加上残差预测作为过渡。若采用残差变化率模型，应同步使用组合延迟、公共偏差及广播延迟的变化率，并重新构造残差过程噪声，不能直接把原始 $$ \dot u $$ 当作残差速度。

### 5.2 连续融合

定义实际使用的改正量

$$
I_{\mathrm{use}}^s=I_{\mathrm{brd}}^s+
\beta_k^s(I_{\mathrm{on}}^s-I_{\mathrm{brd}}^s),
\qquad 0\leq\beta_k^s\leq1.
$$

收敛期间逐步增加 $$ \beta $$；退化期间随预测不确定度增长逐渐减小 $$ \beta $$。可以同时使用质量门限、最大 holdover 时间和权重变化率限制，避免频繁锁定/失锁导致改正震荡。

若两个改正的误差方差分别为 $$ V_b,V_o $$，互协方差为 $$ C_{bo} $$，并暂时假定同一基准且均无偏，则融合误差方差为

$$
V_{\mathrm{use}}=(1-\beta)^2 V_b+\beta^2 V_o+
2\beta(1-\beta)C_{bo}.
$$

其无约束最小方差权重为

$$
\beta_{\ast}=\frac{V_b-C_{bo}}{V_b+V_o-2C_{bo}}.
$$

实际可限制在 $$ [0,1] $$。分母接近零或相关性未知时，不宜直接使用该公式；广播模型参与公共偏差估计时，两种改正并非独立，且可能存在系统偏差。可采用保守权重与误差下限。

### 5.3 改正切换时的 SPP 钟差基准

设在同一历元、同一组原始伪距上，将旧的改正替换为新的改正，变化为 $$ \Delta\mathbf i $$。由于 SPP 使用减法改正，改正后的伪距变化为 $$ -\Delta\mathbf i $$。

以当前观测权矩阵 $$ W $$ 将改正差分解成钟差/偏差组公共分量和其余分量：

$$
\begin{aligned}
\mathbf a&=(C^TWC)^{-1}C^TW\Delta\mathbf i,\\
\Delta\mathbf i_\perp&=\Delta\mathbf i-C\mathbf a.
\end{aligned}
$$

这里假定 $$ C $$ 满列秩；否则应只对可估的组进行分解或使用加权伪逆。若 $$ \mathbf b $$ 是以米为单位的组钟差状态，则基准重置

$$
\mathbf b_{\mathrm{new}}=\mathbf b_{\mathrm{old}}-\mathbf a
$$

可使由公共改正变化引起的创新分量消失，剩余变化为 $$ -\Delta\mathbf i_\perp $$，仍可能影响位置更新。

这种调整应针对**改正基准的变化**，而不是任意消除真实钟差或电离层动态。若 $$ \mathbf a $$ 视为确定的坐标变换，协方差不因平移本身改变；若其由有噪声的 GF、公共偏差或位置模型估计而来，则必须评估重置量的不确定度和它与 SPP 状态的相关性。对于用于授时的物理钟差输出，应将导航内部等效偏差与物理时钟分开记录。

混合单频/双频观测时，建议所有改正对齐到统一模型基准，并在观测层检查未被 $$ C $$ 覆盖的残余公共分量；不能对仅一部分卫星的偏差简单调整全系统钟差。

## 6. 电离层 KF 与 SPP KF 的相关性

独立模块不意味着统计独立。GF 使用 $$ P_2-P_1 $$，SPP 又使用 $$ P_1 $$，同一原始码观测进入两个估计器。

暂设公共偏差已知且忽略它的估计误差，当前历元在线改正使用后验组合状态：

$$
\hat I_k=(\hat u_k^+-B)/\alpha.
$$

记 $$ K_u $$ 为第一级 KF 增益的延迟分量。当当前码噪声与先验状态误差独立时，

$$
\operatorname{Cov}(\epsilon_{1,k},\delta \hat I_k)
=\frac{K_u}{\alpha}(R_{12}-R_{11}).
$$

这里 $$ \delta\hat I=\hat I-I $$，并假定真实延迟在计算噪声协方差时为给定量。改正伪距的误差为 $$ \epsilon_1-\delta\hat I $$，故

$$
R_{\mathrm{corr}}=R_{11}+
\operatorname{Var}(\delta\hat I)
-2\operatorname{Cov}(\epsilon_1,\delta\hat I).
$$

若不考虑交叉项，当 $$ R_{12}=0 $$ 时通常会低估改正后的观测方差。极端情况下 $$ K_u=1 $$、无先验信息且 $$ B $$ 已知，改正噪声正好退化为第 1 节的 IF 组合噪声。这也是验证协方差实现是否正确的一个简单边界条件。

若公共偏差也由当前历元多星 GF 估计，其误差会引入星间相关性。一般形式为

$$
R_{\mathrm{corr}}=R_{P_1}+R_{\delta\mathbf i}
-C_{P_1,i}-C_{P_1,i}^T,
$$

其中 $$ C_{P_1,i}=\operatorname{Cov}(\boldsymbol\epsilon_{P_1},\delta\hat{\mathbf i}) $$。对于单一参考频率的组，共享的公共偏差误差会产生公共方向的协方差分量，但因其与逐星状态也相关，不能仅机械地添加一个独立秩一噪声项。

时间域同样存在相关性：历史 GF 观测已参与 SPP 状态估计，随后仍通过电离层预测影响当前改正。因此，即使改用先验电离层状态改正当前伪距以避免直接共享当前码噪声，仍不能保证其误差与 SPP 先验状态独立。

用 $$ e^-=\mathbf x_{\mathrm{true}}-\hat{\mathbf x}^- $$ 表示 SPP 先验误差， $$ \mathbf v $$ 为改正后观测噪声，令 $$ D=\operatorname{Cov}(e^-,\mathbf v) $$，则线性化创新为 $$ H e^-+\mathbf v $$，相应

$$
\begin{aligned}
S&=HP^-H^T+R+HD+D^TH^T,\\
K&=(P^-H^T+D)S^{-1},\\
P^+&=P^--(P^-H^T+D)S^{-1}(HP^-+D^T).
\end{aligned}
$$

这些表达说明：仅修改主滤波器的对角观测方差，不等价于完整处理跨滤波器相关性。完整的联合 KF 可作为一致性参考；在独立滤波架构中，可先使用经过验证的边缘协方差及保守权重，然后用创新自相关、NIS 和真实轨迹误差检查近似是否足够。对于非白噪声或不一致模型，不能不加检验地套用独立高斯 NIS 门限解释统计结果。

## 7. 已公开的相关技术

| 公开文献 | 与本文相关的技术 | 工程上需要进一步区分的问题 |
| --- | --- | --- |
| CN120446982A | 电离层延迟和变化率的状态递推估计 | CV/GM 动态参数及公共偏差基准 |
| CN118707549A / US20240329259A1 | 对双频电离层改正量独立降噪，再补偿伪距 | 改正基准与统计相关性 |
| CA2697963C | 双频/单频伪距混合定位与频间偏差处理 | 中位数约束及偏差组管理 |
| CN106405582A / B | 双频信息辅助广播电离层模型改正 | 预测协方差和模型衔接 |
| US20240134056A1 / US12613344B2 | 根据条件选择双频与其他电离层改正方式 | 切换期间的主滤波器连续性 |
| US11585948B2 / CN116670542B | 码相结合的电离层估计 | Code-only 与载波相位辅助方案的取舍 |
| US8085196B2 | SBAS 相关偏差校准 | 外部标定与自主在线基准的区别 |

这些公开技术覆盖了本文的大量基本思想。星间中位数和 CV 模型本身不应被视为具有确定的专利创造性。表格仅用于技术脉络梳理，不等同于逐项权利要求分析，也不是自由实施结论。

## 8. 总结

双频在线电离层改正的核心可以归纳为三个层次：

1. 在观测层利用 GF 组合消除共同几何项，并用逐星二状态 Scalar KF 降低码噪声、跟踪局部变化趋势。
2. 在改正层利用星间鲁棒统计和广播模型约束建立公共偏差基准，明确其结果是定位等效电离层改正，而不是天然可辨识的绝对 DCB。
3. 在定位层管理初始化、双频退化、基准切换和改正不确定度，避免独立估计器之间的相关性被忽略。

**在线电离层改正的有效性，应由定位精度、退化连续性和统计一致性决定，而不是仅由滤波后的 GF 曲线是否足够平滑决定。**

## 参考资料

1. [CN120446982A：一种双频电离层延迟估计方法及装置](https://patents.google.com/patent/CN120446982A/zh)，2025；延迟与变化率递推估计。
2. [CN118707549A：用于执行电离层误差校正的方法和 GNSS 接收机装置](https://patents.google.com/patent/CN118707549A/zh)，2024；同族美国公开 [US20240329259A1](https://patents.google.com/patent/US20240329259A1/en)。
3. [CA2697963C：Methods of calculating the position of a GNSS receiver from two-frequency and single-frequency pseudo-measurements](https://patents.google.com/patent/CA2697963C/en)，2016；双频与单频混合定位和频间偏差处理。
4. [CN106405582A：一种电离层误差的处理方法及装置](https://patents.google.com/patent/CN106405582A/zh)，2017；授权版 [CN106405582B](https://patents.google.com/patent/CN106405582B/zh)。
5. [US20240134056A1](https://patents.google.com/patent/US20240134056A1/en)，2024；对应授权 [US12613344B2](https://patents.google.com/patent/US12613344B2/en)。本文关于改正选择的描述依据公开申请版本。
6. [US11585948B2：Ionospheric delay estimation for global navigation satellite system signals](https://patents.google.com/patent/US11585948B2/en)，2023；同族中国授权 [CN116670542B](https://patents.google.com/patent/CN116670542B/zh)。
7. [US8085196B2](https://patents.google.com/patent/US8085196B2/en)，2011；SBAS 相关偏差处理。
8. [ESA Navipedia：Combination of GNSS Measurements](https://gssc.esa.int/navipedia/index.php/Combination_of_GNSS_Measurements)；GF 和 IF 组合的基本定义。
9. [ESA Navipedia：Klobuchar Ionospheric Model](https://gssc.esa.int/navipedia/index.php/Klobuchar_Ionospheric_Model)；广播电离层模型与映射函数。
10. [Estimation of single station interfrequency receiver bias using GPS-TEC](https://doi.org/10.1029/2007RS003785)，2008；单站接收机频间偏差估计。

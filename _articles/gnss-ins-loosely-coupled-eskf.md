---
title: "GNSS/INS 松组合 ESKF：从初始对准到多源量测更新"
layout: article
date: 2026-12-23
category: "GNSS 定位算法"
author: "Andy"
summary: "以 NavRef 的 LooselyCoupledEskf 为例，串联静止检测、重力粗对准、运动航向估计、ESKF 传播、TDCP 状态克隆及 GNSS/ZUPT/ZARU/NHC 更新，重点说明状态相关性、杆臂和鲁棒更新中的工程细节。"
published: true
---

GNSS 和 INS 的优势具有互补性：惯导机械编排（strapdown mechanization）能够以 IMU 频率连续输出位置、速度和姿态，但零偏导致误差随时间累积；GNSS 提供长期稳定的绝对位置和速度信息，却容易受到遮挡与多路径干扰。**松组合（loosely coupled）**不直接在滤波器中处理卫星伪距、载波相位，而是将 GNSS 解算得到的位置、速度或 TDCP 位移及其协方差，作为 ESKF 的外部量测。

本文围绕一条典型处理链：**静止检测与初始对准 → 初始化 ESKF → 创建 TDCP 参考历元克隆 → IMU 时间传播 → TDCP、GNSS 位置/速度及车辆运动约束更新**。示例函数及实现思路来自开源项目 [NavRef](https://github.com/shenqislx/NavRef) 的 [`LooselyCoupledEskf`](https://github.com/shenqislx/NavRef/blob/main/src/fusion/loosely_coupled_eskf.cpp)。本文关注算法设计和实现取舍，并非逐行代码注释；具体接口及默认参数以仓库对应版本为准。

## 1. Alignment：滤波开始之前先确定姿态

### 1.1 `detect_static_window`：多指标静止检测

静止不仅为粗对准提供低噪声的重力方向，也为后续 ZUPT（零速更新）和 ZARU（零角速度更新）提供触发条件。采用滑动时间窗，在窗口内分别计算角速度、比力的均值与离散程度，再结合 GNSS 速度检查。

设 <span markdown="0" class="math-inline">&#92;(N&#92;)</span> 个 IMU 观测为 <span markdown="0" class="math-inline">&#92;(&#92;boldsymbol&#92;omega_i,&#92;mathbf f_i&#92;)</span>，窗口均值为 <span markdown="0" class="math-inline">&#92;(&#92;bar{&#92;boldsymbol&#92;omega},&#92;bar{&#92;mathbf f}&#92;)</span>。NavRef 使用三维向量残差平方和计算离散程度：

<div markdown="0" class="math-display">&#92;[&#92;begin{aligned}
s_&#92;omega&amp;=&#92;sqrt{&#92;frac{1}{N-1}&#92;sum_i&#92;|&#92;boldsymbol&#92;omega_i-&#92;bar{&#92;boldsymbol&#92;omega}&#92;|^2},&#92;&#92;
s_f&amp;=&#92;sqrt{&#92;frac{1}{N-1}&#92;sum_i&#92;|&#92;mathbf f_i-&#92;bar{&#92;mathbf f}&#92;|^2},&#92;&#92;
r_g&amp;=&#92;big|&#92;|&#92;bar{&#92;mathbf f}&#92;|-g_{&#92;rm ref}&#92;big|.
&#92;end{aligned}&#92;]</div>

注意，这里的 <span markdown="0" class="math-inline">&#92;(s_&#92;omega,s_f&#92;)</span> 是**三个轴合并后的向量离散度**，而不是单轴标准差的平均值。静止判定还要求均值角速度模长较小，并在提供 GNSS 速度时要求速度不超过阈值。实现中的缺省策略如下：

| 检查项 | NavRef 默认值 | 作用 |
|---|---:|---|
| 样本数 | 至少 10 | 避免样本过少 |
| 窗口跨度 | 至少 0.4 s | 要求时间覆盖 |
| 陀螺向量离散度 | <span markdown="0" class="math-inline">&#92;(&#92;leq 0.02&#92;,&#92;mathrm{rad/s}&#92;)</span> | 排除抖动和转动 |
| 加速度向量离散度 | <span markdown="0" class="math-inline">&#92;(&#92;leq 0.08&#92;,&#92;mathrm{m/s^2}&#92;)</span> | 排除振动和变加速 |
| 平均角速度模长 | <span markdown="0" class="math-inline">&#92;(&#92;leq 0.05&#92;,&#92;mathrm{rad/s}&#92;)</span> | 排除稳定旋转 |
| 比力模长与参考重力差 | <span markdown="0" class="math-inline">&#92;(&#92;leq 0.5&#92;,&#92;mathrm{m/s^2}&#92;)</span> | 排除持续的线加速度 |
| GNSS 速度（可选） | <span markdown="0" class="math-inline">&#92;(&#92;leq 0.3&#92;,&#92;mathrm{m/s}&#92;)</span> | 交叉验证平移静止 |

样本数和窗口时间是**两个独立条件**；代码中使用“至少”，并不是必须严格大于 10 个样本和 0.4 s。位置已知时，从 WGS-84 重力模型取得 <span markdown="0" class="math-inline">&#92;(g_{&#92;rm ref}&#92;)</span>，否则采用标准重力近似。阈值属于工程初值，必须结合 IMU 噪声、车辆振动和 GNSS 速度误差标定。特别是近似恒速或恒角速度运动，可能仅凭方差难以识别。

### 1.2 `align_coarse_leveling`：利用重力完成横滚与俯仰粗对准

加速度计测量的是**比力**，静止时近似为重力加速度的反向，因此可根据平均比力估计机体坐标系中的竖直向下方向：

<div markdown="0" class="math-display">&#92;[&#92;mathbf d^b=-&#92;frac{&#92;bar{&#92;mathbf f}^b}{&#92;|&#92;bar{&#92;mathbf f}^b&#92;|}.&#92;]</div>

参考重力不是简单地假设与 ECEF 位置向量平行。NavRef 从 WGS-84/J2 地球重力模型计算 ECEF 重力，转换至当地 NED 系，再通过最短弧旋转进行**铅垂线修正（plumb calibration）**，补偿实际重力方向与局部坐标系 Down 轴之间的细小差异。

在已知安装旋转 <span markdown="0" class="math-inline">&#92;(R_b^v&#92;)</span>（可选）的情况下，先将观测到的重力方向转换到车辆系，再构造使其与 Down 轴一致的横滚、俯仰旋转。后续叠加外部航向角并转换成 ECEF 姿态。得到的初始状态包含位置、速度、姿态和陀螺零偏估计：

<div markdown="0" class="math-display">&#92;[&#92;hat{&#92;mathbf b}_g=&#92;bar{&#92;boldsymbol&#92;omega}^{b}-R_e^b&#92;boldsymbol&#92;omega_{ie}^{e},&#92;]</div>

其中第二项是投影到机体系的地球自转角速度。若启用初始零偏估计，不能把全部静止陀螺输出直接视为零偏；即使低成本 MEMS 的零偏远大于地转角速度，显式扣除该项仍有助于模型一致性。

**重力只能确定两个倾角自由度，不能确定 Yaw。** 初始航向需来自其他来源，如动态航向对准、可信的双天线航向或安装几何。GNSS 航迹角（course over ground）在足够速度且车辆无显著侧滑时可以近似车辆朝向，但不天然等于任意安装姿态的 IMU 航向。

此外，静止下的加速度零偏和初始倾斜误差存在耦合：小倾角误差本身就会产生约 <span markdown="0" class="math-inline">&#92;(g&#92;delta&#92;theta&#92;)</span> 的水平比力误差，无法仅靠单个静止重力观测独立辨识。NavRef 因而把初始加速度零偏设为零，后续再由动态激励与外部量测修正，而非假装静态粗对准能够估计全部零偏。

### 1.3 `align_kinematic_yaw_from_acceleration`：二维 Kabsch 航向匹配

如果没有可靠的外部航向，可以通过车辆机动时的**水平速度增量**估计绕当地 Down 轴的 Yaw。将 IMU 的加速度信息变换到已调平的水平坐标系并积分形成速度增量，与时间匹配的 GNSS 水平速度增量构成一组二维向量对：<span markdown="0" class="math-inline">&#92;(&#92;mathbf a_k=(a_{x,k},a_{y,k})^T&#92;)</span> 和 <span markdown="0" class="math-inline">&#92;(&#92;mathbf b_k=(b_{x,k},b_{y,k})^T&#92;)</span>。这里 <span markdown="0" class="math-inline">&#92;(&#92;mathbf a_k&#92;)</span> 只是向量的符号，并非瞬时加速度。

要求旋转矩阵 <span markdown="0" class="math-inline">&#92;(R(&#92;psi)&#92;)</span> 最小化

<div markdown="0" class="math-display">&#92;[&#92;min_&#92;psi&#92;sum_k&#92;|R(&#92;psi)&#92;mathbf a_k-&#92;mathbf b_k&#92;|^2,&#92;qquad
R(&#92;psi)=&#92;begin{bmatrix}&#92;cos&#92;psi&amp;-&#92;sin&#92;psi&#92;&#92;&#92;sin&#92;psi&amp;&#92;cos&#92;psi&#92;end{bmatrix}.&#92;]</div>

一般的 Kabsch 问题可以通过 SVD 求解，但二维平面只有一个旋转自由度。将目标函数展开，等价于最大化 <span markdown="0" class="math-inline">&#92;(C&#92;cos&#92;psi+S&#92;sin&#92;psi&#92;)</span>，其中

<div markdown="0" class="math-display">&#92;[&#92;begin{aligned}
C&amp;=&#92;sum_k(a_{x,k}b_{x,k}+a_{y,k}b_{y,k}),&#92;&#92;
S&amp;=&#92;sum_k(a_{x,k}b_{y,k}-a_{y,k}b_{x,k}),&#92;&#92;
&#92;hat&#92;psi&amp;=&#92;operatorname{atan2}(S,C).
&#92;end{aligned}&#92;]</div>

这比执行通用二维 SVD 更直接。代码还计算归一化的方向一致性指标

<div markdown="0" class="math-display">&#92;[&#92;mathrm{coherence}=&#92;frac{&#92;sqrt{C^2+S^2}}{&#92;sum_k&#92;|&#92;mathbf a_k&#92;|&#92;|&#92;mathbf b_k&#92;|},&#92;quad 0&#92;leq&#92;mathrm{coherence}&#92;leq1.&#92;]</div>

越接近 1，表示被采用的向量对能够被同一个二维旋转较一致地匹配。**它主要检验角度内符合性，不是完整的速度残差 RMS，也不直接代表航向估计的绝对精度**：速度增量的尺度误差或共同系统偏差未必会降低该指标。实现默认只采用双方水平速度增量模长均不低于 <span markdown="0" class="math-inline">&#92;(0.3&#92;,&#92;mathrm{m/s}&#92;)</span> 的向量对；激励不足时不应强行输出航向。使用增量前还需控制时间同步、重力补偿和 GNSS 速度质量。

## 2. Initialize ESKF：以名义状态为中心估计小误差

### 2.1 松组合的名义状态与误差状态

ESKF（Error-State Kalman Filter）不是用线性向量直接表示姿态，而是维护一个物理**名义状态**和围绕它的小误差。NavRef 的核心名义状态包括 ECEF 位置 <span markdown="0" class="math-inline">&#92;(&#92;mathbf r^e&#92;)</span>、速度 <span markdown="0" class="math-inline">&#92;(&#92;mathbf v^e&#92;)</span>、机体到 ECEF 的四元数 <span markdown="0" class="math-inline">&#92;(q_b^e&#92;)</span>、陀螺零偏 <span markdown="0" class="math-inline">&#92;(&#92;mathbf b_g^b&#92;)</span> 与加速度计零偏 <span markdown="0" class="math-inline">&#92;(&#92;mathbf b_a^b&#92;)</span>；对应 15 维误差状态为

<div markdown="0" class="math-display">&#92;[&#92;delta&#92;mathbf x=&#92;begin{bmatrix}&#92;delta&#92;mathbf r^{eT}&amp;&#92;delta&#92;mathbf v^{eT}&amp;&#92;delta&#92;boldsymbol&#92;theta^{bT}&amp;&#92;delta&#92;mathbf b_g^{bT}&amp;&#92;delta&#92;mathbf b_a^{bT}&#92;end{bmatrix}^T.&#92;]</div>

姿态误差采用机体局部切空间的小旋转，注入时通过 <span markdown="0" class="math-inline">&#92;(SO(3)&#92;)</span> 的 boxplus（四元数复合）实现，而非将三个 Euler 角直接加到姿态上。误差状态在一次量测校正并注入后回到零均值；**零均值不等于协方差为零**，不确定性仍由 <span markdown="0" class="math-inline">&#92;(P&#92;)</span> 保存。

当启用在线杆臂估计时，再增加机体系中从 IMU 到 GNSS 天线的 <span markdown="0" class="math-inline">&#92;(&#92;delta&#92;mathbf l^b&#92;)</span> 三维误差，常驻维度变为 18。TDCP 临时克隆又增加 6 维，因此活动状态维度会是 **15、18、21 或 24**。

### 2.2 `eskf.initialize(...)`：如何选择 <span markdown="0" class="math-inline">&#92;(P_0&#92;)</span>

初始化将对准结果作为名义状态，先验协方差可以通过各类 1-sigma 不确定度构造，也可以直接输入完整矩阵：

<div markdown="0" class="math-display">&#92;[P_0=&#92;operatorname{Cov}(&#92;delta&#92;mathbf x_0).&#92;]</div>

需要注意，代码允许分别指定初始横滚/俯仰和航向不确定度。它先在 NED 中构造 <span markdown="0" class="math-inline">&#92;(&#92;operatorname{diag}(&#92;sigma_{&#92;rm tilt}^2,&#92;sigma_{&#92;rm tilt}^2,&#92;sigma_{&#92;rm yaw}^2)&#92;)</span>，再变换到内部使用的机体系姿态误差切空间；不能把 NED 的三个角度方差不经转换便填入机体切空间矩阵。外部给定 <span markdown="0" class="math-inline">&#92;(P_0&#92;)</span> 时还需验证其对称、有限且正半定。

## 3. `clone_tdcp_anchor()`：为什么 TDCP 需要扩维状态

传统 GNSS 位置与速度是单历元观测；TDCP 位移则约束两个历元的**天线位置之差**。如果在时间 <span markdown="0" class="math-inline">&#92;(t_0&#92;)</span> 把历史位置记录为一个普通常数，到了 <span markdown="0" class="math-inline">&#92;(t_1&#92;)</span> 就会忽略起点估计的不确定性，以及起点与当前状态之间的相关性。

NavRef 使用 **stochastic cloning（随机状态克隆）**：把 <span markdown="0" class="math-inline">&#92;(t_0&#92;)</span> 的位置和姿态复制为独立索引的误差状态

<div markdown="0" class="math-display">&#92;[&#92;delta&#92;mathbf x_{&#92;rm aug}=&#92;begin{bmatrix}&#92;delta&#92;mathbf x_{&#92;rm base}&#92;&#92;&#92;delta&#92;mathbf r_0^e&#92;&#92;&#92;delta&#92;boldsymbol&#92;theta_0^b&#92;end{bmatrix}.&#92;]</div>

设 <span markdown="0" class="math-inline">&#92;(J_c&#92;)</span> 从基状态中选择 3 维位置和 3 维姿态误差，则扩维协方差是

<div markdown="0" class="math-display">&#92;[P_{&#92;rm aug}=&#92;begin{bmatrix}P&amp;PJ_c^T&#92;&#92;J_cP&amp;J_cPJ_c^T&#92;end{bmatrix}.&#92;]</div>

因此克隆并非人为增加一份独立噪声：刚复制时，两份状态完全相关。随后的 IMU 时间传播只推动当前 INS 状态，**历史克隆的边际协方差保持不变，但当前状态与克隆之间的交叉协方差会随状态转移改变**：

<div markdown="0" class="math-display">&#92;[P_{x,c}^{-}=&#92;Phi P_{x,c}^{+}.&#92;]</div>

这也是“冻结克隆状态”与“冻结整个克隆相关协方差”之间的重要区别。

对应 TDCP 位移的预测量为

<div markdown="0" class="math-display">&#92;[h_&#92;Delta=(&#92;mathbf r_1^e-&#92;mathbf r_0^e)+(R_{b,1}^e-R_{b,0}^e)&#92;mathbf l^b.&#92;]</div>

即 IMU 位移加上两端天线杆臂投影变化量。即使 IMU 原点没有发生平移，只要机体转动、天线不在 IMU 原点，GNSS 天线仍可能产生位移，不能省略姿态克隆。量测 Jacobian 也须同时包含**当前位置/姿态、历史位置/姿态以及可选杆臂误差**。

## 4. GNSS Epoch Loop：传播与更新

高频 IMU 和低频 GNSS 之间，算法交替执行时间更新与量测更新。下列代码仅用于说明数据流，省略 GNSS 质量控制、时间校准、回退策略与每一步的状态检查；不是可以直接复制编译的完整接口示例。

```cpp
// 示意性调用顺序：每个 GNSS 历元
eskf.propagate_to(gnss_epoch, imu_samples);

if (tdcp_valid) {
    eskf.update_tdcp_displacement(tdcp_measurement);
} else if (eskf.has_tdcp_clone()) {
    eskf.marginalize_tdcp_clone();
}

if (position_valid) eskf.update_gnss_position(position_measurement);
if (velocity_valid) eskf.update_gnss_velocity(velocity_measurement);
if (static_detected) {
    eskf.update_zupt(zupt_measurement);
    eskf.update_zaru(zaru_measurement);
}
if (nhc_valid) eskf.update_nhc(nhc_measurement);

// 当前历元成为下一次 TDCP 的候选起点（按数据连续性策略决定）
eskf.clone_tdcp_anchor();
```

注意：示例把 TDCP 放在最前面，是一种**有条件的工程调度**，不代表对所有数据、相关性模型和工况都具有统计最优性。不能在尚有未消费的旧 TDCP 时盲目覆盖旧克隆；当前历元更新完成后重新克隆，是为了使下一段 TDCP 使用已校正的起点姿态与协方差。

### 4.1 `propagate_step` 与 `propagate_to`：高频惯导机械编排

`propagate_step(s0,s1)` 负责一个相邻 IMU 样本对的演化。先依据经零偏修正的角增量和速度增量执行惯导机械编排，更新名义姿态、速度与位置；再从连续误差动力学模型建立离散状态转移矩阵 <span markdown="0" class="math-inline">&#92;(&#92;Phi&#92;)</span> 和过程噪声 <span markdown="0" class="math-inline">&#92;(Q_d&#92;)</span>，完成

<div markdown="0" class="math-display">&#92;[P_{k+1}^-=&#92;Phi_kP_k^+&#92;Phi_k^T+Q_{d,k}.&#92;]</div>

机械编排考虑坐标系旋转、重力和惯性传感器积分，不能误认为简单的“位置 += 速度 × 时间”。高频步进还需根据相邻样本构造合理角增量与速度增量，并处理 coning/sculling 耦合影响。错误状态模型与过程噪声离散化必须与名义状态定义、坐标系及时间间隔一致。

在 GNSS 时间不恰好与 IMU 采样重合时，由上层 `propagate_to(target_time,samples)` 通过插值和样本区间切分，**精确推进到 GNSS 物理时间戳**，而不是就近取一个 IMU 时间点。它在批量传播前保存状态快照；中途任一步失败，将状态、时间、协方差和最近陀螺测量回滚，避免滤波器停在半传播的状态。

若存在杆臂和 TDCP 克隆，核心 15 维状态传播的同时，也要传播它们与核心状态的交叉协方差。对固定克隆，其自身边际协方差无需增加过程噪声；在线杆臂估计则可按配置引入随机游走过程噪声。

### 4.2 `update_tdcp_displacement`：跨历元位移约束

TDCP WLS 输出的是 <span markdown="0" class="math-inline">&#92;([t_0,t_1]&#92;)</span> 的 ECEF 天线位移与协方差。预测量已在第 3 节给出，因此创新为

<div markdown="0" class="math-display">&#92;[&#92;mathbf y_&#92;Delta=&#92;Delta&#92;mathbf r_{&#92;rm GNSS}-h_&#92;Delta(&#92;hat{&#92;mathbf x}_1,&#92;hat{&#92;mathbf x}_0).&#92;]</div>

它约束的是两端位置差，不等同于 <span markdown="0" class="math-inline">&#92;(t_1&#92;)</span> 的瞬时速度。TDCP 的优点是相位差通常对短时位移敏感，但周跳、钟差残留、时间对齐和多路径仍可造成异常。NavRef 默认为 TDCP 配置 **Student-t 鲁棒核**，对归一化创新较大的量测连续降权，避免单个异常更新过度拉动状态。

完成 TDCP 更新后，代码默认移除历史克隆，使状态维度回到 15 或 18。需要精确区分：**成功更新或被门限拒绝时会按默认配置边缘化克隆；时间戳不匹配等错误路径不自动释放**，上层须决定重试还是清理。这里“边缘化”在实现中是保留已更新协方差的主状态块并删除克隆块，**不是把历史状态简单固定为无误差常数，也不是 Schur 补形成新的约束**。

把 TDCP 放在其他 GNSS 更新之前有三个可能的工程好处：及时删除临时克隆、减小随后矩阵操作的维度；用相对位移先改善当前线性化点；让后续量测以更新后的先验计算创新和 NIS。但这不能直接归结为“后面的 NIS 一定更准确”。后续 NIS 是否符合预期，仍依赖真实噪声、各 GNSS 解之间的相关性、线性化误差和模型失配。尤其是 TDCP、SPP 与 Doppler 来自相同卫星和接收机时，**各自协方差并不自动意味着三类解算量独立**。

### 4.3 `update_gnss_position`：天线位置与 IMU 原点之间的杆臂

GNSS 输出通常对应天线相位中心，而 INS 状态位置对应 IMU 原点。若杆臂 <span markdown="0" class="math-inline">&#92;(&#92;mathbf l^b&#92;)</span> 定义为机体坐标系下 IMU 指向天线的位置向量，则位置预测量为

<div markdown="0" class="math-display">&#92;[&#92;hat{&#92;mathbf r}_{&#92;rm ant}^e=&#92;hat{&#92;mathbf r}_{&#92;rm imu}^e+R_b^e&#92;mathbf l^b.&#92;]</div>

除位置误差外，Jacobian 还包括姿态项 <span markdown="0" class="math-inline">&#92;(-R_b^e[&#92;mathbf l^b]_&#92;times&#92;)</span>，以及启用在线杆臂估计时的 <span markdown="0" class="math-inline">&#92;(R_b^e&#92;)</span>。这意味着位置量测不仅修正位置，在存在杆臂、协方差相关性和姿态误差时也可以更新姿态。NavRef 的位置更新默认采用 **Huber 鲁棒核**，同时可为 GNSS 提供的协方差增加测量噪声下限。

### 4.4 `update_gnss_velocity`：速度杆臂还依赖旋转

GNSS 天线速度与 IMU 原点速度并不相同。使用 ECEF 速度状态和机体系原始角速度，NavRef 的速度预测量是

<div markdown="0" class="math-display">&#92;[&#92;hat{&#92;mathbf v}_{&#92;rm ant}^e=&#92;hat{&#92;mathbf v}_{&#92;rm imu}^e+R_b^e&#92;big[(&#92;boldsymbol&#92;omega_{ib}^b-&#92;hat{&#92;mathbf b}_g^b)&#92;times&#92;mathbf l^b&#92;big]-&#92;boldsymbol&#92;Omega_{ie}^e R_b^e&#92;mathbf l^b,&#92;]</div>

其中 <span markdown="0" class="math-inline">&#92;(&#92;boldsymbol&#92;Omega_{ie}^e=[&#92;boldsymbol&#92;omega_{ie}^e]_&#92;times&#92;)</span>。第二项是旋转杆臂引起的速度，第三项处理 ECEF 框架的地球自转关系。相较位置更新，速度更新还显式依赖**陀螺零偏和测量历元的角速度**，其 Jacobian 因而包含对陀螺零偏的敏感度。

这一细节在转弯时尤其明显：即使 IMU 原点速度不变，偏离旋转中心的天线也会产生附加速度。代码优先使用量测显式提供的原始陀螺读数，否则使用最近传播时的读数；未发生传播时有退化回退逻辑。因此，存在非零杆臂时应尽量提供与 GNSS 历元同步的角速度，不能依赖这个回退去表达真实转弯。速度量测同样默认使用 Huber 降权。

### 4.5 `update_zupt`：静止时的零速度伪量测

当第 1.1 节可靠判定载体静止，可以引入三维零速度量测

<div markdown="0" class="math-display">&#92;[&#92;mathbf z_v=&#92;mathbf 0,&#92;qquad
&#92;mathbf y_v=&#92;mathbf 0-&#92;hat{&#92;mathbf v}_{&#92;rm imu}^e,
&#92;qquad H_v=&#92;begin{bmatrix}0&amp;I_3&amp;0&amp;0&amp;0&#92;end{bmatrix}.&#92;]</div>

零速更新并不是将速度变量粗暴地赋值为零，而是将“应当接近零”的信息作为有协方差的观测，通过 Kalman 增益同时修正速度以及与其相关的其他状态。NavRef 的缺省零速量测标准差为 <span markdown="0" class="math-inline">&#92;(0.02&#92;,&#92;mathrm{m/s}&#92;)</span>，但车辆振动、静止检测误判、轮胎弹性运动都会影响这个值。只有 IMU 所代表的点确实近似静止时，才应使用这一约束。

### 4.6 `update_zaru`：静止不是陀螺读数为零

静止表示相对地球固定，但 IMU 仍随地球自转。忽略地转项，将原始陀螺输出直接当作零偏，会留下与姿态相关的系统误差。NavRef 用下面的观测模型：

<div markdown="0" class="math-display">&#92;[&#92;boldsymbol&#92;omega_{m}^{b}=R_e^b&#92;boldsymbol&#92;omega_{ie}^{e}+&#92;mathbf b_g^b+&#92;boldsymbol&#92;eta_g,&#92;]</div>

因此残差为

<div markdown="0" class="math-display">&#92;[&#92;mathbf y_&#92;omega=&#92;boldsymbol&#92;omega_m^b-&#92;left(R_e^b&#92;boldsymbol&#92;omega_{ie}^e+&#92;hat{&#92;mathbf b}_g^b&#92;right).&#92;]</div>

这项量测直接约束陀螺零偏，并通过地球自转投影与姿态发生弱耦合。对普通 MEMS IMU，地转角速度可能远低于噪声水平，因此不能将这种模型理解为可靠的静态陀螺罗经定向能力。代码的缺省 ZARU 量测标准差为 <span markdown="0" class="math-inline">&#92;(0.005&#92;,&#92;mathrm{rad/s}&#92;)</span>，实际应结合静止窗口的平均时间和噪声统计调整。

### 4.7 `update_nhc`：车辆坐标系的非完整约束

地面车辆通常沿车体纵向行驶。在**正常附着、无明显侧滑、跳跃等条件**下，车辆参考点在车辆坐标系的横向、垂向速度可近似视为零。NHC（Non-Holonomic Constraint）用一个二维零速度伪量测约束速度方向：

<div markdown="0" class="math-display">&#92;[&#92;mathbf z_{&#92;rm nhc}=&#92;begin{bmatrix}0&#92;&#92;0&#92;end{bmatrix},&#92;qquad
&#92;hat{&#92;mathbf z}_{&#92;rm nhc}=&#92;begin{bmatrix}v_y^v&#92;&#92;v_z^v&#92;end{bmatrix}.&#92;]</div>

关键是**车辆系不一定等于 IMU 机体系，更不等于 NED 或 ECEF 系**。应当明确标定 <span markdown="0" class="math-inline">&#92;(R_b^v&#92;)</span>，必要时还需考虑 IMU 与车辆参考点之间的杆臂：

<div markdown="0" class="math-display">&#92;[&#92;mathbf v_{&#92;rm ref}^{v}=R_b^v&#92;left[R_e^b&#92;mathbf v_{&#92;rm imu}^{e}+&#92;boldsymbol&#92;omega_{eb}^{b}&#92;times&#92;mathbf l_{&#92;rm ref}^{b}&#92;right],
&#92;quad &#92;boldsymbol&#92;omega_{eb}^{b}=&#92;boldsymbol&#92;omega_{ib}^{b}-&#92;hat{&#92;mathbf b}_g^b-R_e^b&#92;boldsymbol&#92;omega_{ie}^{e}.&#92;]</div>

实现选择该速度的第二、第三分量形成创新，使用独立的横向、垂向噪声（缺省各 <span markdown="0" class="math-inline">&#92;(0.15&#92;,&#92;mathrm{m/s}&#92;)</span>）。NHC 通过速度方向与姿态、零偏之间的相关性抑制 INS 漂移，在 GNSS 遮挡时尤其有价值；但如果车辆正在打滑、颠簸腾空或 IMU 安装角错误，错误的 NHC 会反而拉偏状态，因此必须**按运动工况选择性启用**。

## 5. 统一的鲁棒更新：NIS、Joseph Form 与误差注入

以上量测均可抽象为创新 <span markdown="0" class="math-inline">&#92;(&#92;mathbf y=&#92;mathbf z-h(&#92;hat{&#92;mathbf x})&#92;)</span>、线性化矩阵 <span markdown="0" class="math-inline">&#92;(H&#92;)</span> 和测量协方差 <span markdown="0" class="math-inline">&#92;(R&#92;)</span>。先计算名义创新协方差和 NIS：

<div markdown="0" class="math-display">&#92;[S=HP^-H^T+R,&#92;qquad
&#92;mathrm{NIS}=&#92;mathbf y^TS^{-1}&#92;mathbf y.&#92;]</div>

NIS 是**先验创新按预测创新协方差归一化后的平方距离**。NavRef 先用名义 <span markdown="0" class="math-inline">&#92;(S&#92;)</span> 求 NIS，可设置硬门限拒绝严重不一致的量测；否则根据鲁棒核计算权重 <span markdown="0" class="math-inline">&#92;(w&#92;)</span>，通过 <span markdown="0" class="math-inline">&#92;(R_{&#92;rm eff}=R/w&#92;)</span> 放大量测噪声，再计算增益 <span markdown="0" class="math-inline">&#92;(K&#92;)</span>。以代码中 Student-t 权重为例：

<div markdown="0" class="math-display">&#92;[w=&#92;operatorname{clip}&#92;left(&#92;frac{&#92;nu}{&#92;nu+&#92;mathrm{NIS}},w_{&#92;min},1&#92;right).&#92;]</div>

这里的权重规则是工程鲁棒核，并不意味着滤波器采用了完整的 Student-t 概率后验推断。Huber 及其平滑变体也使用同一套框架。更新后使用 Joseph 形式而不是简单 <span markdown="0" class="math-inline">&#92;(P^+=(I-KH)P^-&#92;)</span>：

<div markdown="0" class="math-display">&#92;[P^+=(I-KH)P^-(I-KH)^T+KR_{&#92;rm eff}K^T.&#92;]</div>

它通常更利于保持协方差对称与半正定。在将小姿态误差注入名义四元数之后，原先误差切空间坐标已经发生变化，协方差需要由 <span markdown="0" class="math-inline">&#92;(SO(3)&#92;)</span> 右 Jacobian 做 reset：

<div markdown="0" class="math-display">&#92;[P_{&#92;rm reset}=G_{&#92;rm reset}P^+G_{&#92;rm reset}^T.&#92;]</div>

如果 TDCP 克隆仍存在，当前姿态与历史克隆姿态的重置都必须处理。这个细节往往比“能否算出 Kalman 增益”更容易在长期运行中暴露数值或一致性问题。

## 6. 工程使用中的三个边界

**一是时间比更新公式更基础。** IMU、GNSS 位置、Doppler 速度、TDCP 起止历元必须指向相容的物理时间；若传感器时间基准未校准，传播插值做得再精确也无法消除跨源时间偏差。先离线评估时间同步，再将稳定模型接入滤波，通常比在滤波状态里无约束地增加时钟参数更稳妥。

**二是解算级松组合存在相关性问题。** GNSS 位置、速度与 TDCP 的协方差来自各自解算器，但不同解的共用卫星观测、导航产品和系统误差可能造成交叉相关。顺序更新时若直接假设独立，可能重复计入信息，导致 NIS/NEES 和 <span markdown="0" class="math-inline">&#92;(P&#92;)</span> 过度乐观。需要通过数据评估、协方差膨胀、联合更新或显式相关建模管理风险，而不能只凭使用了鲁棒核就认为统计一致。

**三是约束质量依赖适用条件。** 静止检测、初始重力对准、运动航向估计和 NHC 都隐含工况或安装条件。ZUPT/ZARU 与 NHC 也不是“越频繁越好”，只有当对应物理假设成立时才是真正有效的信息。

## 7. 小结

这条松组合 ESKF 处理链中，IMU 机械编排负责高频连续导航，GNSS 位置与速度负责绝对约束，TDCP 通过扩维克隆提供跨历元的精密位移信息，ZUPT/ZARU 和 NHC 则利用静止与车辆运动学特性补充约束。它们看起来是若干彼此独立的更新函数，实际上依赖统一的**坐标系、物理时间、误差状态定义和交叉协方差**。

如果只能记住两个容易忽略的实现点：**TDCP 历史锚点不是一个无误差的缓存值；GNSS 天线与车辆参考点也不必等于 IMU 原点。** 这两处处理是否一致，往往直接决定融合滤波器在转弯、停车和连续 GNSS 历元下是否可信。

## 代码与延伸阅读

1. [NavRef：LooselyCoupledEskf C++ 实现](https://github.com/shenqislx/NavRef/blob/main/src/fusion/loosely_coupled_eskf.cpp)
2. [NavRef：ESKF 接口与策略参数](https://github.com/shenqislx/NavRef/blob/main/include/navref/fusion/loosely_coupled_eskf.hpp)
3. [NavRef：惯导机械编排](https://github.com/shenqislx/NavRef/blob/main/src/ins/mechanization.cpp)
4. [TDCP 模型选择：端点位移模型与速度模型的区别](/articles/tdcp-displacement-versus-velocity-model/)
5. [多接收机钟差过程噪声的互相关](/articles/gnss-kf-multi-clock-q-cross-correlation/)

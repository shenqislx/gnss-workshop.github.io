---
title: "UD-KF 的数值稳定性：Bierman 更新、过程噪声与动态状态管理"
layout: article
date: 2026-11-29
category: "GNSS 定位算法"
author: "Andy"
summary: "从 P=UDU^T 的协方差分解出发，推导 Bierman 标量观测更新与 Agee–Turner 正 rank-one 注入，说明 GNSS CV 噪声的秩、ENU/ECEF 旋转，以及动态删除状态时的边缘化补偿。"
published: false
---

GNSS 滤波器常被写成两步：预测时用 $P^-=FP^+F^T+Q$ 传播协方差，观测时用卡尔曼增益修正状态与 $P$。在双精度、小状态量的离线程序中，直接维护完整 $P$ 很方便；但对嵌入式 GNSS 来说，单精度、长期递推、状态规模变化，以及过程噪声量级相差悬殊，都会让数值稳定性变得重要。

UD 滤波（UD Kalman Filter，UD-KF）并没有改变线性高斯卡尔曼滤波的估计结果。它将协方差保存成单位上三角矩阵和对角矩阵的乘积，并围绕因子来组织预测与观测更新。理解 UD 的关键不只是记住一组递推公式，还要明白每个因子如何贡献真实协方差，以及过程噪声和动态状态操作如何映射到这些因子。

下文统一采用 $P=UDU^T$、$U$ 为单位上三角、状态索引从 0 开始的约定。其他源码若采用 $P=U^TDU$ 或下三角分解，重构公式和循环方向都需要相应调整。

## 1. UD 分解、紧凑存储与真实协方差

### 分解约定

在精确算术下，UD 分解只是协方差的另一种表示：

$$
P=UDU^T,
$$

其中：

- $U$ 为单位上三角矩阵；
- $D=\operatorname{diag}(d_0,\ldots,d_{n-1})$；
- $d_i\ge 0$ 时，重构的 $P$ 保持半正定；对于严格正定的 $P$，这种单位上三角 UD 分解唯一。

UD 并不使各状态独立；状态之间的相关结构仍然保存在 $U$ 中。若 $P$ 仅半正定，零对角因子还需要由实现明确处理。

### 紧凑存储

一个二维数组 `Cov` 可同时存储：

- `Cov[i][i] = D_i`；
- `Cov[i][j] = U_{ij}`，其中 $i<j$；
- $U_{ii}=1$ 不单独存储；
- 下三角通常不使用；不要把未初始化的下三角元素当作 $P_{ij}$ 使用。

因此，直接读取 `Cov[i][j]` 当作位置与钟差的协方差，或者直接用 `Cov[i][i]` 当作状态标准差，都会误解存储语义。

### 为什么重构 $P_{ij}$ 要累加后续列

由矩阵乘法：

$$
P_{ij}=\sum_{k=0}^{n-1}U_{ik}d_kU_{jk}.
$$

由于 $U$ 为上三角矩阵：

$$
U_{ik}=0\quad(k<i),\qquad U_{jk}=0\quad(k<j),
$$

因此：

$$
\boxed{
P_{ij}=\sum_{k=\max(i,j)}^{n-1}U_{ik}d_kU_{jk}
}
$$

若只计算上三角，即 $i\le j$：

$$
\boxed{
P_{ij}=\sum_{k=j}^{n-1}U_{ik}d_kU_{jk}
}
$$

$$
\boxed{
P_{ii}=d_i+\sum_{k=i+1}^{n-1}U_{ik}^2d_k
}
$$

所以一般有：

$$
D_i\ne P_{ii}.
$$

这意味着读出某状态的方差不能只读一个对角槽位，计算任意两个状态的相关性也不能只查 $U_{ij}$。

### 一个三状态例子

若：

$$
U=
\begin{bmatrix}
1&u_{01}&u_{02}\\
0&1&u_{12}\\
0&0&1
\end{bmatrix},
$$

则：

$$
P_{01}=u_{01}d_1+u_{02}u_{12}d_2.
$$

第二项来自第 2 个 UD 随机方向对两个状态的共同作用。只累加 $k=1$ 的一项，会漏掉这一协方差贡献。

## 2. Bierman 标量观测更新为什么更稳

### 新息方差的非负累加

标量观测：

$$
z=hx+v,\qquad \operatorname{Var}(v)=r.
$$

新息方差：

$$
S=hPh^T+r.
$$

展开后：

$$
hPh^T=\sum_i\sum_j h_iP_{ij}h_j.
$$

非对角项允许为正或负，因此中间项可能出现大数正负抵消。

代入 $P=UDU^T$，定义：

$$
w=U^Th^T.
$$

则：

$$
\boxed{
S=r+w^TDw=r+\sum_i d_iw_i^2
}
$$

只要 $d_i\ge0$，每一项都非负。

常规展开的求和条件可写为：

$$
\kappa_{sum}
=
\frac{\sum_k|a_k|}{|\sum_ka_k|}.
$$

若正负项严重抵消，则 $\kappa_{sum}\gg1$。

UD 最终求和中：

$$
b_i=d_iw_i^2\ge0,
$$

若 $\sum_i b_i>0$，该非负累加的求和条件数为 1；当所有 $b_i=0$ 时，二次型本身为零，不宜再用该比例定义相对条件数。

因此，UD 能避免二次型 $w^TDw$ 最终累加阶段的正负抵消；但计算 $w=U^Th^T$ 本身仍可能出现抵消，低精度实现仍需检查尺度、舍入与溢出。

### 部分创新方差与 $D$ 的递推

若测量噪声方差 $r>0$，取 $\alpha_{-1}=r$，并对 $j=0,\ldots,n-1$ 定义：

$$
\alpha_j=r+\sum_{i=0}^j d_iw_i^2
=\alpha_{j-1}+d_jw_j^2.
$$

于是完整的新息方差为 $S=\alpha_{n-1}$。

$$
\boxed{
d_j^+=d_j\frac{\alpha_{j-1}}{\alpha_j}
}
$$

在 $r>0$、 $d_i\ge0$ 的条件下：

$$
0<\alpha_{j-1}\le\alpha_j,
$$

所以：

$$
0\le d_j^+\le d_j.
$$

这组比例式避免了直接计算两个接近正数的差，并与观测后协方差收缩的性质一致。它只适用于具有上述 $S$ 结构的标量卡尔曼测量更新，并不意味着任意负 rank-one 修改都可以安全处理。

### 标量 UD 的完整更新过程

Bierman 给出的是完整的标量 UD Kalman 测量更新流程，而不仅是一个抽象 rank-one 因子修改接口。

典型流程包括：

1. 计算残差；
2. 计算 $w=U^Th^T$；
3. 计算 $v=Dw$；
4. 非负项累加得到 $S$；
5. 更新 $D$；
6. 更新 $U$；
7. 递推未归一化 Kalman gain；
8. 更新状态。

在 GNSS 中，伪距和多普勒常常逐条进入滤波器。UD 实现可以边累计新息方差边更新因子，但需要使用同一时刻的旧 $U,D$ 计算递推量，避免原地覆盖后把新旧数据混用。

### 相关测量必须先处理 $R$

Bierman 标量序贯更新不等于“可以把任何向量观测直接拆成互不相关的标量”。若原始观测噪声有非对角协方差 $R$，必须保留相关性。例如，当 $R=LL^T$ 且 $R$ 正定时，先构造白化观测：

$$
\widetilde z=L^{-1}z,\qquad
\widetilde H=L^{-1}H,\qquad
\operatorname{Cov}(L^{-1}v)=I.
$$

此后可以对各行使用标量 UD 更新。在**线性、高斯、精确算术**且白化一致的条件下，批量更新和标量序贯更新等价，结果不应依赖观测顺序。若仅因“多星座共用钟差”便认定伪距观测噪声相关，或直接丢弃 $R$ 的非对角项，都会把状态耦合与测量噪声相关性混淆。

## 3. Time Update：从矩阵传播到因子传播

### 传播后需要重新形成 UD 因子

$$
P_k^-=\Phi P_{k-1}^+\Phi^T+Q.
$$

常规形式需要计算 $\Phi P\Phi^T$，再与 $Q$ 相加。

$$
P^+=U^+D^+U^{+T},
$$

所以：

$$
P^-=(\Phi U^+)D^+(\Phi U^+)^T+Q.
$$

令：

$$
A=\Phi U^+.
$$

由于 $A$ 一般不再是单位上三角矩阵，不能直接令 $U^-=\Phi U^+$。必须重新三角化或重新因子化。

在 UD 实现中，计算成本从完整协方差传播转为**因子传播、重新三角化和过程噪声注入**。当 $\Phi$ 很稀疏、而 $Q$ 需要拆成多个 rank-one 项时，运行时间可能主要消耗在噪声注入。

GNSS CV 状态转移通常含：

- 位置—速度块；
- 钟差—钟漂块；
- 大量单位阵和零元素。

因此 $\Phi U$ 可利用结构化行操作，不需要通用矩阵乘法。此时过程噪声方向数量、相关性和注入方法更容易成为主要成本。

### 正 rank-one 注入的物理意义

已知：

$$
P=UDU^T,
$$

希望直接得到：

$$
\boxed{
P_{\mathrm{new}}=P+caa^T,\quad c\ge0
}
$$

对应的新 $U,D$。

矩阵第 $j$ 列为：

$$
(aa^T)_{:,j}=a_ja.
$$

所有列都是同一个向量 $a$ 的倍数，因此：

$$
\operatorname{rank}(aa^T)=1\qquad(a\ne0).
$$

即使 $aa^T$ 的全部元素都非零，其秩仍为 1。rank-one 描述的是新增随机方向的数量，而不是被修改元素的数量。

若一个标量噪声 $w$ 通过向量 $a$ 作用于状态：

$$
\delta x=aw,\qquad \operatorname{Var}(w)=c,
$$

则：

$$
\operatorname{Cov}(\delta x)=caa^T.
$$

所以一次 rank-one update 对应一个独立标量随机源。

### 从噪声源构造 $Q$

若：

$$
Q=GQ_wG^T,
$$

且：

$$
Q_w=\operatorname{diag}(q_1,\ldots,q_m),
$$

令 $g_\ell$ 为 $G$ 的第 $\ell$ 列，则：

$$
\boxed{
Q=\sum_{\ell=1}^m q_\ell g_\ell g_\ell^T
}
$$

每一项调用一次原始 Agee–Turner positive rank-one update。

可先分解：

$$
Q=U_qD_qU_q^T
=\sum_i d_i^{(q)}u_i^{(q)}u_i^{(q)T}.
$$

理论上最少需要 $\operatorname{rank}(Q)$ 个非零、非负的 rank-one 项；实际调用次数还取决于是否保留物理独立噪声源、阈值和分解方法，不一定等于状态维数。

前提是 $Q\succeq0$，且每一项的权重都必须非负；存在负特征值的“过程协方差”不能靠硬塞一个负 rank-one 项修复。不要先把 $Q$ 当作完整矩阵；优先从独立过程噪声方向出发构造：

$$
\boxed{
Q=\sum_\ell c_\ell a_\ell a_\ell^T
}
$$

Agee–Turner 的正 rank-one 加法不等于任意 downdate 算法。若把权重直接改为负数，可能出现两个接近正数的差，导致严重抵消甚至负 $D$；标量 Kalman 观测更新应采用前述 Bierman 型稳定递推。

## 4. CV 模型的两种过程噪声不能混用

GNSS 的位置—速度 CV（constant velocity）模型看似只需一个加速度噪声参数，却存在两种常被混称为“白噪声加速度”的离散假设：采样间隔内抽取随机常量，或连续时间白噪声驱动。两者的协方差秩和时间幂次不同。

### 区间常值随机加速度

状态：

$$
x=[p^T,v^T]^T.
$$

单轴噪声映射：

$$
a=
\begin{bmatrix}
\frac12\Delta t^2\\
\Delta t
\end{bmatrix}.
$$

单轴过程噪声：

$$
\boxed{
Q_{axis}=q_a aa^T
}
$$

其秩为 1，因此三轴共需 3 次 rank-one update。

这里的 $q_a$ 是每个区间抽取的加速度**方差**，在位置、速度以米和米/秒表示时，单位为 $\mathrm{m}^2/\mathrm{s}^4$；它不是连续白噪声的谱密度。

### 连续白噪声加速度

单轴离散 $Q$：

$$
Q_{axis}=q
\begin{bmatrix}
\frac{\Delta t^3}{3}&\frac{\Delta t^2}{2}\\
\frac{\Delta t^2}{2}&\Delta t
\end{bmatrix}.
$$

其行列式（假设 $q>0$、 $\Delta t>0$）：

$$
\det(Q_{axis})=q^2\frac{\Delta t^4}{12}>0,
$$

所以单轴为 rank-two。

可拆为：

$$
\begin{bmatrix}
\frac{\Delta t^3}{3}&\frac{\Delta t^2}{2}\\
\frac{\Delta t^2}{2}&\Delta t
\end{bmatrix}
=
\frac{\Delta t^3}{12}
\begin{bmatrix}1\\0\end{bmatrix}
\begin{bmatrix}1&0\end{bmatrix}
+
\Delta t
\begin{bmatrix}\frac{\Delta t}{2}\\1\end{bmatrix}
\begin{bmatrix}\frac{\Delta t}{2}&1\end{bmatrix}.
$$

因此三轴共需 6 次 rank-one update。

其中 $q$ 是连续白加速度的谱密度，在位置、速度采用米和米/秒时单位为 $\mathrm{m}^2/\mathrm{s}^3$。即使两种矩阵都满足 PSD，它们也不是可以随意互换的过程模型；更换采样间隔时尤其容易暴露调参错误。

## 5. 在 ENU 定义噪声，在 ECEF 更新状态

GNSS 常在 ECEF 的 $X,Y,Z$ 坐标下存储状态，却希望给水平和垂直方向分别设过程噪声。这时适合先在本地 ENU 坐标中定义独立随机驱动，再将每个噪声方向旋转到 ECEF，而不必先形成完整的稠密 $Q$。

### ENU 与 XYZ 的状态映射

$$
\Sigma_a^{enu}=\operatorname{diag}(q_E,q_N,q_U).
$$

ENU 方向彼此独立，完整矩阵通常稀疏，rank-one 向量也很稀疏。

令：

$$
C=C_{xyz\leftarrow enu}=[e_{xyz},n_{xyz},u_{xyz}],
$$

位置和速度同时旋转：

$$
T=\begin{bmatrix}C&0\\0&C\end{bmatrix}.
$$

于是：

$$
Q_{xyz}=TQ_{enu}T^T.
$$

### 直接旋转 rank-one 方向

若：

$$
Q_{enu}=\sum_\ell c_\ell a_\ell^{enu}a_\ell^{enuT},
$$

则：

$$
\boxed{
Q_{xyz}=\sum_\ell c_\ell
(Ta_\ell^{enu})(Ta_\ell^{enu})^T
}
$$

只需旋转每个 rank-one 方向：

$$
a_\ell^{xyz}=Ta_\ell^{enu}.
$$

### 秩不变，但计算代价取决于稀疏性

坐标旋转不改变秩，所以：

| 模型 | ENU | XYZ |
|---|---:|---:|
| 随机常加速度 | 3 次 | 3 次 |
| 连续白噪声加速度 | 6 次 | 6 次 |

- ENU 向量更稀疏，例如一个方向只影响对应位置和速度两个元素；
- 转到 XYZ 后，一个局部方向通常在 $X,Y,Z$ 三轴都有非零分量；
- 若 Agee–Turner 实现能够利用零元素，ENU 状态下可更省；
- 若实现总是遍历完整状态，主要成本仍约为 $O(mn^2)$，两者差异不大；
- XYZ 的额外旋转代价通常远小于 rank-one 更新本身。

若：

$$
q_E=q_N=q_U=q,
$$

则：

$$
C(qI)C^T=qI.
$$

因此各向同性噪声不需要 ENU 到 XYZ 旋转，可直接沿 XYZ 三轴注入。

因此，ECEF 状态可以利用当前位置的 ENU 基向量直接生成随机驱动方向，按秩逐项注入 UD 因子。

## 6. 删除一个状态时，为什么不能直接删 UD 行列

多星座、模糊度、系统间偏差或其他动态状态经常需要增删。对完整 $P$ 删除坐标很直接；但对 $U,D$ 原地删同一行列，通常会悄悄丢失其他状态仍然需要的协方差贡献。

### 边缘化与条件化是两回事

设要删除第 $r$ 个状态。

若目标是保留其余状态的**边缘协方差**，则对完整协方差矩阵的正确操作是删除第 $r$ 行和第 $r$ 列：

$$
P_{\setminus r}=J_rPJ_r^T,
$$

其中 $J_r$ 是删除第 $r$ 个坐标的选择矩阵。

这不同于“已知 $x_r$ 的精确值并对其余状态进行条件化”。若 $P_{rr}>0$，后者对应 Schur 补：

$$
P_{aa\mid r}=P_{aa}-P_{ar}P_{rr}^{-1}P_{ra}.
$$

本节讨论的是前一种：从滤波状态中移除一个状态，但保留其余状态原有的边缘不确定性。

### 被删状态的 UD 列仍在影响前面的状态

令 $u_k$ 为 $U$ 的第 $k$ 列，则：

$$
\boxed{
P=\sum_{k=0}^{n-1}d_ku_ku_k^T
}
$$

第 $r$ 列为：

$$
u_r=
\begin{bmatrix}
U_{0r}\\
U_{1r}\\
\vdots\\
U_{r-1,r}\\
1\\
0\\
\vdots\\
0
\end{bmatrix}.
$$

所以 $d_r$ 对完整协方差的贡献不是只有 $P_{rr}$，而是：

$$
d_ru_ru_r^T.
$$

它同时影响所有 $i,j\le r$ 的协方差元素。

对完整 $P$ 删除状态坐标后，第 $r$ 个随机方向仍对前序状态产生贡献：

$$
d_r(J_ru_r)(J_ru_r)^T.
$$

但若直接删除 $U$ 的第 $r$ 行、第 $r$ 列以及 $D_r$，就把整个第 $r$ 个 rank-one 方向删除了。

设直接压缩后得到 $\widetilde U,\widetilde D$，并定义：

$$
a=J_ru_r
=
\begin{bmatrix}
U_{0r}\\
\vdots\\
U_{r-1,r}\\
0\\
\vdots\\
0
\end{bmatrix}.
$$

那么正确的边缘协方差满足：

$$
\boxed{
P_{\setminus r}
=
\widetilde U\widetilde D\widetilde U^T
+d_raa^T
}
$$

因此，正确实现是：

1. 保存 $d_r$ 和第 $r$ 列中 $U_{0r},\ldots,U_{r-1,r}$；
2. 删除并压缩 UD 存储中的第 $r$ 行、第 $r$ 列；
3. 将丢失的 $d_raa^T$ 作为一次 positive rank-one 项加回；
4. 使用原始 Agee–Turner 更新压缩后的 UD 因子。

### 为什么补偿只影响前序状态

因为 $U$ 为上三角矩阵：

$$
U_{ir}=0\qquad(i>r).
$$

删除第 $r$ 个坐标后，向量 $a=J_ru_r$ 只有原索引小于 $r$ 的分量可能非零：

$$
a_i=
\begin{cases}
U_{ir},&i<r,\\
0,&i>r.
\end{cases}
$$

因此补偿项：

$$
\Delta P=d_raa^T
$$

满足：

$$
\Delta P_{ij}=d_ra_ia_j.
$$

只有当：

$$
i<r,\qquad j<r
$$

时才可能非零。

所以：

- 原索引 $i,j<r$ 的左上区域需要重新吸收 $d_r$ 的贡献；
- 与后续状态的交叉块不会因该补偿项改变；
- 原索引大于 $r$ 的 UD 元素只需移动到压缩后的索引，不需要重新计算其数值。

### 三状态例子

设：

$$
U=
\begin{bmatrix}
1&u_{01}&u_{02}\\
0&1&u_{12}\\
0&0&1
\end{bmatrix},
\qquad
D=\operatorname{diag}(d_0,d_1,d_2).
$$

删除状态 $r=1$ 后，正确的边缘协方差为：

$$
P_{\setminus1}=
\begin{bmatrix}
d_0+u_{01}^2d_1+u_{02}^2d_2 & u_{02}d_2\\
u_{02}d_2 & d_2
\end{bmatrix}.
$$

若直接删除 UD 的第 1 行、第 1 列，只能得到：

$$
\widetilde U\widetilde D\widetilde U^T=
\begin{bmatrix}
d_0+u_{02}^2d_2 & u_{02}d_2\\
u_{02}d_2 & d_2
\end{bmatrix}.
$$

缺少的正是：

$$
d_1
\begin{bmatrix}u_{01}\\0\end{bmatrix}
\begin{bmatrix}u_{01}&0\end{bmatrix}.
$$

因此只需对删除位置之前的状态执行一次 positive rank-one 补偿。

这一结论依赖 $P=UDU^T$ 和单位上三角 $U$ 的约定。若代码维护的是 $P=U^TDU$、$LDL^T$ 或重排后的状态，受影响的方向必须重新推导，而不能直接照搬。

## 7. 算法选择与工程回归

上述几种因子更新方法解决的是不同问题，不能仅凭名称相近就互换实现。相关工作的发表时间与核心贡献如下：

| 年份 | 工作 | 主要作用 |
| --- | --- | --- |
| 1972 | Agee–Turner | 正 rank-one 修改后的三角因子更新 |
| 1973 | Carlson | 三角平方根滤波的另一条数值实现路线 |
| 1976 | Bierman | 稳定的标量 UD 测量更新 |
| 1976 | Thornton | UD 协方差因子的时间传播 |
| 1977 | Bierman 专著 | 系统整理因子化顺序估计方法 |

它们不是同一算法依次改版的因果链：Carlson 关注平方根形式；Agee–Turner 处理协方差的加法修改；Bierman 针对观测更新；Thornton 系统化时间传播。尤其不能把原始 Agee–Turner 的正 rank-one 公式中权重简单改负，冒充数值稳定的测量降秩更新。

对于 GNSS 实现，建议将验证分为以下几个互不替代的层次。

### 协方差重构与新息的一致性

给定任意严格正定的参考 $P$，先分解为 $U,D$，然后按上三角约定重构元素：

$$
P_{ij}=\sum_{k=\max(i,j)}^{n-1}U_{ik}d_kU_{jk}.
$$

对同一先验和同一标量观测，普通 KF 与 UD 实现的新息方差应一致：

$$
S_{\mathrm{cov}}=hPh^T+r,
\qquad
S_{\mathrm{UD}}=r+(U^Th^T)^TD(U^Th^T).
$$

再比较完整协方差更新后的矩阵与重构的 $U^+D^+U^{+T}$。在 $r>0$ 时，还可逐步检查 $0<\alpha_{j-1}\le\alpha_j$ 和 $0\le d_j^+\le d_j$。两种实现的差异应处于所用精度允许的舍入范围内。

### 过程噪声及动态状态的等价性

时间传播需覆盖实际 $\Delta t$、零过程噪声方向、CV 两种噪声模型，以及 ENU/ECEF 的各向异性转换。正 rank-one 注入后重构的 $P$，应等于直接计算的 $\Phi P\Phi^T+Q$；旋转不能改变 $Q$ 的理论秩。

状态删除则要以完整 $P$ 的主子矩阵为参考。分别删除第一个、中间和最后一个状态，比较压缩加补偿后的 UD 重构结果，并包含 $d_r=0$ 及较强交叉相关的情况。正确结果不能仅凭 $D_i$ 非负就认定，还必须和边缘协方差一致。

### 原地覆盖、低精度与噪声单位

更新 $U$ 之前应保留算法需要的旧列，覆盖 $D_j$ 前应保存旧值；因子更新循环的方向取决于分解约定。对定点和低精度浮点实现，应检查平方项累加器的动态范围和极小正数的舍入。

最后，日志中的每个噪声参数都应标明是**连续谱密度**还是**逐区间方差**，同时记录状态单位、实际采样间隔和坐标系。正确的数值因子化不能修复物理上设错的 $Q$ 或被错误对角化的测量噪声 $R$。

## 8. 总结

UD-KF 与普通协方差 KF 在理论上等价，但数值路径不同：$U,D$ 的每一列记录一个可分解的协方差方向；标量新息方差可以化成非负项求和；时间传播必须重新三角化并正确注入 PSD 的 $Q$。

对 GNSS 工程而言，最容易产生隐蔽错误的地方不是单条递推公式，而是三种“看起来合理”的近似：把连续白噪声与区间常值随机加速度混用、把共享过程噪声或相关观测错误对角化、以及动态删除状态时仅压缩 UD 因子而不补回被删随机方向的影响。

选择 UD、平方根或普通协方差实现，始终应在相同状态定义、相同 $Q/R$ 和相同观测模型下交叉验证。**数值稳定性不能替代物理模型正确性。**

## 参考资料

1. W. S. Agee and R. H. Turner, *Triangular Decomposition of a Positive Definite Matrix Plus a Symmetric Dyad, with Applications to Kalman Filtering*, White Sands Missile Range Tech. Rep. No. 38, 1972（参见 Thornton 论文附录 C）。
2. N. A. Carlson, *Fast Triangular Formulation of the Square Root Filter*, *AIAA Journal*, 11(9), 1259–1265, 1973。
3. G. J. Bierman, [*Measurement Updating Using the U-D Factorization*](https://doi.org/10.1016/0005-1098(76)90058-3), *Automatica*, 12(4), 375–382, 1976。
4. C. L. Thornton, [*Triangular Covariance Factorizations for Kalman Filtering*](https://ntrs.nasa.gov/citations/19770005172), JPL-TM-33-798 / NASA-CR-149147, 1976。
5. G. J. Bierman, [*Factorization Methods for Discrete Sequential Estimation*](https://shop.elsevier.com/books/factorization-methods-for-discrete-sequential-estimation/bierman/978-0-12-097350-7), Academic Press, 1977。
6. C. F. Van Loan, [*Computing Integrals Involving the Matrix Exponential*](https://doi.org/10.1109/TAC.1978.1101743), *IEEE Transactions on Automatic Control*, 1978（连续噪声离散化）。

相关阅读：[多接收机钟差过程噪声的互相关](/articles/gnss-kf-multi-clock-q-cross-correlation/)；[多星座 GNSS 的 ISTB 约束与 Bierman KF 白化](/articles/gnss-istb-constraint-whitening/)。

---
title: "中性利率能否从收益率曲线中恢复？"
paper_id: "federal_reserve:https://www.federalreserve.gov/econres/feds/is-the-neutral-rate-recoverable-from-the-yield-curve.htm"
source: "federal_reserve"
published: "2026-12-11T20:10:00"
score: 75.0
tags: ["paper", "banking-fiscal-monetary-policy"]
---

# 中性利率能否从收益率曲线中恢复？

> **英文原标题**：FEDS Paper: Is the Neutral Rate Recoverable from the Yield Curve?

[查看原文](https://www.federalreserve.gov/econres/feds/is-the-neutral-rate-recoverable-from-the-yield-curve.htm)

## 一句话结论

> 论文提出用带单位根因子的高斯仿射期限结构模型从国债收益率曲线中提取名义中性利率，发现变化可较精确推断但水平不确定性大，纳入调查利率预测可显著提高估计精度。

## 论文信息

- **作者**：-
- **来源**：Federal Reserve FEDS and IFDP
- **发布时间**：2026-12-11
- **相关度评分**：75.0
- **DOI**：-

## 相关性评分

- **商业银行**：0.0/10
- **货币政策**：7.5/10（最高匹配）
- **财政政策**：0.0/10

<details open>
<summary><strong>中文摘要</strong></summary>

Kasper Jørgensen 和 Don H. Kim 我们提出了直观的论据和经验证据，表明国债收益率曲线包含了关于 i⋆t（名义中性利率）的大量信息。通过使用带有单位根因子的高斯仿射期限结构模型，我们证明中性利率的变化可以从收益率曲线中相对精确地推断出来，尽管其水平存在较大的不确定性。由此得到的 i⋆t 估计值呈现出在经济上合理的时间序列变化，并在总体上与基于调查的 i⋆t 度量保持一致。将调查利率预测纳入模型估计中，即使对测量误差给予宽松的容许度，也能显著提高估计的精度，同时其时间序列行为基本保持不变。

</details>

<details>
<summary><strong>英文摘要</strong></summary>

Kasper Jørgensen and Don H. Kim We present intuitive arguments and empirical evidence that the Treasury yield curve contains a substantial amount of information about i ⋆ t , the nominal neutral interest rate. Using a Gaussian affine term structure model with a unit-root factor, we show that changes in the neutral rate can be inferred relatively precisely from the yield curve, although its level is subject to substantial uncertainty. The resulting i ⋆ t estimates exhibit economically plausible time-series variation and broadly track survey-based measures of i ⋆ t . Incorporating survey interest rate forecasts into model estimations, even with generous allowance for measurement error, markedly improves the precision of the estimates while leaving their time-series behavior largely unchanged.

</details>

## 深度解读

> 分析依据：**全文深读**

### 核心结论

本文研究名义中性利率 i*_t 能否从美国国债收益率曲线中可靠地恢复。作者构建了一个包含单位根因子的高斯仿射期限结构模型，其中 i*_t 作为状态向量元素直接进入模型。基于无套利原理，收益率与潜在因子之间的仿射关系仅依赖风险中性（Q测度）参数，而Q测度参数通常比物理（P测度）参数估计得更精确，因此 i*_t 的变化可以从收益率横截面中较精确地推断。使用1983年至2024年的美国国债收益率数据，作者发现 i*_t 的变化可被较精确地识别，但其水平存在较大不确定性。将调查利率预测纳入估计（即使允许较大的测量误差）可显著提高估计精度，而 i*_t 的时间序列行为基本不变。

### 主要创新

- 提出直观论证和实证证据，表明即使不依赖预期假说，收益率曲线也包含关于 i*_t 的大量信息，核心机制是无套利原理下的横截面限制。
- 构建了允许时变 i*_t 的最大灵活（MF）高斯仿射期限结构模型，将 i*_t 作为单位根因子直接纳入状态向量，并证明其可从收益率横截面中反演。
- 指出因子载荷仅依赖Q测度参数而非P测度参数，而Q测度参数通常估计更精确，从而为 i*_t 的可恢复性提供了理论依据。
- 使用精确扩散滤波器处理单位根因子的初始化问题，避免了依赖先验设定或数值扩散先验带来的不稳健性。
- 系统比较了强预期假说（SEH）、弱预期假说（WEH）和最大灵活（MF）三种设定下 i*_t 的估计结果，并检验了调查数据对估计精度的改进作用。

### 研究方法

论文采用高斯仿射期限结构模型，短期利率由n维状态向量线性驱动，状态向量在P测度下服从VAR(1)过程，其中第一个因子被设定为单位根过程以允许 i*_t 时变。通过本质仿射风险价格设定引入时变期限溢价。模型通过无套利条件导出收益率关于状态向量的仿射关系，因子载荷仅依赖Q测度参数。估计采用线性高斯状态空间表示和卡尔曼滤波，使用精确扩散滤波器处理单位根初始化，通过最大似然估计参数。数据为1983年1月至2024年6月的美国零息国债收益率（3个月至10年共8个期限），部分实现中纳入Blue Chip Financial Forecasts对3个月国库券利率的调查预测（6个月、12个月和5-10年期限）。

### 关键结果

从仅使用收益率数据的三因子最大灵活模型估计中，i*_t 点估计的平均标准差约为1.0个百分点，但大部分不确定性可归因于决定 i*_t 水平的参数，而非决定其时变行为的参数。；i*_t 估计具有合理的经济动态：从1980年代中期到2020年中期下降约6个百分点，随后到2024年中期上升约2个百分点。；i*_t 估计的波动性远小于远期利率，但与基于长期短期利率调查的 i*_t 代理变量大体同步。；纳入调查预测后，基准实现（长期调查测量误差标准差设为50个基点）下 i*_t 点估计的平均标准误为15个基点，95%置信区间宽度约60个基点，远小于宏观文献中常见的置信区间宽度。；调查数据的精度改进主要来自降低决定 i*_t 水平的参数不确定性，而 i*_t 的时间序列行为基本不变。；结果对调查测量误差大小（75、100个基点或视为缺失）和潜在因子数量的选择具有稳健性。；单位根非平稳性是模型的重要特征：仅用收益率数据估计的平稳模型可能导致与本文不同的 i*_t 定性行为。

### 技术栈

- 高斯仿射期限结构模型（Gaussian affine term structure model）
- 无套利定价与风险中性Q测度
- 本质仿射风险价格设定（essentially affine market price of risk）
- VAR(1)状态空间表示
- 卡尔曼滤波（Kalman filter）
- 精确扩散滤波器（exact diffuse filter，Koopman and Durbin (2000)方法）
- 最大似然估计
- 单位根过程与协整/非平稳时间序列分析

### 方法优势

- 提出了清晰且直观的理论机制，说明无套利原理（而非更强的预期假说）如何使收益率曲线包含 i*_t 信息，论证具有说服力。
- 模型设定灵活，最大灵活模型嵌套了强预期假说和弱预期假说等特殊情形，便于比较和识别信息来源。
- 使用精确扩散滤波器处理单位根初始化，避免了对初始先验的依赖，提高了估计的稳健性。
- 实证结果与调查数据进行了系统比较，并进行了多种稳健性检验（调查测量误差大小、因子数量等）。
- 估计精度显著优于宏观文献中常见的 r* 估计，政策含义明确。

### 主要局限

- i*_t 的水平估计仍存在较大不确定性，平均标准差约1.0个百分点（仅用收益率数据时）。
- 模型假设收益率测量误差同方差且高斯分布，可能无法完全刻画收益率曲线的复杂动态。
- 对有效下限的处理采用将低于25个基点的收益率视为缺失的简单方法，作者承认更精细的处理超出本文范围。
- 单位根假设下，风险中性远期利率和期限溢价在无限期限时发散，虽然作者认为在实证相关期限内影响不大，但仍是模型的理论局限。
- 调查数据的使用依赖于Blue Chip Financial Forecasts的可得性和插值方法，长期预测每半年才可得一次。
- 样本期从1983年开始，避开了1980年代初的高波动期，但可能遗漏结构性变化的影响。

### 与当前研究方向的关联

本文与利率与通胀、货币政策工具、中央银行政策工具等关键词高度相关。中性利率 i*_t 是货币政策立场校准的关键基准，直接影响对政策紧缩或宽松的判断。论文关于收益率曲线信息含量的分析对理解货币政策传导和利率期限结构具有重要意义。同时，论文涉及金融中介和债券市场的定价机制，与金融稳定和信用周期的宏观金融视角有一定关联。此外，论文对调查预测和参数不确定性的处理对中央银行政策制定和沟通具有参考价值。

---

_知识库更新时间：2026-12-12T15:04:04.956296_

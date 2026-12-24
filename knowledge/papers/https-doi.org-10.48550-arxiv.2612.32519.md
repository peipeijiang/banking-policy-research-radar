---
title: "货币、赤字与通胀：来自贝叶斯网络的阿根廷证据"
paper_id: "https://doi.org/10.48550/arxiv.2612.32519"
source: "openalex"
published: "2026-12-19T00:00:00"
score: 70.0
tags: ["paper", "banking-fiscal-monetary-policy", "Monetary Policy and Economic Impact", "Economic Theory and Policy", "Economic theories and models"]
---

# 货币、赤字与通胀：来自贝叶斯网络的阿根廷证据

> **英文原标题**：Money, Deficits and Inflation in Argentina: Evidence from Bayesian Networks

[查看原文](https://arxiv.org/abs/2612.32519)

## 一句话结论

> 论文用贝叶斯网络比较阿根廷通胀的货币主义与财政赤字货币化理论，发现数据支持财政货币化渠道和通胀预期作用，而直接货币—通胀联系方向不稳定，通胀惯性是最稳健特征。

## 论文信息

- **作者**：Daniela Agostina Gonzalez, Rodrigo García Arancibia, Ricardo Luis Descalzi
- **来源**：arXiv
- **发布时间**：2026-12-19
- **相关度评分**：70.0
- **DOI**：[https://doi.org/10.48550/arxiv.2612.32519](https://doi.org/10.48550/arxiv.2612.32519)

## 相关性评分

- **商业银行**：0.0/10
- **货币政策**：7.0/10（最高匹配）
- **财政政策**：7.0/10

<details open>
<summary><strong>中文摘要</strong></summary>

通货膨胀仍然是许多新兴经济体面临的主要宏观经济问题之一。阿根廷是一个典型案例，过去二十年来通胀持续高企，而关于其成因的争论至今未有定论。这场争论中有两种观点占据主导地位：一种将通胀视为本质上的货币现象，另一种则将其根源归于财政赤字及其货币化融资。本文提出一个新框架，利用贝叶斯网络（Bayesian networks）对相互竞争的通胀理论进行对比。每种理论被表示为一个有向无环图（directed acyclic graph），编码其所假设的关系，并与从数据中学习到的结构进行对照，而不预先施加函数形式或因果排序。为使该框架适用于宏观经济时间序列，我们开发了序列依赖下的推断扩展和滞后变量扩展，并引入一种有向弧强度度量，用以评估每条链接方向的稳定性。我们将该框架应用于2003—2024年的月度数据。数据支持财政货币化渠道以及实际货币余额通过通胀预期发挥的作用，而货币与通胀之间的直接联系在方向上较为脆弱，外部渠道表现为通胀的结果而非驱动因素。一旦纳入滞后项，惯性成为价格动态中最稳健的特征。这些结果表明，终止赤字的货币化融资是必要的但并非充分条件，反通胀还需要锚定预期并打破通胀惯性。

</details>

<details>
<summary><strong>英文摘要</strong></summary>

Inflation remains one of the main macroeconomic problems in many emerging economies. Argentina is a paradigmatic case, with persistently high inflation over the past two decades and an unresolved debate on its causes. Two views dominate this debate: one regards inflation as an essentially monetary phenomenon, while the other places its origin in fiscal deficits and their monetary financing. This paper proposes a new framework to contrast competing theories of inflation using Bayesian networks. Each theory is represented as a directed acyclic graph that encodes the relationships it postulates and is confronted with the structure learned from the data, without imposing a functional form or a causal ordering a priori. To adapt this framework to macroeconomic time series, we develop extensions for inference under serial dependence and for lagged variables, and introduce a directional arc strength measure that assesses how stable the orientation of each link is. We apply the framework to monthly data over 2003-2024. The data support the fiscal monetization channel and a role for real money balances through inflation expectations, whereas the direct money-inflation link is directionally fragile and external channels act as consequences rather than drivers of inflation. Once lags are included, inertia emerges as the most robust feature of price dynamics. These results suggest that ending the monetary financing of deficits is necessary but not sufficient for disinflation, which also requires anchoring expectations and breaking inflation inertia.

</details>

## 深度解读

> 分析依据：**全文深读**

### 核心结论

本文研究阿根廷2003—2024年持续高通胀的成因，旨在对比货币主义与财政主义两种通胀理论。作者将每种理论表示为有向无环图（DAG），并估计为离散贝叶斯网络，不预设线性函数形式或递归因果排序；通过结构学习从数据中识别依赖关系，并与理论网络比较。为适应月度宏观时间序列，作者提出三项扩展：移动块自助法用于序列依赖下的推断、跨评分投票选择学习结构、两阶段算法纳入滞后变量，并提出方向弧强度（CDAS）度量弧方向的稳定性。研究发现：货币—通胀直接联系方向脆弱；财政货币化渠道和通胀预期渠道获得稳健支持；实际与外部变量位于通胀下游；纳入滞后后通胀惯性成为最稳健特征。样本外指标支持学习结构优于理论结构。

### 主要创新

- 将竞争性通胀理论表示为DAG并估计为离散贝叶斯网络，在不预设线性形式与递归排序的条件下与数据学习结构对比。
- 提出移动块自助法（块长b=12）用于序列依赖下的参数与结构推断，并提出跨13种评分投票的结构选择程序。
- 提出两阶段滞后结构学习算法：局部阶段为每个变量选择最优滞后（Lmax=12），全局阶段在选定变量上学习结构并施加时间顺序黑名单。
- 提出方向弧强度度量CDAS，量化每条弧方向在重采样与模型配置下的稳定性，显式呈现递归识别方案以假设方式解决的方向不确定性。
- 采用保持互信息的Hartemink离散化方法，并以扩展/滚动窗口的样本外指标（MAEord、MSEord、Accadj、RPS）比较理论与学习结构。

### 研究方法

技术路线为：首先将简单货币模型（SMM）、开放经济货币模型（OEM）、高通胀模型（HIM）和财政主导模型（FDM）分别编码为理论DAG；其次将概念节点映射为可观测月度变量（通胀分为4档，其余变量3档），用Hartemink方法离散化；然后以Dirichlet先验（α=10）的贝叶斯估计学习条件概率表，用移动块自助法（B=1000）评估参数不确定性；结构学习采用爬山算法，跨13种离散贝叶斯网络评分投票选出最频繁结构，并以πt为汇节点黑名单聚焦通胀决定因素；滞后模型采用两阶段算法（局部BIC选滞后、全局爬山学习）；最后用块自助法（B=2500）在无限制与通胀受限两种配置下计算CDAS，并以初始训练窗口w=48个月的扩展与滚动窗口进行样本外预测评估。

### 关键结果

货币—通胀联系方向脆弱：SMM中ΔMt与πt同期相关，但CDAS为0.409，接近0.5无差异阈值，仅在施加理论限制时ΔMt→πt占优。；财政主导模型中数据支持货币化渠道（公共支出→货币增长→通胀），但不支持外部债务渠道。；高通胀模型中实际货币余额仅通过通胀预期影响通胀。；实际与外部变量位于通胀下游：计入预期后无直接汇率传递，通胀与实际汇率、经济活动的联系稳健地由通胀指向。；样本外指标显示学习结构在几乎所有指标和同期设定中优于理论对应结构，高通胀网络表现最佳；纳入滞后变量后性能大幅提升，模型间差异基本消失，通胀惯性成为最稳健特征。；结论认为结束赤字货币化对反通胀必要但不充分，还需锚定预期并打破通胀惯性。

### 技术栈

- 贝叶斯网络与有向无环图（DAG）
- 离散贝叶斯网络结构学习：爬山算法（hill-climbing）
- 13种离散贝叶斯网络评分（含BIC）与跨评分投票程序
- Dirichlet先验贝叶斯参数估计（α=10）
- 移动块自助法（moving-block bootstrap，b=12，B=1000与B=2500）
- 两阶段滞后结构学习算法（Lmax=12，局部BIC选滞后+全局爬山）
- Hartemink基于互信息的离散化方法
- CDAS方向弧强度度量（CDASratio与CDAS）
- 样本外评估：扩展窗口与滚动窗口（w=48），指标MAEord、MSEord、Accadj、RPS

### 方法优势

- 方法上不预设线性函数形式与递归因果排序，直接回应VAR/VEC研究中结论对变量排序敏感的问题。
- 将竞争性理论显式编码为DAG并与数据学习结构系统对比，框架具有可推广性。
- 针对时间序列提出块自助法、投票选结构与两阶段滞后学习等适配性扩展，并给出CDAS以显式量化方向不确定性。
- 使用月度数据（2003—2024）并对官方CPI不可靠时期进行拼接处理，数据构造有明确说明。
- 同时报告参数不确定性、结构稳定性与样本外预测表现，验证层次较完整。
- 政策含义明确：区分货币锚与财政锚，并指出预期锚定与打破惯性的必要性。

### 主要局限

- 离散化会损失信息，作者亦承认离散化可能破坏变量间依赖关系；每变量仅允许单一滞后是为简约性做出的设计选择，可能遗漏多阶滞后动态。
- CDAS是条件于弧存在的方向稳定性度量，且BIC为评分等价，同一马尔可夫等价类内方向得分相同，因此CDAS衡量的是学习程序所选方向的稳定性而非数据单独识别的因果方向。
- 滞后设定中跨期弧方向由时间固定，其CDAS恒为1，相关信息仅为弧出现频率。
- 样本为单一国家（阿根廷）月度数据，且季度GDP经线性插值到月度，可能引入测量误差。
- 通胀预期以UTDT调查月度均值代理，货币需求不可直接观测而以决定因素替代，均属代理变量假设。
- 样本中不含Cagan意义上的超通胀（50%/月）episodes，结论外推至极端情形需谨慎。

### 与当前研究方向的关联

本文与“利率与通胀”“财政与货币政策协调”“公共债务”“财政支出与税收”等关键词高度相关：核心议题是货币主义与财政主义通胀理论的对比，涉及财政赤字、货币化融资、公共支出与税收、外部债务渠道、通胀预期与汇率传递。与“中央银行政策工具”“量化宽松”相关性中等，文中讨论货币政策锚与财政锚的政策选择但未直接评估具体央行工具或QE。与“银行信贷与风险承担”“资本和流动性监管”“金融中介”“宏观审慎政策”“金融稳定”“信用周期”相关性较低，文中未涉及银行信贷、监管或金融稳定指标。方法上采用贝叶斯网络与结构学习，具有明确识别策略（结构学习+CDAS+样本外验证）与政策含义，符合研究筛选偏好。

---

_知识库更新时间：2026-12-24T06:40:47.389566_

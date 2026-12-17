---
title: "银行合并动态的定量模型"
paper_id: "repec:RePEc:fip:fedpwp:104232"
source: "philadelphia_fed"
published: "2026-12-15T00:00:00"
score: 95.0
tags: ["paper", "banking-fiscal-monetary-policy"]
---

# 银行合并动态的定量模型

> **英文原标题**：A Quantitative Model of Bank Merger Dynamics

[查看原文](https://ideas.repec.org/p/fip/fedpwp/104232.html)

## 一句话结论

> 本文构建主导-边缘银行并购动态模型，研究1994年Riegle-Neal法案后银行集中度上升对竞争、效率、稳定性及大小银行贷款反应的影响，并考察贷款市场势力对货币政策有效性的作用。

## 论文信息

- **作者**：Dean Corbae, Pablo D'Erasmo, Charles Smith
- **来源**：Working Papers
- **发布时间**：2026-12-15
- **相关度评分**：95.0
- **DOI**：10.21799/frbp.wp.2026.62

## 相关性评分

- **商业银行**：9.5/10（最高匹配）
- **货币政策**：5.0/10
- **财政政策**：0.5/10

<details open>
<summary><strong>中文摘要</strong></summary>

我们构建了一个简单的银行合并过程模型，以研究1994年《里格尔-尼尔法案》（Riegle–Neal Act）取消银行跨州设立分支机构限制后银行集中度的上升。受数据启发——目前四家（主导）银行拥有超过40%的美国存款市场份额，而其余约4，000家（边缘）银行占据剩余份额——我们采用带有合并阶段的“主导-边缘”（dominant-fringe）框架，来建模监管变化使跨州设立分支机构成为可能之后集中度的上升。我们研究了合并浪潮对银行业竞争、效率和稳定性的影响。我们重点关注大银行和小银行贷款对特异性存款冲击的异质性反应（即其边际贷款倾向），以及这如何转化为我们在银行业中记录的粒度（granularity）现象。此外，我们还考察了货币政策有效性如何随贷款市场势力（loan market power）的上升而变化。

</details>

<details>
<summary><strong>英文摘要</strong></summary>

We develop a simple model of the bank merger process to study the rise in bank concentration following the deregulation of bank branching that resulted from the Riegle–Neal Act of 1994. Motivated by the data — currently four (dominant) banks have over 40 percent of the U.S. deposit market share while the remaining approximately 4,000 (fringe) banks cover the rest — we apply a dominant-fringe framework with a merger stage to model the rise in concentration following the change in regulation making interstate branching possible. We study the effect of the merger wave on competition, efficiency, and stability of the banking industry. We focus on the heterogeneous response of big and small banks’ lending to idiosyncratic deposit shocks (i.e., their marginal propensity to lend) and how this translates to granularity we document in the banking industry. Further, we examine how the effectiveness of monetary policy varies with rising loan market power.

</details>

## 深度解读

> 分析依据：**全文深读**

### 核心结论

本文研究1994年《里格尔-尼尔法案》放松银行跨州设立分支机构管制后，美国银行业集中度上升的现象。作者构建了一个主导-边缘（dominant-fringe）框架并加入合并阶段的模型，以刻画当前四家主导银行占据超过40%存款市场份额、其余约4000家边缘银行覆盖剩余市场的结构。模型允许固定成本、进入退出和合并，并采用全局求解方法求解马尔可夫完美均衡。论文利用Call Reports等数据估计参数，验证模型能匹配市场份额的未目标化转型路径，并运行反事实政策实验：若未实施里格尔-尼尔法案会怎样，以及货币政策银行信贷渠道在改革前后的变化。研究发现改革导致短期和长期利率上升8至20个基点，失败率短期减半，福利在短期和长期分别增加0.5%和0.8%的消费等价；改革后货币政策传导似乎减弱。

### 主要创新

- 将Gowrisankaran和Holmes（2004）的主导-边缘框架扩展至银行合并动态，引入固定成本以产生规模报酬递增和非线性合并定价，需用全局方法求解马尔可夫完美均衡。
- 在模型中同时允许进入和退出，并允许合并促进进入（银行可进入后被主导银行收购），从而同时解释银行数量下降和主导银行市场份额上升。
- 将合并阶段与贷款市场竞争、存款随机匹配、存款保险和银行失败相结合，研究合并对竞争、效率、稳定性和货币政策传导的影响。
- 实证上估计银行边际贷款倾向（MPL）并发现其随银行规模上升，Top 4银行MPL为0.959，且改革前高于改革后；同时构建粒度残差回归量化主导银行特质冲击对总量信贷和GDP的解释力。
- 利用模型进行反事实分析，量化里格尔-尼尔法案对利率、失败率、福利和货币政策银行信贷渠道的影响。

### 研究方法

论文采用理论建模与实证估计相结合的方法。实证部分：利用Call Reports和Summary of Deposits数据描述银行集中度、地理扩张、合并率、失败率、贷款加成和Q比率；通过回归方程（1）-（3）估计银行边际贷款倾向（MPL），其中存款增长分解为永久和暂时冲击；构建Gabaix（2011）式粒度残差Γt并回归总量银行信贷、总信贷和GDP增长以评估R2。理论部分：构建无限期离散时间主导-边缘模型，包含借款人（离散选择银行或非银行贷款、存在外部选项和监控成本）、储蓄者（存款、银行股票、证券）、银行（主导银行和边缘银行，合并阶段主导银行向边缘银行提出接受或放弃报价，受合并监管成本约束）和非银行；采用全局方法求解马尔可夫完美均衡；校准参数后运行反事实政策实验。

### 关键结果

数据上，Top 4银行存款份额从1994年前的不到15%上升至超过40%，银行数量从1983年超过12000家降至2023年不到4000家；Top 4银行活跃分支机构所在州数从平均4个增至35个。；96%的银行合并中收购方资产显著大于目标方，中位收购方资产超过目标方七倍；99%的Capital IQ合并中收购方市值大于目标方；目标方规模加权平均收购价与市值比为1.11，中位数为1.35。；全样本（1984-2019）平均MPL为0.510，Top 4银行MPL为0.959；改革前（1984-1993）Top 4银行MPL高于其他银行，但该差异在GFC后（2011-2019）消失。；粒度残差回归中，Top 4银行特质存款冲击对银行信贷增长的R2在转型期（1994-2010）为0.309，改革前为0.104，GFC后为0.084；对总信贷和GDP的解释力分别最高约10%和8.5%。；反事实分析表明，里格尔-尼尔法案导致短期和长期利率分别上升8和20个基点；失败率短期减半；福利在短期和长期分别增加0.5%和0.8%消费等价；改革后货币政策对银行信贷的传导似乎减弱。

### 技术栈

- 主导-边缘（dominant-fringe）产业组织框架
- 马尔可夫完美均衡（Markov Perfect Equilibrium）与全局求解方法
- 离散选择模型（type one extreme value分布）
- Gabaix（2011）粒度残差方法
- Olley-Pakes（1996）配置效率度量
- 固定效应面板回归与工具变量思路（文中提及Gabaix和Koijen（2024）的IV方法）
- H-P滤波（参数1600）提取GDP趋势
- Cournot贷款市场竞争
- 存款保险与银行失败机制

### 方法优势

- 模型结构紧扣数据事实：四家主导银行与约4000家边缘银行的市场结构、合并以大吃小、银行数量下降与份额上升并存。
- 将合并动态、进入退出、贷款市场竞争和货币政策传导整合在一个可求解的定量框架中，政策反事实分析具有明确的福利度量。
- 实证部分提供了新的MPL估计和粒度回归证据，并解释了粒度回归系数低于MPL估计的原因（主导银行与边缘银行残差负相关）。
- 模型验证了未目标化的市场份额转型路径，增强了模型可信度。
- 对合并监管（10%存款份额上限、HHI约束）进行了显式建模，政策含义直接。

### 主要局限

- 模型将主导银行设为代表性原子银行、边缘银行设为同质原子less银行，可能简化了银行异质性和地理差异。
- 合并报价采用主导银行接受或放弃的极端假设，可能高估主导银行议价能力。
- 非银行部门以简化形式引入，未内生化非银行技术或监管变化。
- 反事实分析假设只有合并限制变化、其他参数不变，可能忽略同期其他结构性变化。
- 部分实证结果（如GFC后Top 4银行MPL差异不显著）统计精度有限，粒度回归R2在不同时期波动较大。

### 与当前研究方向的关联

本文与银行信贷与风险承担、资本和流动性监管、金融中介、金融稳定和信用周期等关键词高度相关。论文直接研究银行合并对竞争、效率、稳定性和货币政策银行信贷渠道的影响，涉及存款保险、合并监管（HHI和市场份额上限）以及银行失败率，属于金融中介与金融稳定领域的核心议题。同时，论文分析货币政策冲击下主导银行与边缘银行贷款反应的异质性，与货币政策传导和银行信贷渠道关键词直接相关。论文使用Call Reports等可靠数据、明确的回归识别策略和反事实政策实验，符合优先选择标准。

<details>
<summary><strong>发现与关联证据</strong></summary>

- **provider**：IDEAS/RePEc
- **series_url**：https://ideas.repec.org/s/fip/fedpwp.html
- **free_download**：True
- **date_precision**：day

</details>

---

_知识库更新时间：2026-12-17T06:30:00.613678_

---
title: "欧洲央行在国家议会：话语映射及其驱动因素"
paper_id: "ecb:https://www.ecb.europa.eu//pub/pdf/scpwps/ecb.wp3316~964dc1dc2a.en.pdf"
source: "ecb"
published: "2026-12-08T10:00:00"
score: 65.0
tags: ["paper", "banking-fiscal-monetary-policy"]
---

# 欧洲央行在国家议会：话语映射及其驱动因素

> **英文原标题**：The ECB in national parliaments: mapping discourse and its drivers

[查看原文](https://www.ecb.europa.eu//pub/pdf/scpwps/ecb.wp3316~964dc1dc2a.en.pdf)

## 一句话结论

> 论文构建PLEN-ECB议会演讲数据集，用LLM标注主题并实证分析欧元区各国议会何时、如何及为何提及欧洲央行，发现话语受政治意识形态、危机事件与宏观经济金融状况驱动。

## 论文信息

- **作者**：-
- **来源**：ECB Working Papers
- **发布时间**：2026-12-08
- **相关度评分**：65.0
- **DOI**：-

## 相关性评分

- **商业银行**：1.0/10
- **货币政策**：6.5/10（最高匹配）
- **财政政策**：1.0/10

<details open>
<summary><strong>中文摘要</strong></summary>

欧洲央行在欧元区各国议会的讨论中何时、何地以及以何种背景被提及？政治和经济因素如何塑造这一话语？本文基于一个新颖的议会演讲数据集PLEN-ECB，首次对这些问题进行了系统分析，该数据集捕捉了各国议会全体会议中对欧洲央行的提及。我们记录了欧洲央行显著性的跨国差异，以及危机期间和欧洲央行政策干预期间关注度的激增。利用大语言模型（LLM）标注，我们识别了欧洲央行话语的核心主题，揭示了对话集中于危机相关问题及欧洲央行政策工具的倾向。实证分析表明，话语因政治意识形态而异：民粹主义政党除其他内容外，更频繁地提及欧洲央行的货币政策，而左翼政党则更强调失业和工资等问题。与此同时，话语也回应宏观经济和金融状况。这些发现首次揭示了国家议员如何以及何时提及欧洲央行，展现了一种由政治意识形态、危机事件和经济发展驱动的话语。

</details>

<details>
<summary><strong>英文摘要</strong></summary>

When, where and in what context is the ECB discussed in national parliaments of the euro area? How do political and economic factors shape this discourse? This paper offers the first systematic analysis of these questions, drawing on a novel dataset of parliamentary speeches, PLEN-ECB, which captures mentions of the ECB in national parliament plenaries. We document cross-country variation in ECB salience and spikes in attention to the ECB during crises and ECB policy interventions. Using LLM annotation, we identify the key themes of ECB discourse, revealing a focus on crisis-related issues and ECB policy tools. Empirical analysis reveals that discourse differs by political ideology: populist parties refer, inter alia, more frequently to the ECB’s monetary policy, and left-leaning parties place greater emphasis on unemployment and wages, among others. At the same time, discourse responds to macroeconomic and financial conditions. These findings illuminate, for the first time, how and when national parliamentarians mention the ECB, revealing a discourse driven by political ideology, crisis episodes and economic developments.

</details>

## 深度解读

> 分析依据：**全文深读**

### 核心结论

本文首次系统分析欧洲央行（ECB）在欧元区国家议会中的讨论情况。作者构建了包含18个国家议会、超过16000篇提及ECB的全体会议演讲的新数据集PLEN-ECB，时间覆盖2009-2022年。研究使用多语言词典识别ECB提及，并利用GPT-4o大语言模型对演讲进行多标签分类，标注15个与ECB相关的概念（如利率、资产购买、通胀、失业等）。实证分析采用分数逻辑回归模型，分别考察政治因素（民粹主义、左右意识形态、执政地位）和宏观经济金融条件对演讲主题的影响。研究发现：议会关注度呈事件驱动特征，在危机和重大政策公告期间显著上升；主题聚焦于危机相关议题和货币政策工具；话语因意识形态而异——民粹主义政党更常提及ECB政策工具，左翼政党更强调失业和工资；同时，话语也响应宏观经济金融状况，如通胀偏离目标、主权债券利差和货币政策冲击。

### 主要创新

- 构建了首个跨国家的ECB相关议会演讲数据集PLEN-ECB，覆盖18个欧元区国家议会，包含16035篇提及ECB的演讲。
- 首次系统性地将大语言模型（GPT-4o）应用于多语言议会演讲的多标签主题分类，标注15个ECB相关概念，并进行了严格的人工验证。
- 将国家议会对ECB的讨论纳入研究视野，弥补了现有文献主要关注欧洲议会或单一国家案例的不足。
- 同时考察政治意识形态（民粹主义、左右立场）和宏观经济金融条件对ECB话语主题的驱动作用，揭示了话语的双重驱动机制。
- 提供了ECB话语在国家和时间维度上的显著异质性证据，表明ECB面临多个不同的政治受众。

### 研究方法

研究首先从ParlaMint、ParlEE和SpeakGer三个语料库中整合18个欧元区国家议会的演讲记录，使用多语言词典筛选出提及ECB的演讲，并提取上下文窗口。然后，采用监督式大语言模型（GPT-4o）进行多标签分类，对每篇演讲标注15个ECB相关概念（如关键利率、资产购买、通胀、失业等），温度设为0以保证确定性。标注方案通过词频分析和BERTopic主题建模迭代开发，并经过人工验证（200篇演讲由两位专家独立编码，LLM与人类编码者的一致性达到95%，AC1为0.94）。实证策略上，将演讲聚合到政党-年层面，计算提及特定概念的演讲比例，使用分数逻辑回归模型分别估计政治因素（民粹主义、左右立场、执政地位）和宏观经济金融变量（通胀偏离、主权利差、货币政策冲击等）对主题比例的影响，并报告平均边际效应。

### 关键结果

议会关注度呈事件驱动特征：ECB相关演讲比例在主权债务危机期间达到峰值（2012年第三季度），在2015年第一季度扩大资产购买计划时再次达到峰值，在2020年第一季度新冠疫情和2022年通胀飙升期间急剧上升。；ECB相关演讲在国家和时间维度上分布不均：绝对数量上爱尔兰和荷兰最多，相对比例上西班牙最高；演讲覆盖整个意识形态光谱，但64.3%的演讲来自右翼政党。；主题内容以危机相关议题为主：政府债务和制度性问题在主权债务危机期间尤为突出；非危机时期则聚焦于利率和信贷条件等货币政策工具。；政治意识形态系统性地影响话语：民粹主义政党更频繁提及ECB政策工具和政府债务；左翼政党更常提及失业和工资等劳动力市场主题；右翼政党更关注非常规货币政策。；话语响应宏观经济金融条件：国家通胀偏离ECB 2%目标越大，提及通胀和利率越频繁；主权债券利差扩大与更多讨论资产购买相关；货币政策冲击与更多提及通胀和更少提及失业相关。

### 技术栈

- 多语言词典方法（用于识别ECB提及）
- GPT-4o大语言模型（通过Chat Completions API进行多标签分类）
- BERTopic（用于初始主题建模，但最终未采用）
- 分数逻辑回归模型（fractional logit models）
- 平均边际效应（average marginal effects）
- Krippendorff's alpha和Gwet's AC1（用于标注一致性评估）
- 模糊匹配技术（用于政党名称匹配）

### 方法优势

- 数据创新性强：构建了首个跨国家、多语言的ECB相关议会演讲数据集，覆盖18个国家、16035篇演讲，时间跨度2009-2022年，涵盖多次危机。
- 方法严谨：采用大语言模型进行多标签分类，并进行了全面验证（与人类编码者一致性高、跨运行稳定、跨模型稳健），标注质量可靠。
- 分析框架清晰：分别估计政治因素和经济因素对主题比例的影响，并加入适当的固定效应，避免混淆。
- 发现具有政策意义：揭示了ECB在不同国家议会中面临不同的政治受众和话语框架，对央行沟通和合法性理解有重要启示。
- 写作规范：论文结构清晰，非技术摘要和引言部分对研究背景和贡献阐述充分。

### 主要局限

- 数据覆盖不完整：2009年之前和2022年之后覆盖稀疏，卢森堡和爱沙尼亚被排除，保加利亚和克罗地亚未纳入，可能影响结论的外部有效性。
- 仅分析全体会议演讲，未涵盖委员会会议等其他可能提及ECB的场合，可能低估ECB在议会中的总关注度。
- 回归分析仅针对政党-年层面中讨论ECB的样本，无法识别政治经济因素对是否讨论ECB的广泛边际影响。
- 部分概念（如工资、信贷、经济增长、金融稳定）的标注一致性较低，可能影响这些主题的估计精度。
- 研究为观察性分析，系数应解释为关联而非因果效应，尽管使用了固定效应，仍可能存在遗漏变量问题。

### 与当前研究方向的关联

本文与研究关键词高度相关。它直接关注中央银行政策工具（利率、资产购买、量化宽松）、通胀与利率、公共债务（政府债务）、财政与货币政策协调（ECB与财政政策互动）、金融稳定（金融稳定概念）、信用周期（信贷条件）等。此外，论文还涉及宏观审慎政策（银行监管与联盟）和金融中介（银行信贷）。方法上使用大语言模型进行文本分析，属于前沿的文本即数据方法，与关键词中的学术研究跟踪方向一致。

---

_知识库更新时间：2026-12-09T11:57:40.485581_

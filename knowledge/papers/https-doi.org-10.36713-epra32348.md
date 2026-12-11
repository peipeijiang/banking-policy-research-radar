---
title: "将机器学习预警系统与数字化催收工作流整合到新兴市场的不良贷款回收中"
paper_id: "https://doi.org/10.36713/epra32348"
source: "openalex"
published: "2026-12-09T00:00:00"
score: 85.0
tags: ["paper", "banking-fiscal-monetary-policy", "Financial Distress and Bankruptcy Prediction", "Banking Sector Performance and Management", "Banking stability, regulation, efficiency"]
---

# 将机器学习预警系统与数字化催收工作流整合到新兴市场的不良贷款回收中

> **英文原标题**：INTEGRATING MACHINE LEARNING EARLY WARNING SYSTEMS AND DIGITAL COLLECTION WORKFLOWS INTO NON-PERFORMING LOAN RECOVERY IN EMERGING MARKETS

[查看原文](https://doi.org/10.36713/epra32348)

## 一句话结论

> 论文利用乌兹别克斯坦商业银行2024–2026年监管数据，设计融合行为交易数据、可解释AI违约评分与自动化多渠道催收的五阶段预测回收流程，发现大型稳健银行NPL率1.5%–3.8%而激进数字零售银行达9.0%–13.4%，并展示如何压缩30天逾期向90天NPL的滚动率。

## 论文信息

- **作者**：Urokov Jurabek Tuymurodovich
- **来源**：EPRA International Journal of Economics Business and Management Studies
- **发布时间**：2026-12-09
- **相关度评分**：85.0
- **DOI**：[https://doi.org/10.36713/epra32348](https://doi.org/10.36713/epra32348)

## 相关性评分

- **商业银行**：8.5/10（最高匹配）
- **货币政策**：1.0/10
- **财政政策**：0.5/10

<details open>
<summary><strong>中文摘要</strong></summary>

新兴市场零售和小型企业贷款的快速数字化，改变了信贷组合扩张的速度——也改变了逾期迁移为不良贷款（NPL）的速度。本文利用乌兹别克斯坦商业银行部门2024—2026年的跨行监管数据，并结合国际实证基准，考察机器学习（ML）预警系统（EWS）和自动化数字催收工作流如何提升不良贷款的预防与回收效率。2026年10月的实证证据揭示出明显的分化格局：风险治理严谨的大型综合性银行将不良贷款率维持在1.5%至3.8%之间（其中JSC Aloqabank截至2026年9月为3.8%），而积极扩张无担保零售业务的数字优先型贷款机构不良贷款率则高达9.0%（Anor Bank）至13.4%（TBC Bank）。本研究设计了一套五阶段预测性回收流程，整合行为交易遥测数据、可解释人工智能（XAI）违约评分、自动化全渠道柔性催收以及动态治愈率优化，展示了银行如何压缩从30天逾期进入90天不良贷款状态的滚动率。

</details>

<details>
<summary><strong>英文摘要</strong></summary>

Rapid digitalization of retail and small-business lending in emerging markets has transformed the speed at which credit portfolios expand—and the velocity at which delinquency migrates into non-performing loans (NPLs). Using cross-bank supervisory data from Uzbekistan's commercial banking sector as of 2024–2026 alongside international empirical benchmarks, this paper investigates how machine learning (ML) early warning systems (EWS) and automated digital collection workflows improve NPL prevention and recovery efficiency. Empirical evidence from October 2026 reveals a stark bifurcation: while large universal banks with disciplined risk governance maintain NPL ratios between 1.5% and 3.8% (including JSC Aloqabank at 3.8% as of September 2026), digital-first lenders with aggressive unsecured retail expansion exhibit NPL ratios of 9.0% (Anor Bank) to 13.4% (TBC Bank). The study designs a five-stage predictive recovery pipeline integrating behavioral transaction telemetry, explainable artificial intelligence (XAI) default scoring, automated omnichannel soft collection, and dynamic cure-rate optimization, demonstrating how banks can compress roll rates from 30-day delinquency into 90-day NPL status.

</details>

## 深度解读

> 分析依据：**全文深读**

### 核心结论

本文研究新兴市场（以乌兹别克斯坦商业银行为例）零售和小企业贷款快速数字化背景下，机器学习预警系统（EWS）与自动化数字催收工作流如何改善不良贷款（NPL）预防与回收效率。研究使用2024—2026年乌兹别克斯坦商业银行监管数据及国际实证基准，发现大型综合银行NPL率维持在1.5%—3.8%（如JSC Aloqabank为3.8%），而激进扩张无担保零售贷款的数字化银行NPL率高达9.0%（Anor Bank）至13.4%（TBC Bank）。论文设计了一个五阶段预测性回收流程，整合行为交易遥测、可解释AI违约评分、自动化全渠道软催收和动态治愈率优化，并采用马尔可夫链逾期滚动率模型说明早期干预如何压缩从30天逾期向90天NPL的迁移。结论认为，在90天NPL阈值前预防逾期迁移在经济上远优于违约后强制执行，并提出将XAI预警系统嵌入核心银行架构、全面整合征信数据、自动化全渠道软催收与自助重组、建立数字催收治理与模型验证标准等建议。

### 主要创新

- 将机器学习预警系统与数字化催收工作流整合为一个面向新兴市场的五阶段预测性回收管道，覆盖从逾期前15天到90天以上NPL的完整生命周期。
- 基于乌兹别克斯坦2026年9—10月CBU跨银行监管数据，按业务模式将36家商业银行划分为三个NPL风险层级，并识别各 archetype 的回收瓶颈。
- 构建结合支付清算枢纽（Click/Paynet）交易遥测、Kartoteka-2支付队列、征信查询和BNPL债务叠加信号的EWS特征分类与触发阈值体系。
- 采用马尔可夫链逾期滚动率转移模型，从数学上说明早期阶段治愈率提升对90+ DPD NPL流入的乘数式压缩效应。
- 将XAI（SHAP/LIME）可解释性要求与CBU第2696号监管分类、IFRS 9阶段2触发以及EBA NPE管理指南相衔接，提出可审计的算法催收治理框架。

### 研究方法

论文采用比较实证与系统架构相结合的方法，包含三个分析组件：（1）利用CBU 2026年9—10月NPL披露数据对乌兹别克斯坦商业银行部门进行横截面实证分层；（2）基于2025年IMF—世界银行FSAP诊断支付遥测和征信数据缺口；（3）按照CBU第2696号监管阈值校准ML预警系统与数字催收工作流的架构建模。为量化早期数字干预对NPL流入的影响，研究使用五桶马尔可夫链逾期滚动率转移模型：当前（0 DPD）、早期逾期桶1（1—30 DPD）、NPL前桶2（31—60 DPD）、临界NPL前桶3（61—90 DPD）和不良状态（90+ DPD），NPL流入率为各阶段滚动概率的连乘积。此外，以JSC Aloqabank作为参考案例，分析其作为Click和Paynet清算结算枢纽所拥有的实时交易数据流如何合法整合进行为预警特征。

### 关键结果

2026年10月乌兹别克斯坦全系统NPL率为3.8%，但银行间分化显著：Hamkorbank 1.5%、Ipak Yuli Bank 1.7%、Invest Finance Bank 2.3%、Kapitalbank 2.8%、Uzpromstroybank 3.0%、Ipoteka Bank 3.3%、JSC Aloqabank 3.8%（截至2026年9月1日）、Asakabank 4.1%、Khalk Bank 4.1%、Business Development Bank 5.8%、AVO Bank 6.9%、Anor Bank 9.0%、Microcreditbank 11.4%、TBC Bank 13.4%、Poytaxt Bank 13.8%、Madad Invest Bank 43.4%。；银行业分为三个风险层级：第一层低NPL（<3.0%）为多元化私人综合银行；第二层中等NPL（3.0%—4.5%）为转型中的国有和外资综合银行；第三层高NPL（>5.5%）包括政策性贷款机构和快速增长的数字零售银行。；数字化零售银行的高NPL（9.0%—13.4%）与私人综合银行低NPL（1.5%—2.8%）形成鲜明对比，表明自动化授信无法弥补征信可见性不足（如未记录的BNPL债务）和被动催收流程。；由于NPL流入率是各阶段滚动概率的连乘积，即使1—30 DPD和31—60 DPD阶段治愈率仅温和提升，也能通过乘数效应显著降低90+ DPD NPL流入并大幅降低下游法律执行成本。；2026年估计信用损失年度上升34%至UZS 24.9万亿，进一步说明在90天NPL阈值前预防逾期迁移的经济优越性。

### 技术栈

- 机器学习预警系统（EWS）
- 可解释人工智能（XAI），包括SHAP和LIME
- 梯度提升与集成机器学习模型
- 马尔可夫链逾期滚动率转移模型
- 行为交易遥测与支付流分析
- 倾向还款（Propensity-to-Pay, PtP）评分路由
- 全渠道自动化软催收（App、Telegram、IVR、自动扣款重试）
- 数字自助重组与自动化公证文书准备
- 信用 bureau 查询与DSTI（债务服务收入比）监测
- IFRS 9阶段2分类触发与PD/LGD建模

### 方法优势

- 使用乌兹别克斯坦2026年最新跨银行监管数据，提供了新兴市场银行NPL分化的及时实证证据。
- 将预测性分析与催收运营流程紧密结合，提出从预警到回收的五阶段可操作蓝图，具有较强的实践导向。
- 马尔可夫链滚动率模型清晰揭示了早期治愈率提升的乘数效应，为优先投资早期干预提供了理论依据。
- 将XAI可解释性、CBU监管分类、IFRS 9和EBA指南相衔接，兼顾算法效能与监管合规、消费者保护。
- 以JSC Aloqabank的支付清算枢纽地位为案例，具体说明了交易遥测数据在预警中的独特价值。

### 主要局限

- 研究主要基于横截面监管数据和架构设计，未提供ML模型的实际训练、回测或样本外预测性能指标（如AUC-ROC的具体数值）。
- 马尔可夫链滚动率模型为概念性框架，论文未报告各阶段滚动概率和治愈率的实际估计值或校准结果。
- 五阶段数字催收工作流的效果（如治愈率>70%、保留>95%按时还款）以目标KPI形式提出，缺乏实施后的因果效应评估。
- 样本集中于乌兹别克斯坦一国，向其他新兴市场的推广需考虑监管、数据基础设施和消费者行为的差异。
- 对BNPL未报告、DSTI低估等数据缺口的讨论依赖IMF FSAP定性判断，未量化其对EWS预测准确性的影响。

### 与当前研究方向的关联

论文与研究关键词高度相关。其核心主题是银行信贷与风险承担，直接分析商业银行NPL率的跨银行分化及其与业务模式（零售数字化扩张、政策性贷款、综合银行）的关系。论文强调宏观审慎与风险导向监管（CBU第2696号、IMF FSAP的Pillar II建议、EBA NPE指南），涉及金融稳定与信用周期（逾期滚动率、信用损失上升34%至UZS 24.9万亿）。机器学习预警系统和XAI评分属于金融中介与信用风险管理的技术前沿。论文还讨论BNPL和MFO债务叠加对DSTI和征信可见性的影响，与金融中介和消费者信贷监管相关。财政政策与货币政策、利率通胀、量化宽松、公共债务等关键词在论文中未直接涉及，但NPL周期与信用周期、金融稳定的关联使其对宏观审慎政策研究具有参考价值。

---

_知识库更新时间：2026-12-11T15:43:39.429902_

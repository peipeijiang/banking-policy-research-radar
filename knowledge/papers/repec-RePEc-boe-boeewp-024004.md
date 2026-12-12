---
title: "HANK模型下的全局确定性"
paper_id: "repec:RePEc:boe:boeewp:024004"
source: "bank_of_england"
published: "2026-12-11T00:00:00"
score: 90.0
tags: ["paper", "banking-fiscal-monetary-policy"]
---

# HANK模型下的全局确定性

> **英文原标题**：Global determinacy according to HANK

[查看原文](https://ideas.repec.org/p/boe/boeewp/024004.html)

## 一句话结论

> 论文在具有有效下限约束的HANK模型中研究局部与全局确定性，发现标准模型存在全局不确定性问题，并分析被动货币政策、有限资产市场参与及收益率曲线控制对恢复全局确定性的作用。

## 论文信息

- **作者**：David Murakami, Ivan Shchapov, Yifan Zhang
- **来源**：Bank of England Staff Working Paper series
- **发布时间**：2026-12-11
- **相关度评分**：90.0
- **DOI**：-

## 相关性评分

- **商业银行**：1.0/10
- **货币政策**：9.0/10（最高匹配）
- **财政政策**：0.5/10

<details open>
<summary><strong>中文摘要</strong></summary>

一个满足Blanchard-Kahn条件的分段线性理性预期模型被视为局部确定。如果该模型还具有唯一的最小状态变量（MSV）解，我们将其称为“全局确定”。受有效下限（ELB）约束的经典新凯恩斯模型通常不具有唯一的MSV解，除非货币政策是被动的；反之则违反局部确定性。这一全局不确定性问题源于在ELB处内生变量的预期与其当前实现之间的强反馈循环。该问题扩展至标准的可处理异质性主体新凯恩斯（HANK）模型。然而，我们表明，在经验上合理的校准下，当“总需求逻辑倒置”适用时，在被动货币政策且资产市场参与足够有限的条件下，全局确定性得以恢复——这进一步放大了HANK模型中的“第22条军规问题”。一个稳健的实际利率规则虽然在主动政策下无论需求结构如何都能实现局部确定性，但在这些校准下也无法实现全局确定性：一旦ELB约束生效，一个自我实现的流动性陷阱解与预期均衡在标准的总需求逻辑倒置下同样共存。分段债券市场下的收益率曲线控制通过在ELB处保持通胀反馈机制运作，能够在主动政策下恢复全局确定性。

</details>

<details>
<summary><strong>英文摘要</strong></summary>

A piecewise-linear rational expectations model that satisfies the Blanchard-Kahn conditions is deemed as locally determinate. If this model also possesses a unique minimum state variable (MSV) solution, we term it as ‘globally determinate’. The canonical New Keynesian model subject to the effective lower bound (ELB) constraint does not generally possess a unique MSV solution unless monetary policy is passive; conversely violating local determinacy. This global indeterminacy problem stems from a strong feedback loop between expectations of endogenous variables and their current realisations at the ELB. This problem extends to standard tractable heterogenous-agents New Keynesian (HANK) model. However, we show that, at empirically plausible calibrations, global determinacy is restored under passive monetary policy and sufficiently limited asset market participation when ‘inverted aggregate demand logic’ applies – further amplifying the ‘Catch-22 problem’ in HANK models. A robust real rate rule, while delivering local determinacy with active policy irrespective of the demand structure, also fails global determinacy at those calibrations: once the ELB binds, a self‑fulfilling liquidity trap solution coexists with the intended equilibrium under standard inverted aggregate demand alike. Yield curve control under segmented bond markets, by keeping an inflation feedback operative at the ELB, can restore global determinacy with active policy.

</details>

## 深度解读

> 分析依据：**全文深读**

### 核心结论

本文研究在有效下限（ELB）约束下，可处理的异质性代理人新凯恩斯（HANK）模型是否具有全局确定性，即同时满足局部确定性（Blanchard-Kahn条件）和最小状态变量（MSV）解的存在唯一性。作者采用分段线性理性预期模型和Gourieroux-Laffont-Monfort全局可逆性定理，分析了标准泰勒规则、稳健实际利率规则和收益率曲线控制三种政策框架。研究发现，在经验合理的校准下，标准总需求HANK模型无法实现全局确定性；而在倒置总需求逻辑（IADL）下，被动货币政策可在有限资产市场参与下恢复全局确定性。稳健实际利率规则在ELB处失效，无法保证全局确定性。收益率曲线控制在债券市场分割下可恢复全局确定性。

### 主要创新

- 将全局确定性概念扩展到可处理的HANK模型，揭示了家庭异质性无法消除ELB处的MSV解非唯一性问题。
- 发现IADL在经验合理校准下可恢复全局确定性，但要求被动货币政策，进一步放大了HANK模型中的Catch-22问题。
- 证明稳健实际利率规则在ELB处失去唯一性保证，无论总需求结构如何，在经验合理校准下均无法实现全局确定性。
- 提出在债券市场分割下，收益率曲线控制可通过在ELB处保持通胀反馈来恢复全局确定性，无需依赖IADL。
- 刻画了收益率曲线控制下唯一MSV解所需的通胀响应阈值，即YCC版的泰勒原理。

### 研究方法

论文构建了一个可处理的分段线性理性预期HANK模型，包含动态IS方程和新凯恩斯菲利普斯曲线，并引入有效下限约束。需求冲击服从两状态马尔可夫过程。作者采用Murakami-Shchapov-Zhang（2026）的固定点方法，结合Gourieroux-Laffont-Monfort（1980）的全局可逆性定理，通过检验各 regime 行列式的符号一致性来判断MSV解的存在唯一性。局部确定性通过Blanchard-Kahn条件（特征值分析）判断。论文还通过数值模拟绘制全局确定性区域图，并比较不同校准（HANK-C和HANK-P）下的结果。

### 关键结果

在标准总需求HANK模型（HANK-C和HANK-P）中，即使满足局部确定性，约束 regime 的系数Λ0大于1，导致ELB处MSV解非唯一或不存在，无法实现全局确定性。；在IADL（λχ>1，δ<1，σ̂<0）下，被动货币政策（φ<1）可在经验合理校准下实现全局确定性，但HANK-C校准被排除，HANK-P校准仍失败。；稳健实际利率规则在无约束 regime 下满足φ>1即可保证局部确定性，但在ELB处，自洽条件变为φπ_T≤E_tπ_{t+1}，导致自实现流动性陷阱与预期均衡共存，或MSV解不存在。；在IADL下，稳健实际利率规则实现唯一MSV解需φ<p，这与Blanchard-Kahn条件矛盾，因此无法实现全局确定性。；收益率曲线控制在债券市场分割下，通过保持长端利率对通胀的响应，可在主动货币政策下恢复全局确定性，所需条件为长端名义利率对通胀的响应超过一定阈值（按分割程度缩放后大于1）。

### 技术栈

- 分段线性理性预期模型
- Gourieroux-Laffont-Monfort（1980）全局可逆性定理
- Blanchard-Kahn条件（特征值分析）
- 固定点方法（Murakami, Shchapov, and Zhang, 2026）
- 两状态马尔可夫链
- Schur-Cohn条件
- 数值模拟与区域绘图

### 方法优势

- 将全局确定性分析从RANK模型扩展到HANK模型，填补了文献空白。
- 严格区分局部确定性与全局确定性，并给出MSV解存在唯一性的必要充分条件。
- 系统比较了泰勒规则、稳健实际利率规则和收益率曲线控制三种政策框架，政策含义明确。
- 揭示了HANK模型中Catch-22问题在ELB处的加剧，对政策分析模型的选择具有警示意义。
- 理论推导严谨，结合数值模拟直观展示全局确定性区域。

### 主要局限

- 模型为可处理HANK设定，可能无法完全捕捉更丰富异质性的影响。
- 需求冲击设定为两状态马尔可夫过程，可能限制结论的一般性。
- 部分分析假设吸收态（q=1）以简化推导，一般(p,q)下的解析结果有限。
- 收益率曲线控制的实现依赖于债券市场分割的特定结构，现实中的分割程度难以精确校准。
- 论文未提供实证数据检验，主要基于理论模型和数值模拟。

### 与当前研究方向的关联

论文与货币政策、利率与通胀、中央银行政策工具、金融稳定等关键词高度相关。具体而言，论文分析了有效下限约束下的货币政策规则设计（泰勒规则、稳健实际利率规则、收益率曲线控制），探讨了家庭异质性（HANK）对均衡确定性的影响，涉及利率与通胀的动态关系，以及非常规货币政策工具（收益率曲线控制）在债券市场分割下的作用。此外，论文关于全局确定性的讨论对金融稳定和货币政策框架设计具有政策含义，但未直接涉及银行信贷、风险承担、资本和流动性监管、财政政策或公共债务等关键词。

<details>
<summary><strong>发现与关联证据</strong></summary>

- **provider**：IDEAS/RePEc
- **series_url**：https://ideas.repec.org/s/boe/boeewp.html
- **free_download**：True
- **date_precision**：day

</details>

---

_知识库更新时间：2026-12-12T15:04:04.957975_

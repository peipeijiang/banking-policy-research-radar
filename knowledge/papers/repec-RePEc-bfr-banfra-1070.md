---
title: "利率调查中的信息（与缺失的信息）"
paper_id: "repec:RePEc:bfr:banfra:1070"
source: "banque_de_france"
published: "2026-01-01T00:00:00"
score: 75.0
tags: ["paper", "banking-fiscal-monetary-policy"]
---

# 利率调查中的信息（与缺失的信息）

> **英文原标题**：Information in (and not in) interest rate surveys

[查看原文](https://ideas.repec.org/p/bfr/banfra/1070.html)

## 一句话结论

> 论文构建收益率与调查预期的联合影子利率期限结构模型，正式检验调查参与者对政策利率反应和因子演化的偏误，发现短期限以政策利率反应偏误为主、长期限以持续预测误差为主，导致调查隐含的10年期期限溢价平均比债券价格隐含值低1.2个百分点，并影响利率预测。

## 论文信息

- **作者**：Laura Coroneo, Adam Golinski
- **来源**：Working papers
- **发布时间**：2026-01-01
- **相关度评分**：75.0
- **DOI**：-

## 相关性评分

- **商业银行**：0.0/10
- **货币政策**：7.5/10（最高匹配）
- **财政政策**：0.0/10

<details open>
<summary><strong>中文摘要</strong></summary>

中央银行和投资者通常将长期利率分解为预期政策利率和期限溢价，使用债券价格或调查来确定预期。我们发现这两种方法测量的是不同的对象。我们构建了一个收益率与调查的联合影子利率期限结构模型，其中调查参与者可能同时误判政策利率对收益率曲线因子的响应方式以及这些因子本身的演变方式。利用1987年至2024年的美国数据，我们正式检验了这两种偏差，并找到了两者均存在的证据：对政策利率响应方式的误判在短期限占主导地位，而持续性预测误差则在长期限占主导。因此，调查隐含的10年期期限溢价平均比债券价格推断的期限溢价低1.2个百分点，这对于解读长期利率的变动具有重要含义。因此，调查对于识别投资者所需的风险补偿至关重要，但将调查预期强加于历史动态会恶化利率预测。

</details>

<details>
<summary><strong>英文摘要</strong></summary>

Central banks and investors routinely decompose long-term interest rates into expected policy rates and term premia, using either bond prices or surveys to pin down expectations. We show that the two approaches measure different objects. We develop a joint shadow rate term structure model for yields and surveys in which survey participants may misperceive both how the policy rate responds to yield-curve factors and how those factors evolve. Using U.S. data from 1987 to 2024, we formally test for these two biases and find evidence of both: misperceptions of the policy rate’s response dominate at short maturities, and persistent forecast errors at long maturities. As a result, survey-implied 10-year term premia are on average 1.2 percentage points lower than those inferred from bond prices, with important implications for interpreting movements in long-term interest rates. Surveys are therefore essential to identify the risk compensation investors require, but imposing survey expectations on historical dynamics worsens interest rate forecasts.

</details>

## 深度解读

> 分析依据：**全文深读**

### 核心结论

论文研究长期利率分解中基于债券价格与基于调查两种方法所度量的对象差异。作者构建了一个联合影子利率期限结构模型，同时使用美国国债收益率和Blue Chip Financial Forecasts调查数据（1987-2024），允许调查参与者对政策利率反应函数和状态变量动态存在系统性误判。模型包含风险中性、客观和主观三种概率测度，并处理零利率下限。实证检验拒绝反应函数相等和动态相等的假设：短期期限上反应函数误判占主导，长期期限上持续预测误差占主导。结果是调查隐含的10年期期限溢价平均比债券价格推断的低1.2个百分点，有时超过2个百分点。调查对于识别投资者感知的风险补偿是必要的，但将调查预期强加于历史动态会恶化利率预测。

### 主要创新

- 构建了联合影子利率期限结构模型，同时纳入收益率和任意期限的调查预期，并允许主观与客观政策反应函数分离以及三种概率测度（风险中性、客观、主观）并存。
- 推导了影子利率模型下调查预期的闭式近似，该近似同时考虑定价函数的非线性和未来状态变量的不确定性，并验证了近似精度（平均绝对误差低于0.5个基点，最大误差2.3个基点）。
- 正式检验了反应函数相等、动态相等以及短期利率长期均值相等三个假设，发现前两个假设被数据拒绝，第三个假设虽未被似然比检验正式拒绝但其他模型验证不支持。
- 区分了“物理”期限溢价与“主观”（调查）期限溢价，并量化了两者差异（10年期平均121个基点），揭示了调查预期在识别风险补偿与预测利率方面的不同作用。

### 研究方法

论文采用影子利率期限结构模型，假设状态变量在风险中性测度下服从高斯VAR(1)，短期利率为影子利率与下限的最大值。调查预期由主观动态和主观政策反应函数生成，并利用Wu and Xia (2016)的近似方法推导调查预期的闭式表达式。模型通过最大似然法估计，使用1987年12月至2024年12月的月度美国零息收益率（3个月、6个月、1年、2年、5年、7年、10年）和Blue Chip Financial Forecasts对3个月、6个月、1年、2年、5年、10年收益率在3、6、9、12个月后的共识预测（共24个调查预测）。通过嵌套模型比较和似然比检验评估不同限制条件。

### 关键结果

反应函数相等假设和动态相等假设均被数据拒绝：调查参与者在短期期限上存在政策反应函数误判，在长期期限上存在持续的概率预测误差。；调查隐含的10年期期限溢价平均比债券价格推断的低1.2个百分点（121个基点），有时差距超过200个基点。；在2008年11月，物理分解下期限溢价占10年期收益率下降的74%，而主观分解下仅占42%。；调查预期不能帮助识别利率的物理动态；只有允许反应函数误差和概率预测误差，才能得到与观测利率一致的动态和反应函数。；调查对于识别投资者感知的风险补偿是必要的，但将调查预期强加于历史动态会恶化利率预测。

### 技术栈

- 影子利率期限结构模型（Shadow Rate Term Structure Model）
- 高斯VAR(1)状态变量动态
- 风险中性、客观和主观三种概率测度
- Wu and Xia (2016) 影子利率近似方法
- 闭式近似（考虑非线性定价函数和状态不确定性）
- 最大似然估计（Maximum Likelihood）
- 似然比检验（Likelihood Ratio Test）
- 赤池信息准则（AIC）
- 蒙特卡洛模拟（用于验证近似精度，50,000次抽样）

### 方法优势

- 模型框架灵活，允许主观与客观反应函数和动态分离，并嵌套多个现有文献中的设定，便于正式检验。
- 同时使用收益率和调查数据，涵盖零利率下限时期，增强了估计的稳健性。
- 推导了调查预期的闭式近似，计算可行且精度高（误差远小于调查拟合误差）。
- 实证结果具有明确的政策含义：区分了测量风险补偿与预测利率的不同目的，并指出调查在识别主观期限溢价中的不可替代性。
- 对多个竞争性假设进行了系统检验，并提供了丰富的稳健性分析（如样本外预测、长期均值限制等）。

### 主要局限

- 模型假设调查预期与收益率由同一组状态变量张成，未考虑未张成的风险因子，尽管附录中的张成检验未发现证据，但这一假设仍可能限制一般性。
- 调查数据为共识预测（均值），在零利率下限附近，未来利率分布偏斜，均值、中位数和众数可能不一致，模型通过测量误差吸收这些差异，但可能引入噪声。
- 样本仅覆盖美国数据，结论对其他国家的适用性需要进一步验证。
- 模型依赖于Wu and Xia (2016)的近似方法，尽管精度较高，但并非精确解。
- 长期均值相等限制（Case 5）虽未被似然比检验正式拒绝，但其他模型验证表明其不合理，说明单一检验可能不足以识别限制。

### 与当前研究方向的关联

论文与利率与通胀、中央银行政策工具、量化宽松等关键词高度相关。它研究了长期利率分解中预期与期限溢价的信息含量，涉及货币政策反应函数和零利率下限，对理解量化宽松等政策对长期利率的影响具有直接意义。同时，论文关于调查预期偏差的发现对金融中介和投资者风险感知的度量也有启示，但未直接涉及银行信贷、资本监管或财政政策等关键词。

<details>
<summary><strong>发现与关联证据</strong></summary>

- **provider**：IDEAS/RePEc
- **series_url**：https://ideas.repec.org/s/bfr/banfra.html
- **free_download**：True
- **date_precision**：year

</details>

---

_知识库更新时间：2026-12-07T08:54:41.945689_

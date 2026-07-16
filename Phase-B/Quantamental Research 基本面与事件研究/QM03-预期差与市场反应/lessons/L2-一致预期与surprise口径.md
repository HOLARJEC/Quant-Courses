---
course: QM03
lesson: L2
title: 一致预期与 surprise 口径
status: draft
source_validated_at: pending / 待联网核验
---

# L2 一致预期与 surprise 口径

## 0. 学完你必须能做到

- 能说明 consensus、result、surprise 三者的关系，并识别哪个环节的口径选择在影响结论。
- 能区分 analyst consensus 的四个关键维度——时间点、样本集、聚合方法、vendor 差异——并解释任一维度变化如何改变 surprise 的符号或幅度。
- 能把 beat/miss/in-line 写成可复核的公式，而非口头定性判断。
- 能识别 surprise 计算中的口径错配和前视偏差，并将其来源定位到 expected、actual 或 timestamp 三个环节之一。
- 能把所有一致预期和公司结果事实标为 `pending / 待联网核验`。

## 1. 问题引入

先看一个场景。

某公司发布季度财报：GAAP EPS 为 2.10。你在数据终端上看到一致预期 EPS 为 2.05——beat +2.4%，看起来是个正向信号。

但同一时刻，另一个数据源的显示是 2.12。同一份财报，同一套数据终端，surprise 从 +2.4% 翻转为 -0.9%。问题不在数据源出错，而在于这两个数字背后是不同的分析师样本、不同的剔出规则和不同的更新时间。

即使只看同一个数据源，时间的维度也会翻转结论：三个月前的一致预期是 1.90，此后经历了五次上调，公告前的最新一致预期是 2.05。用 1.90 去度量 surprise，得到的是 +10.5%——一个远大于实际刺激强度的数字。

这些差异不是边缘情况。它们直接决定你的 alpha 信号的方向和强度。在进入任何 surprise 分析之前，必须先回答一个问题：你用的"预期"到底是什么——谁给出的、在什么时间点、基于什么样本计算、从哪个数据源获取。

这就是 surprise 口径问题。它是量化基本面研究中信息不透明的最大单一来源。

## 2. 核心概念

**延续上述场景：** 上例中同一份财报对应多个 surprise 值，根源不在于财报本身，而在于 surplus 公式的两个输入——actual 和 expected——各自存在多个可选的测量口径。以下逐层拆解这些口径分歧如何产生，以及每种分歧对 alpha 计算的具体冲击。

### 2.1 surprise 的形式定义：两个输入与三个口径维度

我们需要一个统一的框架来定位 surprise 计算中的不确定性来源。

**问题：** 如何将"业绩超预期"从一个模糊的定性判断转化为可复核的定量计算？更重要的是，这个计算的每一步在哪些点上可能偏离市场实际使用的基准？

先从具体数字入手。假设某季度：
- 公司公告的调整后 EPS：2.10
- 数据源 A 公告前最新一致预期 EPS：2.00

**示例计算：**

```text
surprise = 2.10 - 2.00 = +0.10
surprise_pct = +0.10 / |2.00| = +5.0%
```

**公式：**

```text
surprise = actual_result - expected_result
surprise_pct = (actual_result - expected_result) / abs(expected_result)
```

其中：
- `actual_result`：公司公告的财务结果，必须明确是 GAAP 还是 non-GAAP、是否含一次性项目、币种和单位。
- `expected_result`：特定时点上、特定样本集的一致预期值，必须记录来源 vendor、样本数量、聚合方式（均值/中位数）和时间戳。

**含义与限制：** 该公式是一个会计差值，计算本身没有歧义。歧义不在公式，而在两个输入的定义——actual 的口径和 expected 的口径。公式只能告诉你两个数字的差，不能告诉你市场会如何反应。后者取决于：市场在事件前 pricing 的是哪个指标、surprise 的幅度是否超过已被 price-in 的部分，以及公告中是否同时出现了其他方向相反的信号。

> **核心结论：** surprise 不是客观事实——它是 actual 口径选择和 expected 口径选择共同定义的计算结果。任一维度的口径变动都可能翻转 surprise 的符号和幅度。

> **暂停检查：** 你现在能否说出 surprise 公式中的两个输入各有哪些可能的口径变体？至少各列出两个。若无法完成，继续阅读以下三个小节后再回头自检。

### 2.2 expected_result 的口径分歧

**为什么关心这个：** expected_result 是 surprise 计算的基准。如果你使用的预期值与市场参与者在事件前实际参照的预期值不同，你计算出的 surprise 测量的就不是市场的意外程度，而是你的数据源与市场数据源之间的偏差。这种情况下，surprise 与价格反应之间的统计关系没有意义——你测量的是噪音，不是 alpha。

一致预期（analyst consensus）看似是一个客观数字，但至少存在四个维度上的分歧：

**维度一：数据 vendor 的样本差异。** Bloomberg、Refinitiv、FactSet 各自覆盖的分析师群体不完全重叠。同一只股票的 coverage 差异在小盘股上尤为显著——某家 vendor 可能仅收录 3 位分析师的预测，而另一家收录 8 位，两者的均值可能相去甚远。

**维度二：聚合方法。** 即使样本相同，均值（mean）与中位数（median）对极端预测的敏感度不同。市场中若有一两位分析师的预测显著偏离群体，使用均值口径会让 surprise 向极端值偏移。部分 vendor 还会剔除一定比例的极端值（trimmed mean），进一步改变结果。

**维度三：时间戳。** 一致预期是持续更新的——每次分析师修正预测，consensus 都会变化。公告前三个月的一致预期、公告前一天的一致预期和公告后的一致预期是三个不同的数字。用公告后的 revision 去度量公告时的 surprise，是前视偏差的典型来源。

**维度四：对"市场预期"的定义。** 在某些情况下，市场定价的基准可能不是公开的卖方一致预期，而是买方模型、whisper number 或公司管理层指引。此时，即使精确获取了卖方一致预期，它也不是 price-in 分析的有效基准。

考虑以下预测-纠正练习：

> 你认为"一致预期 EPS 2.05"这句话包含足够的信息来做 surprise 计算吗？先给出你的判断，再继续阅读。

如果回答"是"——这一结论需要修正。2.05 这个数字本身没有携带以下关键元数据：它来自哪个 vendor、基于多少个分析师预测（样本量）、是什么时间的快照、是用均值还是中位数计算的。缺少其中任何一项，你都可能在使用与市场不同的分母。

> **核心结论：** 一致预期不是单一事实——它是特定 vendor、特定样本、特定聚合方式在特定时点上的一个快照。换一组条件，surprise 的方向和幅度都可能翻转。在量化研究中，consensus 必须带四元标注：来源、样本、方法、时间戳。

### 2.3 actual_result 的口径分歧

**为什么关心这个：** 如果你用 GAAP EPS 去减 non-GAAP 一致预期，得到的差值不是 surprise，而是会计标准的分歧。这种口径错配产生的"surprise"在回测中可能表现出统计显著性，但其来源是数据对齐错误而非真实的市场反应——它是系统性偏差，不是 alpha。

公司财报中的"结果"不是一个唯一数值。同一季度，公司可能报告：

| 口径 | 示例值 | 说明 |
|---|---|---|
| GAAP EPS | 1.80 | 含一次性重组费用、资产减值等 |
| Adjusted (non-GAAP) EPS | 2.10 | 剔除管理层认为非经常性的项目 |
| Operating EPS | 2.05 | 仅持续经营部分，不含已终止业务 |

一致预期的分析师通常按 non-GAAP（adjusted）口径预测。如果你使用 GAAP EPS 作为 actual，几乎所有公司的实际值都会系统性低于预期——这制造出的"miss"不是信息，是口径错配。

同理，收入（revenue）也存在口径差异：净收入（net revenue）vs. 总收入（gross revenue）、含/不含消费税、合并报表 vs. 分部报表。

> **核心结论：** actual 口径必须与 expected 口径对齐。会计口径的错配产生的差值不是 surprise——它是计算错误，在回测中表现为系统性偏差而非可交易信号。

### 2.4 timestamp 与前视偏差

**为什么关心这个：** 前视偏差（look-ahead bias）是 surprise 研究中最致命的错误类别。它的后果不是略微降低 alpha，而是制造一个现实中无法实现的信号——回测表现出色的策略在实盘中失效，因为实盘中你永远无法在事件发生时刻获取事后数据。

回到时间线：

```text
T-30 日：一致预期 EPS = 1.90  (pending / 待联网核验)
T-1 日： 一致预期 EPS = 2.05  (pending / 待联网核验)
T 日：   公司公告实际 EPS = 2.10  (pending / 待联网核验)
T+1 日： vendor 显示一致预期 EPS = 2.08  (pending / 待联网核验)
```

如果你在回测中用 T+1 日的 2.08 作为预期，surprise = 2.10 - 2.08 = +0.02。但 T 日公告时，市场参与者能看到的是 T-1 日的 2.05，他们经历的 surprise = 2.10 - 2.05 = +0.05。你测量的 +0.02 是公告后分析师下调预期后的数字——它反映了市场对公告信息的消化和修正，而非公告前的预期缺口。

这两种计算方式的差异直接映射到策略设计中：如果你的 alpha 信号来自 surprise > 0，那么用 2.08 做分母会漏掉一部分真实的正面 surprise（+0.05 被压缩为 +0.02），降低信号强度；更糟糕的是，在某些边界情况下它可能完全消灭信号（2.10 vs. 2.08 → 勉强为正，而实际的市场刺激是清晰的 +0.05）。

> **核心结论：** 一致预期的可得时间决定了它能否进入策略的信号集。公告后才可得的预期，即使数值更"准确"（包含了公告后分析师的新信息），也不能用于解释或预测公告时的价格反应——它在实盘中永远不可获取。

> **暂停检查：** 现在能否独立识别一个 surprise 计算中是否存在前视偏差？检查方法：问自己"这个预期值，在事件发生时点上，一个真实的交易者能否获得？"若答案为否，偏差存在。若不确定，回到 §2.4 重新梳理 T-1/T/T+1 时间线。

## 3. 完整示例：不同口径如何产生不同 alpha 信号

以下示例完整展示同一份财报在三种不同的 surprise 口径下，如何产生三个不同方向的 alpha 信号。示例中的所有数值均为合成数据，实际采集前须填入联网核验值。

### 3.1 场景设定

公司 X 于 2025-04-25（T 日）盘后发布 Q1 财报：

**公司公告数据（均为 `pending / 待联网核验`）：**

| 公告项 | 值 | 核验状态 |
|---|---|---|
| GAAP EPS | 1.80 | pending / 待联网核验 |
| Adjusted EPS | 2.10 | pending / 待联网核验 |
| Revenue (net) | 1050M | pending / 待联网核验 |
| Gross Margin | 38.2% | pending / 待联网核验 |
| Q2 Guidance (Revenue) | 1080M–1120M | pending / 待联网核验 |

**一致预期数据（均为 `pending / 待联网核验`）：**

| 指标 | T-1 一致预期 | 样本量 | 来源 |
|---|---|---|---|
| Adjusted EPS | 2.05 | 12 analysts | pending / 待联网核验 |
| Revenue | 1000M | 10 analysts | pending / 待联网核验 |
| Gross Margin | 40.0% | 8 analysts | pending / 待联网核验 |
| Q2 Revenue Guidance | 1050M | 6 analysts | pending / 待联网核验 |

### 3.2 口径 A：只看 EPS（最常用的"超预期"判断）

按 adjusted EPS 口径计算：

```text
surprise_eps = 2.10 - 2.05 = +0.05
surprise_eps_pct = +0.05 / |2.05| = +2.4%
```

**结论：EPS beat。** 如果仅基于此指标构建信号，方向为做多。

### 3.3 口径 B：同时看 EPS 和毛利率

引入毛利率：

```text
surprise_gm = 38.2% - 40.0% = -1.8 pct
```

**结论变为 mixed：收入/EPS beat，但毛利率 miss。** 若市场当前的核心关注点是利润率（例如在通胀环境中），毛利率 miss 的权重可能超过 EPS beat 的权重。此时单一 EPS 信号的方向可能被反转。

### 3.4 口径 C：加入指引修正

如果市场更关注前瞻性信息而非回顾性结果，Q2 指引的参考意义更大：

```text
guidance_midpoint = (1080 + 1120) / 2 = 1100
surprise_guidance = 1100 - 1050 = +50M (+4.8%)
```

此时整体判断为：收入 beat + EPS beat + 毛利率 miss + 指引 beat。信号方向的净效果取决于各维度的相对权重——而权重本身是策略需要校准的参数，不是财报提供的客观事实。

### 3.5 口径分歧对 alpha 的冲击

以上三种口径对应的 signal 方向总结：

| 口径选择 | 使用的指标 | surprise 方向 | 简单策略信号 |
|---|---|---|---|
| A: 仅 EPS | Adjusted EPS | +2.4% beat | 做多 |
| B: EPS + 毛利率 | Adjusted EPS + GM | EPS beat, GM miss | 方向不明确 |
| C: 多维度 | EPS + GM + 指引 | 混合信号 | 需加权判断 |

同一份财报，同一组事实，因口径选择不同，策略可能从清晰的做多信号变为模糊的混合信号。如果回测中你仅使用口径 A 做选股，而实盘中市场实际上在用口径 B 或 C 定价，回测 alpha 在实盘中不会复现。

> **核心结论：** surprise 口径的选择不是在"精确"和"粗糙"之间取舍——它决定你测量的是不是市场实际在反应的那个缺口。

### 3.6 渐隐变式

基于以上示例，改变一个条件：公司公告 Adjusted EPS 仍为 2.10，但 T-1 一致预期为 2.12（而非 2.05），毛利率一致预期为 42.0%（而非 40.0%），其他条件不变。请自行完成以下计算：

1. 口径 A 下 EPS surprise 的方向和幅度。
2. 口径 B 下的综合判断。
3. 与 §3.4 指引信息结合后的口径 C 判断。

<details>
<summary>查看答案</summary>

**答案：**
1. **口径 A：** `surprise_eps = 2.10 - 2.12 = -0.02 (-0.9%)`，方向为 miss。
2. **口径 B：** `surprise_gm = 38.2% - 42.0% = -3.8 pct`，EPS 和毛利率双 miss，方向偏负面。
3. **口径 C：** 指引仍为 beat（+50M），但回顾性指标全面 miss——信号取决于策略对回顾 vs. 前瞻的加权配置。

**依据：** 前一版示例（2.05 预期）中 EPS 为 beat，变式（2.12 预期）中反转为 miss。这再次验证：surprise 的方向不是由公司结果单方面决定的——它在更大程度上取决于你用什么预期做分母。

**常见错误：** 直接沿用原示例的"EPS beat"结论而不重新计算——忽略了条件变化后所有结论必须重新推导。

</details>

## 4. 常见误区

以下四个误区均来自 surprise 口径问题在实际研究中的高频错误。每个误区按三段展开：错误的表述、错误的可能来源、正确的理解。

---

**误区一：同比增长就是超预期。**

错误来源：财经报道常用"同比增长 XX%"作为业绩摘要，容易让人将"增长"等同于"超预期"。此外，在缺少一致预期数据时，研究者可能退而求其次用 YoY 作为代理。

实际情况：同比增长描述的是公司自身的时间序列变化，而 surprise 描述的是实际结果与事件前市场预期的偏差。即使公司同比增长 30%，如果市场此前预期增长 35%，实际结果仍是 miss。surprise 是横截面概念（结果 vs. 预期），不是时间序列概念（今年 vs. 去年）。

---

**误区二：一致预期有唯一的、客观的真值。**

错误来源：在学术文献或财经终端上，一致预期通常以单个数字呈现，制造了"客观事实"的错觉。日常语言也倾向于说"一致预期是多少"，而非"某数据源在某时点的一致预期是多少"。

实际情况：一致预期是统计构造物。Bloomberg、Refinitiv、FactSet 三家 vendor 对同一只股票同一季度的 consensus EPS 可能有显著差异。差异来源包括：覆盖的分析师群体不同、聚合方式不同（均值 vs. 中位数）、对 stale estimates 的剔除规则不同、更新时间不同。在没有标注来源和时间戳的情况下，单个 consensus 数字不具有事实地位。

---

**误区三：只看 EPS，surprise 就够了。**

错误来源：EPS 是财报中最突出的数字之一，且与股价的直接关联（P/E 估值）最为直观。这种注意力聚焦容易扩展到 surprise 分析中。

实际情况：市场价格可能对公司的收入增速、毛利率趋势、自由现金流、订单、管理层指引或资本开支等多个维度作出反应。如果市场的核心关注点是毛利率（例如在成本上升周期中），即使 EPS beat 也可能被毛利率 miss 所主导。surprise 需要匹配事件的关键变量——而"关键变量是什么"本身需要基于行业和市场环境判断，不能预设为 EPS。

---

**误区四：公告后修正的一致预期更准确，用回测里效果会更好。**

错误来源：公告后分析师会基于新信息修正预测，此时的一致预期确实更接近公司的"真实水平"。研究者可能由此推论：用更准确的事后预期做 surprise 计算，能更精确地度量"实际超出程度"。

实际情况：这混淆了两个问题——事后评价公司真实水平 vs. 事前度量市场意外。用事后预期计算 surprise，本质是在信息集里加入了公告本身的内容，构成前视偏差。回测中这可能表现为高 Sharpe 的信号，但实盘中 T 日永远无法获取 T+1 日的 consensus。表现越好，失效越彻底。

在实盘交易中，数据必须来自已核验来源。未经核验的字段必须标记为 `pending`。

## 5. 动手任务

### 5.1 主任务：建立 surprise-table

为一个你已经关注的事件建立 `surprise-table.md`。表格中的实际数值先用占位符，不填未经核验的真实数字。你的目标不是计算出一个"正确的"surprise 值，而是把 surprise 计算所需的所有构成要素列清楚——哪些已知、哪些待核验、哪些存在多种可选口径。

| 字段 | 值 | 核验状态 |
|---|---|---|
| company_ticker | ____ | pending / 待联网核验 |
| announcement_date | ____ | pending / 待联网核验 |
| expected_metric | 收入 / EPS / 毛利率 / 订单 / 指引 | pending / 待联网核验 |
| expected_value | ____ | pending / 待联网核验 |
| expected_source (vendor) | ____ | pending / 待联网核验 |
| expected_sample_size | ____ | pending / 待联网核验 |
| expected_aggregation (mean/median) | ____ | pending / 待联网核验 |
| expected_timestamp | ____ | pending / 待联网核验 |
| actual_metric | ____ | pending / 待联网核验 |
| actual_value | ____ | pending / 待联网核验 |
| actual_accounting_standard (GAAP/non-GAAP) | ____ | pending / 待联网核验 |
| actual_timestamp | ____ | pending / 待联网核验 |
| vendor_or_source | ____ | pending / 待联网核验 |
| surprise_raw = actual - expected | ____ | 待口径对齐后计算 |
| surprise_direction (口径对齐后) | beat / miss / in-line / mixed | pending / 待联网核验 |
| 是否对齐了会计口径 (Y/N) | ____ | 必须是 Y，否则 surprise 无效 |
| 是否存在前视偏差风险 (Y/N) | ____ | 说明依据 |

### 5.2 渐隐变式：口径对齐检查

基于你填入的表格，完成以下检查并标注：

1. expected_value 是否标注了来源 vendor、样本量和时间戳？如有任一缺失，在对应行标注"口径信息不完整"。
2. actual_value 的会计口径（GAAP/non-GAAP）是否与 expected_value 隐含的口径一致？此处大部分一致预期按 adjusted 口径，如果你的 actual 是 GAAP，标出"口径可能不匹配"。
3. expected_timestamp 是否早于 announcement_date？如果晚于，标出"存在前视偏差，该预期值不可用于回测信号"。

## 6. 本节验收

**完成本节前，先确认以下能力：**

1. 能够解释为什么"同一份财报对应不同 surprise 值"是一个真实的研究问题，而非数据源的偶发错误。
2. 能够从 sample、aggregation、timestamp、vendor 四个维度评估一个 consensus 数字的可靠性。
3. 能够识别 surprise 计算中的口径错配（GAAP vs. non-GAAP）和前视偏差（post-announcement consensus），并说明每种错误对 alpha 的具体冲击。
4. 能够为任意一个事件构建符合口径规范的 surprise-table。

若上述任何一项无法完成，回到对应小节：
- 问题 1 → §1 问题引入和 §3 完整示例
- 问题 2 → §2.2 expected_result 的口径分歧
- 问题 3 → §2.3（口径错配）和 §2.4（前视偏差）
- 问题 4 → §5 动手任务

**交付物：**
- `surprise-table.md`，包含至少一个事件的所有字段（允许占位值）。
- 口径对齐检查结论（Y/N，附一句依据）。

**常见疏漏：**
- 表格中 expected_value 仅填写数值，缺失 source/timestamp/sample_size → 该数字无法在研究中被复核。补充元数据列。
- GAAP actual 减 non-GAAP expected → 回到 §2.3，确认两种口径是否对齐。
- 使用公告后更新的 consensus 作为 expected → 回到 §2.4，确认 timestamp 是否早于公告日。
- 将 `pending / 待联网核验` 改写为伪实际值 → 保持 pending，不要用未核验假设强行推进。

## 7. 自测题

回答前先标记每题的信心水平（低/中/高），作答后再展开答案对比。

**Q1（概念回忆）：** 用你自己的话说明 surprise 公式的两个输入——actual_result 和 expected_result——各自至少存在哪两种不同的可选口径。

<details>
<summary>查看答案</summary>

**答案：**
- actual_result 的可选口径包括：GAAP vs. non-GAAP（adjusted）、含/不含一次性项目、合并 vs. 分部、不同币种和单位。
- expected_result 的可选口径包括：不同数据 vendor 的 consensus、同一 vendor 不同时间戳的 consensus、均值 vs. 中位数聚合、卖方一致预期 vs. 买方模型 vs. 公司指引。

**依据：** §2.2 和 §2.3 分别拆解了两类输入的口径分歧。

**常见错误：** 只说"不同数据源"，未具体区分 vendor、timestamp 和 aggregation method 三个独立维度。

</details>

---

**Q2（解释与判断）：** 以下说法是否正确？"回测中使用公告后更新的 analyst consensus 作为 expected，能更准确地度量 surprise 的大小，从而提升策略的样本外表现。"请判断并给出依据。

<details>
<summary>查看答案</summary>

**答案：** 不正确。

**依据：** 公告后更新的 consensus 包含了公告信息本身——分析师在看到财报后才修正预测。因此这一数据在公告时点不可获取。回测中用该数据构造的 surprise 信号存在前视偏差：它在回测中表现越好，说明它越多地使用了未来信息，实盘中失效越彻底（§2.4）。

**常见错误：** 将"数值精度"等同于"策略有效性"——忽略了信息可得性的时序约束才是策略能否实盘化的前提条件。

</details>

---

**Q3（操作与计算）：** 公司公告 Q2 adjusted EPS = 3.50，GAAP EPS = 2.80。你手头有三个预期值：

- 数据源 A（T-1，12 analysts，均值）：adjusted EPS = 3.30
- 数据源 B（T+2，15 analysts，均值）：adjusted EPS = 3.45
- 数据源 C（T-1，8 analysts，中位数）：GAAP EPS = 2.90

请计算"正确"的 adjusted EPS surprise 以及"正确"的 GAAP EPS surprise，并说明每一步的口径选择依据。

<details>
<summary>查看答案</summary>

**答案：**
- Adjusted EPS surprise：应使用数据源 A（唯一满足三个条件的 adjusted 预期：T-1 可得、口径为 adjusted、source/timestamp/sample 明确）。surprise = 3.50 - 3.30 = +0.20 (+6.1%)。
- GAAP EPS surprise：应使用数据源 C。surprise = 2.80 - 2.90 = -0.10 (-3.4%)。
- 数据源 B 不应使用：timestamp 为 T+2，晚于公告日，存在前视偏差。
- 不能将 GAAP actual（2.80）减 adjusted expected（3.30）：口径不匹配。

**常见错误：** (1) 直接用数据源 B，因为它的值 3.45 更接近 actual 3.50，看起来更"准"——忽略了前视偏差。(2) 将 GAAP actual 与 adjusted expected 直接相减——未对齐会计口径。

</details>

---

**Q4（解释与判断）：** 某回测策略的选股信号为"surprise > 0 则做多"。研究员发现，使用 vendor A 的 consensus 时策略 Sharpe = 1.2，使用 vendor B 时 Sharpe = 0.3。这个差异说明什么？可以据此选择 vendor A 吗？

<details>
<summary>查看答案</summary>

**答案：** 差异说明两个 vendor 的 consensus 在样本、聚合方法或时间戳上存在系统性分歧，导致同一组真实结果产生了不同的 surprise 信号。不能简单地据此选择 vendor A。

**依据：** Sharpe 的差异可能有多种来源：(1) vendor A 的样本更接近市场实际参照的预期集合（alpha 真实）；(2) vendor A 的数据更新更慢，使用了更旧的（在回测中高估 surprise 的）consensus（虚假 alpha）；(3) vendor A 的口径与 actual 的对齐更好（但可能同样是口径错配的偶然结果）。在未区分这些情况之前，基于回测表现选择 vendor 构成数据挖掘偏差。

**常见错误：** 直接选择 Sharpe 更高的 vendor，将数据源选择视为策略优化而非风险引入。

</details>

---

**Q5（概念回忆）：** 为一个 surprise 计算标注"不可用于回测信号"的两个硬条件是什么？给出具体判断标准。

<details>
<summary>查看答案</summary>

**答案：** 两个硬条件：
1. **会计口径未对齐：** actual 的会计口径与 expected 隐含的口径不一致（例如 GAAP actual vs. adjusted expected）。判断标准：确认一致预期的 analyst 通常按什么口径预测（一般为 adjusted），再确认 actual 是否为同口径。
2. **前视偏差：** expected 的时间戳晚于 actual 的公告时点。判断标准：expected_timestamp > announcement_timestamp，则预期值在公告时不可得，不可用于回测信号。

**依据：** §2.3（口径错配）和 §2.4（前视偏差）。

**常见错误：** 只列出一个条件；或将"数据来源不可靠"（如 vendor 未知）等同于硬条件——不可靠的数据应标记 pending，但这不等同于口径错配或前视偏差。

</details>

---

### 排查路径

若自测题无法独立完成：

1. 区分问题类型：是概念不理解，还是缺少具体计算步骤？
2. 概念问题 → 回到 §2 核心概念对应 H3 重读 worked example（§3）。
3. 计算问题 → 以 §3 示例为模板，替换数值重新走一遍。
4. 规则标记为 pending → 在此步骤停止，不要用未核验假设强行推进。
5. 超过 15 分钟无进展 → 记录具体问题，先跳到 §5 动手任务填写表格框架，后续针对性补回概念部分。

## 8. 后续连接

- price-in baseline 的构建逻辑见 L1：baseline 定义了"多少 surprise 已被定价"，口径对齐是 baseline 计算的前置条件。
- surprise 的量化结果如何映射到反应窗口（event window）见 L3。
- 一致预期数据的前视偏差与事件研究中更一般的前视问题关联到 [[DE02]] / [[DE03]] / [[SV04]]。

## 9. 来源 / 规则核验

- analyst consensus、company result、announcement timestamp、vendor/API 字段和 source facts 均为高风险输入。
- 本课不联网核验，不声明任何真实 vendor、API 或公司数据；所有相关字段保持 `pending / 待联网核验`。
- consensus 的聚合规则（是否剔除极端值、对 stale estimate 的处理策略）在不同 vendor 间存在差异——在实际接入前不可假设默认行为。

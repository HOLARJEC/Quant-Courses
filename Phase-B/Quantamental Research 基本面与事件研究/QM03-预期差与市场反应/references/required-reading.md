---
course: QM03
doc: required-reading
source_validated_at: pending / 待联网核验
---

# QM03 预期差与市场反应 · 必读与推荐阅读

> 本文件建立阅读契约。所有条目的文献标题、期刊、章节、页码和访问链接均为 `pending / 待联网核验`。

## 必读

| 材料 | 章节 | 为什么读 | 对应 lesson | 读完回答 |
|------|------|----------|-------------|----------|
| Ball R, Brown P. An empirical evaluation of accounting income numbers[J]. Journal of Accounting Research, 1968. | 全文 | 盈余公告后漂移（PEAD）现象的开创性文献，首次证明财报信息含量与公告后股价持续反应之间的关系。QM03 的核心前提——"价格交易的是预期，而非事实本身"——根源于此。 | L1, L3 | 论文如何定义会计收入的"信息含量"？公告后股价的持续漂移（而非一次性跳跃）说明了什么关于市场定价效率的问题？ |
| Bernard V L, Thomas J K. Evidence that stock prices do not fully reflect the implications of current earnings for future earnings[J]. Journal of Accounting and Economics, 1990. | 全文 | 解释了 PEAD 的具体机制：市场未能充分理解当期盈余对未来盈余的隐含信息，导致公告后持续漂移。该机制是 L3 中"延迟修正窗口"的理论依据。 | L3, L4 | 论文中的漂移窗口与公告时间的对应关系是怎样的？为什么小公司的漂移比大公司更显著？ |
| MacKinlay A C. Event studies in economics and finance[J]. Journal of Economic Literature, 1997. | 全文 | 事件研究法的方法论综述，包含事件窗口定义、异常收益（AR）计算、累积异常收益（CAR）统计检验的标准框架。L3 的 CAR 计算步骤直接来自该方法论。 | L3 | 事件研究法的七步骤流程是哪七个？在"未发生事件时 AR 的预期值为零但离散度很大"这一点上，论文是如何处理的？ |
| 一致预期数据源方法论说明（Bloomberg / Refinitiv / FactSet 各自 white paper 或 methodology document） | consensus 构建规则与覆盖差异 | 理解不同 vendor 在分析师样本、聚合方法（mean/median/trimmed mean）、stale estimate 剔除规则和时间戳策略上的差异。L2 强调的"四元标注"（来源、样本、方法、时间戳）直接来源于这些方法论差异。 | L2 | 三家主要 vendor 的 consensus 计算各自使用均值还是中位数？如何处理超过 60 天未更新的 stale estimate？小盘股的 coverage 差异有多大？ |

## 选读

| 材料 | 章节 | 用途 |
|------|------|------|
| Foster G, Olsen C, Shevlin T. Earnings releases, anomalies, and the behavior of security returns[J]. The Accounting Review, 1984. | 全文 | 早期系统检验财报公告日与公告后收益模式的实证研究，覆盖收益符号、幅度和公告日附近成交量的变化。为 L3 中成交量与价格反应的交叉验证提供实证背景。 |
| Abarbanell J S, Bernard V L. Tests of analysts' overreaction/underreaction to earnings information as an explanation for anomalous stock price behavior[J]. Journal of Finance, 1992. | 全文 | 检验分析师对盈余信息的反应不足/过度是否是 PEAD 的成因。直接关联 L2 中 analyst consensus 在 surprise 口径中的角色——分析师预测偏差如何影响市场定价和预期差测量。 |
| So E C. A new approach to predicting analyst forecast errors: Do investors overweight analyst forecasts?[J]. Journal of Financial Economics, 2013. | 全文 | 从"投资者为何过度依赖分析师预测"的角度解释预期差策略的收益来源。补充 L2 中"市场可能定价的是 whisper number 或买方模型而非卖方一致预期"这一观点。 |
| O'Brien P C. Analysts' forecasts as earnings expectations[J]. Journal of Accounting and Economics, 1988. | 全文 | 检验哪一类分析师预测（最新个体预测、均值、中位数、时间衰减加权）最能代表"市场预期"。为 L2 的聚合方法讨论提供实证比较。 |
| Brown S J, Warner J B. Using daily stock returns: The case of event studies[J]. Journal of Financial Economics, 1985. | 全文 | 日度收益在事件研究中的方法特性——AR 的分布性质、非同步交易的影响、方差估计的稳健性。在 L3 的 CAR 计算框架延伸至 SV04 正式检验前，此篇提供了方法注意事项。 |
| Matsumoto D A. Management's incentives to avoid negative earnings surprises[J]. The Accounting Review, 2002. | 全文 | 管理层为何有动机通过指引调节一致预期以避免负面 surprise。连接 L2 中"expected 的定义应包括管理层指引而不仅是 analyst consensus"的讨论。 |

## 查阅型

| 材料 | 用途 |
|------|------|
| Campbell J Y, Lo A W, MacKinlay A C. The Econometrics of Financial Markets[M]. Princeton University Press, 1997. 第 4 章 "Event-Study Analysis" | 事件研究法的标准章节，覆盖单因子市场模型到多因子模型、AR/CAR 估计与检验、窗口选择和统计推断。在需要查阅 AR 公式、β 估计方法或 CAR 方差计算的工程细节时翻阅。 |
| Kothari S P. Capital markets research in accounting[J]. Journal of Accounting and Economics, 2001. | 会计与资本市场关系的综述，覆盖盈余信息含量、PEAD、分析师预测、管理层指引等 QM03 全部核心领域的实证文献全景。适合在需要快速定位某个子领域的代表文献时查阅。 |
| Fama E F, Fisher L, Jensen M C, Roll R. The adjustment of stock prices to new information[J]. International Economic Review, 1969. | 事件研究法的开山之作，研究股票分割公告的价格调整过程。建议在需要理解事件研究方法演进的起点时查阅——Fama-French 将"公告当月异常收益"概念化为此后所有事件研究的模板。 |
| Chan L K C, Jegadeesh N, Lakonishok J. Momentum strategies[J]. Journal of Finance, 1996. | PEAD 与价格动量之间的交叉文献：盈余公告后的漂移是否只是更广泛动量现象的子集？当 L3 的延迟修正窗口与动量窗口重叠时，用于判断窗内收益的来源归属。 |
| 各主要 data vendor 的 consensus estimate 方法论文档（Bloomberg EST、Refinitiv I/B/E/S、FactSet Estimates） | 三家的 consensus 构建规则文档是 L2 surprise-table 中 expected_source 字段的工程依据。在接入任一数据源后，需逐一核对其样本选择、聚合方式和 stale estimate 处理规则。 |

## 官方文档

| 文档 | 用途 | 核验状态 |
|------|------|----------|
| Bloomberg Terminal 文档 — Earnings Estimates (EE) 和 Consensus 字段定义 | 理解 Bloomberg 端的 analyst consensus 数据结构、字段含义（BEst EPS, Consensus EPS 等）、时间戳和 revision history 的存储方式 | pending |
| Refinitiv I/B/E/S 数据字典 — Summary History 和 Detail History | 理解 I/B/E/S 的 consensus 历史快照与明细预测的结构差异，以及 stale estimate 在 summary 和 detail 表中被剔除的规则 | pending |
| FactSet Estimates 产品文档 | 理解 FactSet 的 coverage 覆盖范围、聚合方法和与 Bloomberg/Refinitiv 的 coverage 差异 | pending |
| [[DE03]] / [[DE04]] 数据工程模块中 event timestamp 的数据模型 | 公告时间戳（盘前/盘中/盘后）在数据 pipeline 中的字段定义、时区处理和解析规则——L3 的 T0 定义必须与此数据模型对齐 | pending |
| [[SV04]] 事件研究法模块中 AR/CAR 检验的 API 输入格式 | QM03 产出的 hypothesis-card 和 reaction-window-map 会交接至 SV04 做统计检验——本节需要了解 SV04 对输入数据格式、窗口定义和统计参数的消费规范 | pending |

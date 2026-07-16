---
course: QF04
doc: market-microstructure-reading
source_validated_at: pending / 待联网核验
---

# QF04 Market Microstructure Reading Skeleton

> 用途：给 QF04 后续扩写准备阅读队列。重点是直觉和面试表达，不进入高频工程实现。

## Reading Queue

| title | source_type | url_or_citation | why_read | related_lessons | required_scope | after_reading | enters_assessment | source_validated_at | known_uncertainties |
|---|---|---|---|---|---|---|---|---|---|
| Limit Order Book 与价格时间优先 | book/paper | 待补教材或论文引用 | 解释价格为什么由订单流和队列位置共同形成 | QF04 lesson 01-02 | limit order、market order、queue priority、matching | 能用订单簿解释“有买卖双方为什么价格还会动” | yes | pending | 需选择入门难度合适且可引用的章节 |
| Bid-Ask Spread 与流动性供给 | book/paper | 待补教材或论文引用 | 解释 spread 是补偿交易者等待、库存和逆向选择风险 | QF04 lesson 02-04 | spread、liquidity provision、marketable order、passive order | 能区分提供流动性和吃流动性的成本/风险 | yes | pending | 不同市场制度下 spread 成因权重不同 |
| 做市商库存风险与逆向选择 | book/paper | 待补教材或论文引用 | 支撑“做市商不是白赚 spread”的核心直觉 | QF04 lesson 04 | inventory risk、adverse selection、informed trader | 能解释做市商为何会撤单、调价或扩大 spread | no | pending | A 股普通股票做市制度与海外市场不同，需谨慎迁移 |
| 冲击成本与大单执行 | book/paper/article | 待补引用 | 连接回测信号到真实成交损耗 | QF04 lesson 03 | market impact、participation rate、urgency、volatility、liquidity | 能列出 spread、滑点、冲击成本、成交概率四类损耗 | yes | pending | 量化模型参数不可直接用于个人 A 股实盘 |
| A 股约束下的微观结构案例 | internal | 待补本地盘口/成交案例 | 把 T+1、涨跌停、集合竞价、停牌放回订单簿直觉 | QF04 lesson 01-04 | 涨停封板、跌停无流动性、集合竞价跳空、停牌复牌 | 能说明规则约束如何改变“正常市场”直觉 | yes | 待联网核验 | 案例不可替代官方规则，也不可泛化成统计结论 |

## Boundary

- 本文件只排阅读和案例队列。
- 具体规则事实引用 QF02。
- 正式模型、估计方法和高频特征工程留给 QF03/TCA01。

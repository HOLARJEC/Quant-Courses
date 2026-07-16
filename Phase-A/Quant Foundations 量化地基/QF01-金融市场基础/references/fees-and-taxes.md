# QF01 Fees And Taxes Skeleton

> 用途：给 QF01 Lesson 03 与 SV01 成本假设提供费用核验入口。R2 不核验数字，不把任何费率标为有效。

## Fee Cards

| title | source_type | url_or_citation | why_read | related_lessons | required_scope | after_reading | enters_assessment | source_validated_at | known_uncertainties |
|---|---|---|---|---|---|---|---|---|---|
| 证券交易印花税 | official | 财政部/税务总局公告，待联网核验 | 卖出侧税费是 A 股成本的核心数字，旧资料易过期 | lesson-03 | 当前税率、生效日期、适用品种、单边/双边口径 | 能判断成本表中的印花税行是否需要更新 | yes | pending | 税率和生效日期会因政策调整变化 |
| 过户费与登记结算收费 | official | 中国结算收费标准，待联网核验 | 核对过户费、登记结算相关收费及收取方向 | lesson-03 | A 股过户费、双边/单边、计费基数、最低收费 | 能把过户费和券商佣金分开记录 | yes | pending | 中国结算收费标准可能修订 |
| 交易所经手费与证管费 | official | 交易所/监管收费标准，待联网核验 | 明确总交易成本中由交易所/监管收取的部分 | lesson-03 | 股票交易相关经手费、证管费、是否已含在券商佣金展示中 | 能说明课程成本表是否需要单列或备注 | no | pending | 不同券商账单展示方式可能不同 |
| 券商佣金与最低佣金 | official/docs | 券商 App/合同/费率说明，待学员自行核验 | 佣金是个人账户差异最大的成本项 | lesson-03 | 佣金费率、最低 5 元等最低收费、是否含规费 | 能用自己的账户费率替换课程示例 | yes | 待联网核验 | 不同券商、账户、协商费率差异很大 |
| 滑点与买卖价差 | book/article/internal | 市场微观结构阅读 + 自己盘口观察，待补 citation | 把交易成本从显性费用扩展到成交价格损耗 | lesson-01, lesson-03 | bid-ask spread、流动性、冲击成本、固定滑点假设 | 能解释为什么回测不能只扣佣金和税费 | yes | pending | 滑点不是固定规则事实，依赖标的、规模、时段 |

## Downstream Use

- SV01 使用本文件确定成本敏感性实验需要核验哪些输入。
- EX01/TCA01 后续可扩展成真实成交账单和费用拆分核验。

# QF01 References

source_validated_at: pending / 待联网核验

> 范围：订单簿、撮合、A 股基础规则、交易成本、Price In、市场参与者与指数板块。R2 阶段只建立骨架，尚未联网核验。

## 1. 服务对象

- QF01 syllabus 和 6 节 lessons。
- 《A 股交易规则速查表》与《50 万单笔交易成本明细表》。
- DE01 行情字段直觉、SV01 成本假设、QF02 规则核验。
- AI01 的 Price In / 预期差认知前提。

## 2. 必备文件

| 文件 | 状态 | 用途 |
|---|---|---|
| `official-sources.md` | skeleton | 交易所/登记结算/指数公司/投资者教育入口 |
| `a-share-rules.md` | skeleton | T+1、涨跌停、集合竞价、交易单位等规则卡 |
| `fees-and-taxes.md` | skeleton | 佣金、印花税、过户费、滑点口径 |
| `market-microstructure-reading.md` | skeleton | 订单簿、撮合、spread、流动性的入门阅读 |
| `rule-validation-log.md` | skeleton | 后续联网核验记录 |

## 3. 待核验主题

- 订单簿、限价/市价申报、价格优先/时间优先、集合竞价原则。
- T+1、涨跌停、交易时段、最小申报单位、最小价格变动单位。
- 印花税、过户费、经手费/证管费、券商佣金和最低佣金。
- 指数编制、北向资金披露、市场参与者统计口径。

## 4. 当前边界

QF01 负责第一次建立市场机制直觉；QF02 才负责把 A 股规则钉成可维护真值表。所有外部规则在完成 `source_validated_at` 前只作学习草案，不作为实盘或回测参数依据。

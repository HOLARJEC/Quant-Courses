---
course: CAP01
doc: risk-execution-monitoring
type: example
source_validated_at: pending / 待联网核验
---

# Risk, Execution, and Monitoring

> 本文件示范 CAP01 档案中的风控、执行和监控页。所有交易规则、费用、券商字段、条件单能力、成交可得性、行情数据、滑点口径和示例阈值均为 `pending / 待联网核验` 或教学构造。

## 1. 风险预算

| 控制项 | 样例规则 | 核验状态 |
|---|---|---|
| strategy_capital | 仅限模拟盘或小资金灰度；金额为教学占位 | pending / 待联网核验 |
| single_name_weight | 单票目标权重不超过 5% | 教学风控约束 |
| sector_weight | 单行业合计不超过 25% | 行业分类 pending |
| stop_loss | 单笔亏损达到 -1R 退出 | R 的定义和成交可得性 pending |
| portfolio_pause | 连续 10 笔成本后亏损暂停新开仓 | 教学复审触发 |

## 2. 执行规则

| 动作 | 可机械执行写法 | 不合格写法 |
|---|---|---|
| 入场 | 事件确认后，在满足流动性和风险预算时按限定价格入场；交易日和价格字段 pending | “看情况买入” |
| 出场 | 持有窗口到期、止损触发或假设证伪时退出；窗口和成交规则 pending | “走势不好就卖” |
| 订单 | 限价、最大参与率、撤单重挂规则需在券商字段核验后冻结 | “尽快成交” |
| 费用 | 佣金、税费、滑点、冲击成本全部进入 TCA | 只看成交价收益 |

## 3. TCA 监控

| 指标 | 触发动作 | 来源 |
|---|---|---|
| average_slippage_bp | 高于假设 2 倍时暂停新增交易 | TCA01 报告，字段 pending |
| fill_rate | 连续低于阈值时复审订单方式 | 券商成交回报 pending |
| explicit_fee | 真实费率补齐前不得声称总成本完整 | 券商/税费规则 pending |
| opportunity_cost | 未成交部分必须记录 | 行情快照和订单状态 pending |

## 4. 日常监控清单

- [ ] 今日新增交易是否满足入场、仓位、流动性和行业暴露规则？
- [ ] 今日是否有手动覆盖规则？若有，是否写入交易日志并进入复审？
- [ ] 今日成交是否记录 decision_price、order_price、fill_price、quantity、fee、slippage？
- [ ] 今日是否触发暂停、降级或退役条件？
- [ ] 今日涉及的外部事实是否仍为 `pending / 待联网核验`，或已有正式来源和核验日期？

## 5. 当前结论

EVT-REV-001 的风险执行页是 **结构合格、事实未核验**。它可以用于课堂演练“怎样写清楚规则”，但不能用于声称真实策略已经可交易。

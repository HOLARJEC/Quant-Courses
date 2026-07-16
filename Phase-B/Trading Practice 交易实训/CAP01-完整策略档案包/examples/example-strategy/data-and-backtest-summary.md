---
course: CAP01
doc: data-and-backtest-summary
type: example
source_validated_at: pending / 待联网核验
---

# Data and Backtest Summary

> 本文件示范 CAP01 档案中的数据与回测摘要。所有数据源、字段、复权、交易日历、停复牌、费用、证券代码、样本日期、软件包行为和示例指标均为 `pending / 待联网核验`。

## 1. 数据契约

| 项目 | 样例写法 | 核验状态 |
|---|---|---|
| universe | 教学股票池；真实成分、上市/退市状态和行业分类待核验 | pending / 待联网核验 |
| event_source | 公告事件候选表；公告发布时间、首次可得时间和字段含义待核验 | pending / 待联网核验 |
| price_data | OHLCV 日线候选数据；复权、成交量单位、停牌处理待核验 | pending / 待联网核验 |
| benchmark | 宽基或行业基准候选；代码和收益算法待核验 | pending / 待联网核验 |
| cost_model | 佣金、税费、滑点、冲击成本均为教学占位 | pending / 待联网核验 |

## 2. 回测边界

| 字段 | 内容 |
|---|---|
| sample_period | 教学占位窗口；起止日期待联网核验 |
| train_test_split | 样本内用于规则冻结，样本外用于复审；具体切分日期 pending |
| lookahead_control | 公告可得时间必须早于交易决策时间；公告时间字段 pending |
| survivorship_control | 股票池必须包含退市/停牌样本或声明覆盖缺口；覆盖事实 pending |
| rebalance_rule | 事件触发后按规则入场和退出；交易日顺延 pending |

## 3. 回测摘要

| 指标 | 教学占位值 | 解释 |
|---|---:|---|
| number_of_events | 120 | 示例数字，事件清单 pending |
| out_of_sample_trades | 38 | 示例数字，样本外切分 pending |
| gross_mean_return | 1.8% | 示例数字，不代表真实收益 |
| cost_adjusted_mean_return | 0.7% | 示例数字，费用和滑点 pending |
| max_drawdown | -6.5% | 示例数字，计算口径 pending |
| hit_rate | 54% | 示例数字，不得单独作为准入理由 |

## 4. 审查结论

| 审查项 | 结论 | 备注 |
|---|---|---|
| 数据来源完整性 | 条件合格 | 已列来源字段，但未联网核验 |
| PIT 与可得时间 | 条件合格 | 已声明要求，公告字段仍 pending |
| 成本后表现 | 条件合格 | 教学占位显示应扣成本，真实费用 pending |
| 显著性 | 条件合格 | 需回到 SV02 报告复算 |
| 多重检验 | 条件合格 | 需记录策略筛选历史和失败尝试 |

## 5. 不能升级的条件

- 任一关键数据字段无法确认来源、单位、可得时间或复权口径。
- 样本外成本后收益不显著，或显著性仅来自小样本/单一极端事件。
- TCA 显示真实滑点、冲击成本或未成交机会成本吞噬教学估计 edge。
- IC01 认为反方解释比策略假设更能解释结果。

## 6. 下游交接

- 风险和执行规则见 [risk-execution-monitoring.md](./risk-execution-monitoring.md)。
- 复审、暂停和退役条件见 [review-and-retirement.md](./review-and-retirement.md)。
- 本页不得替代完整 SV01/SV02/SV04 报告；它只做 CAP01 摘要入口。

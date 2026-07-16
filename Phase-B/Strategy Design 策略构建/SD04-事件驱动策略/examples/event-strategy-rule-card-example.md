---
course: SD04
artifact: event-strategy-rule-card-example
status: example
source_validated_at: pending / 待联网核验
---

# 事件策略规则卡样例

> 本文件是结构样例。所有事件、公司、公告、交易规则、费用、滑点、停牌、涨跌停、API 和字段事实均为 `pending / 待联网核验`。

## 0. 策略摘要

```text
strategy_name: earnings_revision_event_demo_v1
sv04_input: Conditional Pass
decision: Conditional Go for backtest prototype only
```

## 1. 催化剂

- 事件：业绩相关上修公告，具体字段和阈值待联网核验。
- 可用信息：公告可获知时已经公开的字段。
- 禁止信息：公告后修订字段、未来财报确认结果、事后行业分类变更。

## 2. 交易规则

| 规则块 | 示例 |
|---|---|
| 入场 | t=0 可交易时点之后；盘后/非交易日顺延待核验 |
| 过滤 | 停牌、涨跌停无法成交、事件窗缺失、重复事件剔除 |
| 仓位 | 单票小仓位，事件簇和行业上限待核验 |
| 退出 | 固定持有 5 个交易日或触发风险止损 |
| 禁止 | 不在公告可获知前建仓，不追无法成交的一字板 |

## 3. 风险与成本闸门

```text
cost_gate:
  round_trip_cost: pending / 待联网核验
  slippage_buffer: pending / 待联网核验
  required_net_edge: pending / 待联网核验
risk_gate:
  max_single_name_loss: pending / 待联网核验
  max_event_cluster_exposure: pending / 待联网核验
  halt_or_limit_plan: skip_or_hold_by_rule, pending / 待联网核验
```

## 4. 回测约束

- 信号生成只使用 t=0 已公开字段。
- 未成交不能按理想价格补成交。
- 涨跌停、停牌、缺失和事件重叠必须按规则记录。
- 改阈值、改窗口或改退出日必须新建版本。

## 5. 监控与退役

| 条件 | 动作 |
|---|---|
| 公告字段缺失或供应商字段变更 | 暂停信号，回到 DE04 核验 |
| 连续事件成本后表现低于阈值 | 降仓并复审 SV04，阈值待联网核验 |
| 未成交率或滑点超过阈值 | 停止新增交易，转 TCA01 |
| 两次复审不通过 | 退役策略版本 |

## 6. 评审结论

`Conditional Go`：仅允许进入受限回测原型。不得模拟盘，不得灰度实盘，直到公告时间戳、交易规则、费用、滑点和成本后 edge 完成联网核验。

---
course: QM03
doc: example
status: draft
source_validated_at: pending / 待联网核验
---

# 预期差判定笔记样例

> 本样例使用合成公司和占位数据，只展示结构。所有 analyst consensus、company result、announcement timestamp、vendor/API、market reaction、source facts 均为 `pending / 待联网核验`。

## 0. 样例目标

展示一份 QM03 交付物应如何从事件、预期、surprise、反应窗口走到可检验假设。

## 1. 事件

```text
company: 公司 A
event: 季度业绩公告
announcement_timestamp: pending / 待联网核验
source: pending / 待联网核验
```

## 2. 预期基线

| 线索 | 当前记录 | 核验状态 |
|---|---|---|
| analyst consensus | 收入、利润、毛利率预期 | pending / 待联网核验 |
| management guidance | 管理层前次指引 | pending / 待联网核验 |
| price action before event | 公告前 T-20 到 T-1 的相对收益 | pending / 待联网核验 |
| market narrative | 市场主要担忧订单放缓 | pending / 待联网核验 |

初步 baseline：

```text
市场可能已经预期收入维持增长，但对毛利率和订单持续性较谨慎。
```

## 3. 实际结果与 surprise

| 指标 | expected | actual | surprise | 核验状态 |
|---|---:|---:|---:|---|
| revenue | pending | pending | pending | 待联网核验 |
| gross_margin | pending | pending | pending | 待联网核验 |
| new_orders | pending | pending | pending | 待联网核验 |

初步判断：

```text
如果订单和毛利率同时高于事件前预期，则 surprise 偏正；
如果只有收入高于预期但毛利率低于预期，则 surprise 为 mixed。
```

## 4. 市场反应窗口

| 窗口 | 待观察项 | 当前状态 |
|---|---|---|
| T-20 到 T-1 | 标的相对行业是否提前上涨 | pending / 待联网核验 |
| T0 到 T+1 | 公告后首个可交易窗口反应 | pending / 待联网核验 |
| T+2 到 T+5 | 是否继续修正或反转 | pending / 待联网核验 |
| T+1 到 T+20 | 是否形成延迟反应 | pending / 待联网核验 |

替代解释：

- 同期行业指数或大盘波动影响。
- 其他公司公告改变行业预期。
- 公告时间戳错误导致事件窗错位。
- 结果中一次性项目改变可比口径。

## 5. 可检验假设

```text
hypothesis_id: QM03-example-001
event: 公司 A 季度业绩公告。pending / 待联网核验
expectation_baseline: 市场低估订单持续性和毛利率韧性。pending / 待联网核验
surprise_variable: new_orders + gross_margin
surprise_direction: positive if both beat event-time expectation
reaction_direction: positive relative reaction
event_window: T+1 to T+5, secondary window T+1 to T+20
benchmark: industry index or peer basket。pending / 待联网核验
exclusion_rules: 大盘极端波动、行业政策冲击、其他重大公告、停牌/涨跌停、数据缺失
failure_condition: 若 surprise 核验后并不成立，或事件前已充分 price in，或 T+1 到 T+5 无正向相对反应且无预期上修，则假设降级或失败。
handoff_to_sv04: 定义事件窗、基准和 AR/CAR 检验。
handoff_to_rg01: 登记假设、来源缺口、版本和复盘日期。
```

## 6. 验收说明

这份样例合格的原因：

- 没有把未经核验的事实写成确定结论。
- 每个 surprise 都要求 expected、actual、timestamp、source。
- 反应窗口包含公告前、公告后、延迟反应和替代解释。
- 假设有失败条件，可以被 SV04 推翻。

这份样例仍不能直接用于真实研究，因为所有外部事实仍是 `pending / 待联网核验`。

## 7. 自测题

1. 这份样例中哪些字段进入 SV04 前必须核验？
2. 如果收入 beat 但订单 miss，hypothesis 应如何改写？
3. 如果公告前 T-20 到 T-1 已显著上涨，failure_condition 应增加什么？

## 9. 来源 / 规则核验

- 合成样例，无真实公司事实。
- 所有 analyst consensus、company result、announcement timestamp、vendor/API、market reaction、source facts 均保持 `pending / 待联网核验`。

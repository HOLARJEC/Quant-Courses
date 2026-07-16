---
course: TR04
status: skeleton
tier: sidecar
source_validated_at: 待联网核验
---

# TR04 Examples

> 样例用于训练回答结构和复盘口径，不填充真实公司原题。外部题源、规则和评分口径均待联网核验。

## 1. Available Examples

| id | status | path | 用途 | 合格标准 |
|---|---|---|---|---|
| example-good-bad-answer | draft | `good-bad-answer-samples.md` | 展示 EV、心算、做市题的合格/不合格口述 | 假设、计算、风险、更新四步清楚，失败点可复盘 |
| example-market-making-round | draft | `market-making-round-sample.md` | 单轮报价和库存复盘 | 包含 fair value、quote、成交、库存、更新和 pending 来源边界 |

## 2. Planned Examples

| id | status | 用途 | 合格标准 |
|---|---|---|---|
| example-probability-ev-log | planned | 100 题训练记录样例 | 能看出题型、错因、重做结果 |
| example-mock-interview-sheet | planned | 模拟面试评分样例 | 覆盖 5 类题型和 Go/No-Go 结论 |

## 3. 样例边界

- 不放未经授权的公司原题全文。
- 不声称任何样例来自真实面试，除非后续来源可核验且允许引用。
- 不把 TR04 样例用于实盘交易建议。
- 不替代 MQ01、QF04、RM01 的正式 lesson。

## 4. Good / Bad Example 最小格式

```text
题型：
题面来源：internal / 待联网核验
source_validated_at：待联网核验

候选人回答：
  -

评分：
  概率/EV：
  心算：
  风险：
  沟通：

复盘：
  做对：
  做错：
  下次改进：
```

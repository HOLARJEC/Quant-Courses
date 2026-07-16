---
course: RM05
title: 流动性容量与执行风险 · 课程索引
doc: README
status: draft
source_validated_at: pending / 待联网核验
---

# RM05 流动性容量与执行风险

> Phase B 风险补强课。RM05 负责回答：策略在纸面上有仓位，不代表市场允许你按这个价格、这个数量、这个速度进出。容量和退出能力决定了风险是否真实可承受。

## 文件导览

| 文件 | 用途 |
|---|---|
| [syllabus.md](./syllabus.md) | 课程定位、边界、交付物 |
| [lessons/L1-流动性不是能不能成交而是成交多少会变形.md](./lessons/L1-流动性不是能不能成交而是成交多少会变形.md) | 流动性、参与率、退出天数和有效敞口 |
| [lessons/L2-容量与市场冲击直觉.md](./lessons/L2-容量与市场冲击直觉.md) | 策略容量、冲击成本和 alpha 被吞掉 |
| [lessons/L3-退出约束与执行风险.md](./lessons/L3-退出约束与执行风险.md) | 止损失效、无法成交和 A 股实务约束 |
| [examples/liquidity-capacity-note-example.md](./examples/liquidity-capacity-note-example.md) | 流动性容量评估样例 |
| [capacity-checklist.md](./capacity-checklist.md) | 学习者自查清单 |
| [review-checklist.md](./review-checklist.md) | 评审清单 |
| [references/README.md](./references/README.md) | 待核验来源骨架 |

## 本课通过线

- 能把名义仓位转成可退出天数、参与率、冲击成本和无法成交敞口。
- 能估算策略容量，并说明容量不是账户资金上限，而是成本后 edge 仍成立的规模上限。
- 能识别 A 股实践中的 T+1、涨跌停、停牌、成交量缩小等退出约束，并全部保持 `pending / 待联网核验`。
- 能为扩资金、缩股票池、暂停交易和降仓写出触发条件。

## 推荐学习顺序

1. 先读 L1，把"能成交"改成"按多大代价成交多少"。
2. 再读 L2，估算容量和冲击成本如何吞掉 alpha。
3. 最后读 L3，把退出约束写成有效风险敞口和动作表。
4. 填写 `examples/liquidity-capacity-note-example.md` 同款评估。
5. 用 `capacity-checklist.md` 自查，再交给 `review-checklist.md` 评审。

## 与相邻课程的接口

- 从 RM02 读取：单笔仓位、止损规则和风险预算。
- 从 QF02 读取：市场规则清单，但规则本身必须待联网核验。
- 从 RM04 读取：压力情景下需要退出的头寸。
- 向 TCA01 输出：需要成交日志和冲击成本校准的问题。
- 向 EX01/EX03 输出：订单状态、失败处理和熔断条件。

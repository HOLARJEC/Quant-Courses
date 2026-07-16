---
course: SD04
title: 事件驱动策略 · 课程索引
doc: README
status: draft
source_validated_at: pending / 待联网核验
---

# SD04 事件驱动策略

> Phase B 策略设计课。SD04 消费 SV04 已验证的事件 edge，把催化剂转成可执行、可回测、可审查、可停用的交易规则。

## 文件导览

| 文件 | 用途 |
|---|---|
| [syllabus.md](./syllabus.md) | 课程定位、边界、交付物 |
| [lessons/L1-从催化剂到交易规则.md](./lessons/L1-从催化剂到交易规则.md) | 把事件研究结论翻译成触发、过滤、入场和退出 |
| [lessons/L2-风险成本与可交易性闸门.md](./lessons/L2-风险成本与可交易性闸门.md) | 建立成本、风险、流动性和数据质量闸门 |
| [lessons/L3-回测监控与退役.md](./lessons/L3-回测监控与退役.md) | 把事件策略接入回测、监控和复审 |
| [examples/event-strategy-rule-card-example.md](./examples/event-strategy-rule-card-example.md) | 事件策略规则卡样例 |
| [review-checklist.md](./review-checklist.md) | 事件策略准入审查清单 |

## 本课通过线

- 能说明事件 edge 何时可获知、何时可交易，避免把事件窗最优点当入场点。
- 能写出触发、过滤、入场、退出、仓位、成本、风控和停用条件。
- 能用成本后收益、流动性、涨跌停/停牌、集中度和数据质量否决策略。
- 能给回测/模拟盘输出 `Go / Conditional Go / No-Go`。

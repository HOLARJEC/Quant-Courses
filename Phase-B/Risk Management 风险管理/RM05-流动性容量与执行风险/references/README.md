---
course: RM05
doc: references
status: draft
source_validated_at: pending / 待联网核验
---

# RM05 References 骨架

> 本轮不联网核验。以下条目只定义后续应核验的来源类型和问题，不声明任何外部事实已验证。

## 1. 必须核验的来源类型

| 主题 | source_type | why_read | related_lessons | source_validated_at |
|---|---|---|---|---|
| A 股交易制度、T+1、涨跌停、停复牌、竞价规则 | official | 判断退出约束是否真实适用 | L1, L3 | pending / 待联网核验 |
| 成交额、成交量、盘口、逐笔成交字段 | docs/data | 计算参与率、退出天数和容量 | L1, L2, L3 | pending / 待联网核验 |
| 费用、税费、佣金和券商成交回报 | official/docs/internal | 估算成本后 edge | L2 | pending / 待联网核验 |
| 市场冲击和容量模型 | book/paper/article | 建立冲击成本直觉，避免线性外推 | L2 | pending / 待联网核验 |
| TCA 成交日志 | internal | 校准 fill rate、冲击成本和机会成本 | L2, L3 | pending / 待联网核验 |

## 2. 后续阅读后必须能回答

- 选定数据源的成交额、成交量、盘口字段单位是什么？
- 交易规则是否适用于对应市场、板块、日期和证券类型？
- 成交失败、撤单、部分成交和订单回报字段如何记录？
- 冲击成本参数来自真实成交、外部文献还是训练假设？
- 哪些容量结论需要随资金规模、换手率和市场状态复审？

## 3. 进入评审的来源字段

```text
title:
source_type:
url_or_citation:
why_read:
related_lessons:
required_scope:
after_reading:
enters_assessment:
source_validated_at: pending / 待联网核验
known_uncertainties:
```

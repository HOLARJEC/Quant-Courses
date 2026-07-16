---
course: QF04
doc: official-sources
source_validated_at: pending / 待联网核验
---

# QF04 Official Sources

> 用途：登记 QF04 扩写时需要核对的官方交易机制入口。R2 不联网，不标记已验证。

## Source Queue

| title | source_type | url_or_citation | why_read | related_lessons | required_scope | after_reading | enters_assessment | source_validated_at | known_uncertainties |
|---|---|---|---|---|---|---|---|---|---|
| 沪深北交易所交易规则 | official | sse.com.cn / szse.cn / bse.cn，待联网核验具体页面 | 用官方规则校准订单类型、竞价、价格时间优先和交易时段 | QF04 lesson 01-04 | 限价申报、市价申报、集合竞价、连续竞价、成交原则 | 能把微观结构直觉落到 A 股可交易制度上 | yes | pending | 不同市场和品种订单类型、申报数量、时段可能不同 |
| 交易所投资者教育材料 | official | 交易所投资者教育栏目，待联网核验具体页面 | 为非高频学习者提供可读的机制解释 | QF04 lesson 01-03 | 盘口、竞价、涨跌停、异常交易风险提示 | 能把订单簿和流动性解释成学习者能观察的现象 | no | pending | 材料版本和表述深度不稳定 |
| QF02 A 股规则真值表 | internal | `courses/Phase-A/Quant Foundations 量化地基/QF02-执行现实/A股硬规则速查表.md` | 避免 QF04 重复维护 T+1、涨跌停、时段、停牌事实 | QF04 lesson 01-04 | 只引用已经核验或待核验的规则字段，不复制成新真值表 | 能说明 A 股规则如何改变成交损耗和流动性风险 | yes | pending | QF02 目前也未联网核验，不能视为官方事实 |

## Notes

- QF04 不维护独立 A 股规则真值表。
- 任何规则事实都回链 QF02；本课只解释交易者视角下的机制含义。

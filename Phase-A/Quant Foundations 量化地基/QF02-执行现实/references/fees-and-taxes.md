# QF02 Fees And Taxes Handoff

> 用途：保持 QF02 与交易费用来源一致。费用教学由 QF01 Lesson 03 承担；QF02 只登记哪些费用事实会影响策略可行性筛。

## Fee-Related Rule Cards

| title | source_type | url_or_citation | why_read | related_lessons | required_scope | after_reading | enters_assessment | source_validated_at | known_uncertainties |
|---|---|---|---|---|---|---|---|---|---|
| 印花税与交易税费口径 | official | 财政部/税务总局/交易所资料，待联网核验 | 高换手策略可行性筛需要知道卖出侧税费是否仍采用课程口径 | lesson-05 | 当前税率、生效日期、适用品种、单边/双边 | 能判断一个高换手想法是否需要先交给 SV01 做成本敏感性 | no | pending | 税率政策可能调整，旧教程数字风险高 |
| 过户费与登记结算费用 | official | 中国结算收费标准，待联网核验 | 费用属于执行现实的一部分，但不在 QF02 重讲 | lesson-05 | 当前收费标准、计费基数、双边/单边 | 能把费用核验需求路由到 QF01/SV01/TCA01 | no | pending | 收费标准和账单展示口径可能不同 |
| 券商佣金和最低佣金 | official/docs | 学员券商费率说明，待自行核验 | 个人账户成本会改变小额交易和高换手想法的可行性 | lesson-05 | 佣金费率、最低佣金、是否含规费 | 能识别“用默认万三成本”可能不适合个人账户 | no | 待联网核验 | 券商与账户差异大 |

## Canonical Owner

- 费用结构教学：QF01 `references/fees-and-taxes.md`。
- 回测成本建模：SV01。
- 成交后费用拆解和 TCA：TCA01 / EX02。

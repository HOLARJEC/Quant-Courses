# RM02 Math Reading Path

> R2 skeleton。RM02 只把数学结论落成交易动作；推导回 RM01。

## 1. Local Path

| 顺序 | local_anchor | why_read | after_reading | enters_assessment |
|---:|---|---|---|---|
| 1 | `courses/Phase-A/Risk Management 风险管理/RM01-风险数学与资金曲线/lessons/L1-破产风险与回撤数学.md` | 理解为什么单笔风险必须受限 | 能解释 1% 法则的生存动机 | yes |
| 2 | `courses/Phase-A/Risk Management 风险管理/RM02-仓位止损与资金管理/lessons/L2-仓位管理与1%法则.md` | 从亏损上限倒推股数 | 能计算股数、占用、最坏亏损 | yes |
| 3 | `courses/Phase-A/Risk Management 风险管理/RM02-仓位止损与资金管理/lessons/L3-凯利公式与期望值.md` | 把 EV / Kelly 用成仓位上限 | 能执行 Kelly 与 1% 法则取小 | yes |
| 4 | `courses/Phase-A/Risk Management 风险管理/RM02-仓位止损与资金管理/lessons/L4-止损体系与ATR.md` | 把止损距离转为每股风险 | 能用 ATR/技术位倒推仓位 | yes |
| 5 | `courses/Phase-A/Risk Management 风险管理/RM02-仓位止损与资金管理/lessons/L9-账户级资金管理与组合热度.md` | 把单笔风险汇总到账户层 | 能计算 portfolio heat | yes |

## 2. External Candidate References

| title | source_type | url_or_citation | why_read | related_lessons | required_scope | after_reading | enters_assessment | source_validated_at | known_uncertainties |
|---|---|---|---|---|---|---|---|---|---|
| Trade Your Way to Financial Freedom | book | Van K. Tharp, citation pending | position sizing / R 倍数候选来源 | L2/L3 | position sizing 相关章节，待核验 | 能把 R 倍数接到仓位题 | no | pending | 版本与术语待核验 |
| Way of the Turtle | book | Curtis Faith, citation pending | ATR 仓位、组合热度候选来源 | L4/L9 | ATR、heat、加仓章节，待核验 | 能列出动作层风控变量 | no | pending | 章节、历史规则细节待核验 |
| Trading for a Living | book | Alexander Elder, citation pending | 账户级风险预算候选来源 | L6/L9 | 账户风险规则章节，待核验 | 能描述熔断规则格式 | no | pending | 版本、规则口径待核验 |

## 3. Boundary

- RM02 可以使用 Kelly 结论，但不重推 `E[log]`。
- RM02 可以设计数值规则，但不得把待核验外部规则写成官方事实。

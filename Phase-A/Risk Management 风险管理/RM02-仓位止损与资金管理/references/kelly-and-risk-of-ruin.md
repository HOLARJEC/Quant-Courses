# Kelly and Risk of Ruin in RM02

> R2 skeleton。本文限定“数学结论如何进入动作层”，不新增推导。

## 1. Allowed Use In RM02

| concept | allowed_action | local_anchor | source_validated_at |
|---|---|---|---|
| EV | 判断策略是否值得分配风险预算 | `lessons/L3-凯利公式与期望值.md` | pending |
| Kelly / fractional Kelly | 作为仓位上限，与 1% 法则取小 | `lessons/L3-凯利公式与期望值.md` | pending |
| Risk of ruin | 解释为什么降低单笔风险占比 | `courses/Phase-A/Risk Management 风险管理/RM01-风险数学与资金曲线/lessons/L1-破产风险与回撤数学.md` | pending |
| Drawdown math | 触发降挡、暂停、复盘 | `lessons/L9-账户级资金管理与组合热度.md` | pending |

## 2. Do Not Do Here

- 不重推 Kelly 公式。
- 不把简化 ruin 公式当作真实交易的已验证概率。
- 不声称任何外部书籍、规则、API 已核验。

## 3. Assessment Hooks

- 同一交易必须能同时算出 1% 法则股数与 Kelly 上限股数。
- 最终仓位取更保守者，并复核最坏亏损。
- 若参数不确定，题目默认要求写出 `known_uncertainties`。

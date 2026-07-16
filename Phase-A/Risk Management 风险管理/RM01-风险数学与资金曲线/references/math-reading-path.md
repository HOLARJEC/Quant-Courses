# RM01 Math Reading Path

> R2 skeleton。只按本地 lesson/syllabus 建阅读顺序；外部资料均为候选，`source_validated_at: pending`。

## 1. 先读本地锚点

| 顺序 | local_anchor | why_read | after_reading | enters_assessment |
|---:|---|---|---|---|
| 1 | `courses/Phase-A/Risk Management 风险管理/RM01-风险数学与资金曲线/lessons/L1-破产风险与回撤数学.md` | 建立回撤、连亏、risk of ruin 的生存直觉 | 能手算回撤回本率、MDD、连亏影响 | yes |
| 2 | `courses/Phase-A/Risk Management 风险管理/RM01-风险数学与资金曲线/lessons/L7-期望值与几何增长.md` | 把 EV、算术/几何平均、波动拖累串起来 | 能解释正 EV 为什么仍可能复利亏损 | yes |
| 3 | `courses/Phase-A/Risk Management 风险管理/RM01-风险数学与资金曲线/lessons/L8-凯利公式的数学推导.md` | 从 `E[log]` 推导 Kelly | 能推出 `f*=(bp-q)/b` 并画增长率曲线 | yes |

## 2. 外部候选阅读

| title | source_type | url_or_citation | why_read | related_lessons | required_scope | after_reading | enters_assessment | source_validated_at | known_uncertainties |
|---|---|---|---|---|---|---|---|---|---|
| The Mathematics of Money Management | book | Ralph Vince, citation pending | Kelly / optimal f 候选来源 | L8 | Kelly、optimal f 相关章节，待核验 | 能区分数学最优与实盘约束 | no | pending | 版本、章节、适用边界待联网核验 |
| The Kelly Capital Growth Investment Criterion | book/paper | Edward O. Thorp 等，citation pending | Kelly 原典候选来源 | L8 | capital growth criterion 核心章节，待核验 | 能说明 Kelly 的目标函数和限制 | no | pending | 具体论文、出版信息待联网核验 |
| Trade Your Way to Financial Freedom | book | Van K. Tharp, citation pending | R 倍数与 EV 交易语言候选来源 | L7 | R-multiple / expectancy 章节，待核验 | 能把金额 EV 转换成 R 倍数 | no | pending | 版本、术语口径待联网核验 |

## 3. 阅读边界

- 本课只讲数学原因：EV、几何增长、Kelly 推导、risk of ruin、资金曲线统计。
- 买多少股、止损设哪、半 Kelly 如何与 1% 法则共存，交给 RM02。
- 外部资料不得写成“已核验来源”，直到 R3/R4 联网复核。

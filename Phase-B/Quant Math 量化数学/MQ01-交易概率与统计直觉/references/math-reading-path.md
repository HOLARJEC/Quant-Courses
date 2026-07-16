# MQ01 Math Reading Path

> R2 skeleton。MQ01 是直觉课，不做测度论，不替代 SV02 的正式检验流程。

## 1. Local Anchors

| 顺序 | local_anchor | why_read | after_reading | enters_assessment |
|---:|---|---|---|---|
| 1 | `courses/Phase-B/Quant Math 量化数学/MQ01-交易概率与统计直觉/syllabus.md` | 固定课程边界 | 能说明 MQ01 与 MQ02/RM01/SV02 的分工 | yes |
| 2 | `courses/Phase-A/Risk Management 风险管理/RM01-风险数学与资金曲线/lessons/L7-期望值与几何增长.md` | EV 与几何增长的本地依据 | 能用 R 倍数算 EV | yes |
| 3 | `courses/Phase-A/Risk Management 风险管理/RM01-风险数学与资金曲线/lessons/L1-破产风险与回撤数学.md` | risk of ruin 与连亏直觉 | 能解释正 EV 也会因过度下注出局 | yes |
| 4 | `courses/Phase-A/Risk Management 风险管理/RM01-风险数学与资金曲线/lessons/L8-凯利公式的数学推导.md` | Kelly 数学目标函数 | 能把 Kelly 视为概率下注问题 | yes |

## 2. Topic Sequence

| module | scope | output |
|---|---|---|
| Probability basics | 概率、条件概率、独立性、抽样偏差 | 交易概率速算题 |
| EV and odds | 胜率、赔率、盈亏比、R 倍数 | 正/负期望判断 |
| Bayes update | 先验、似然、后验，交易事件更新 | Bayes 更新表 |
| Kelly / ruin | 下注比例、连亏、过度下注 | Kelly / 1% 对照题 |
| Small-sample traps | 赌徒谬误、幸存者偏差、过度自信 | 小样本自欺清单 |

## 3. External Candidate References

| title | source_type | url_or_citation | why_read | related_lessons | required_scope | after_reading | enters_assessment | source_validated_at | known_uncertainties |
|---|---|---|---|---|---|---|---|---|---|
| Probability textbook candidate | book | citation pending | 概率与 Bayes 的标准表述 | all | 条件概率、Bayes 章节 | 能写出 Bayes 表格 | no | pending | 具体书目由后续核验决定 |
| Kelly source candidate | paper/book | citation pending | Kelly 与下注规模原典 | Kelly / ruin | capital growth 相关章节 | 能连接 Kelly 与 EV | no | pending | 来源与章节待核验 |

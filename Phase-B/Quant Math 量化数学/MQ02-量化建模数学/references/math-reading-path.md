# MQ02 Math Reading Path

> R2 skeleton。MQ02 是应用建模数学，不替代策略课，也不做 Phase C 随机微积分。

## 1. Local Anchors

| 顺序 | local_anchor | why_read | after_reading | enters_assessment |
|---:|---|---|---|---|
| 1 | `courses/Phase-B/Quant Math 量化数学/MQ02-量化建模数学/syllabus.md` | 固定 MQ02 边界 | 能说明 MQ02 与 MQ01/SV02/SD02 的分工 | yes |
| 2 | `courses/Phase-B/Quant Math 量化数学/MQ01-交易概率与统计直觉/syllabus.md` | 概率与 EV 前置 | 能把概率直觉接到建模假设 | yes |
| 3 | `courses/Phase-A/Strategy Validation 策略验证/SV02-统计检验与显著性/syllabus.md` | 显著性与检验边界 | 能说明回归结果为何需要检验 | yes |

## 2. Topic Sequence

| module | scope | downstream |
|---|---|---|
| Linear algebra for returns | 向量、矩阵、暴露、协方差 | SD02 / SD03 |
| Regression | OLS、残差、标准误、共线性、正则化 | SD02 / SV05 |
| Time series | 平稳性、自相关、滞后、结构突变、协整直觉 | SV03 / SD05 |
| Optimization | 均值-方差、约束、风险预算、输入误差 | SD03 / RM03 |
| Monte Carlo / bootstrap | 稳健性、路径模拟、置信区间直觉 | SV02 / SV03 |

## 3. External Candidate References

| title | source_type | url_or_citation | why_read | related_lessons | required_scope | after_reading | enters_assessment | source_validated_at | known_uncertainties |
|---|---|---|---|---|---|---|---|---|---|
| statsmodels documentation | docs | url pending | 回归与时间序列 API 候选来源 | regression/time series | OLS、diagnostics、time series docs，待核验 | 能列出 API 输入输出 | no | pending | 版本与参数默认值待核验 |
| scipy documentation | docs | url pending | 优化 API 候选来源 | optimization | optimize 相关 docs，待核验 | 能说明约束优化输入 | no | pending | 版本与接口待核验 |
| scikit-learn documentation | docs | url pending | 正则化与交叉验证 API 候选来源 | regression | linear models / model selection，待核验 | 能区分训练与验证 | no | pending | 版本与默认值待核验 |
| Time series textbook candidate | book | citation pending | 平稳性、自相关、协整候选来源 | time series | 章节待核验 | 能写模型假设清单 | no | pending | 具体书目待选 |

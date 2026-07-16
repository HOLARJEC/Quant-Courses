---
course: MQ02
doc: notebook-roadmap
source_validated_at: pending / 待联网核验
---

# MQ02 Notebook Roadmap

> 当前不创建 executable `.ipynb`。本路线只定义未来 notebook 的输入、输出、假设单元格和验收标准；数据源、包 API、教材出处全部 `pending / 待联网核验`。

## 1. Common Practice Dataset

未来 notebook 应优先使用同一份本地收益率表贯穿五节课，避免每个主题换一套口径。

| field | meaning | validation status |
|---|---|---|
| `date` | 交易或观测日期 | pending / 待联网核验 |
| `asset_id` | 资产标识 | pending / 待联网核验 |
| `return` | 单期收益率 | pending / 待联网核验 |
| `factor_1`, `factor_2` | 示例因子或手工构造解释变量 | pending / 待联网核验 |
| `weight` | 组合权重 | pending / 待联网核验 |

最小可接受替代：手工构造的小型收益矩阵，用于教学演示；必须在 notebook 顶部说明它不是市场事实。

## 2. Notebook Sequence

| notebook | related_lesson | purpose | inputs | outputs | required assumption cell | source_validated_at |
|---|---|---|---|---|---|---|
| `returns-matrix-and-covariance.ipynb` | Lesson 01 | 把收益、权重、协方差写成矩阵 | returns table, weights | `Rw`, `Sigma`, `w^T Sigma w` | 收益口径、缺失值处理、权重约束 | pending / 待联网核验 |
| `ols-diagnostics.ipynb` | Lesson 02 | 最小回归与诊断 | `y`, `X` | coefficients, residuals, diagnostics checklist | 目标变量可得时间、解释变量可得时间、泄漏边界 | pending / 待联网核验 |
| `time-series-split-and-autocorr.ipynb` | Lesson 03 | 演示时序切分与自相关 | return series | split table, `corr(r_t, r_{t-1})`, leakage notes | train/validation/test 日期边界、结构突变假设 | pending / 待联网核验 |
| `mean-variance-sensitivity.ipynb` | Lesson 04 | 展示优化器对输入误差敏感 | `mu`, `Sigma`, constraints | weights, concentration, sensitivity table | 目标函数、约束、失败条件 | pending / 待联网核验 |
| `bootstrap-and-monte-carlo.ipynb` | Lesson 05 | 对比重采样与路径模拟 | returns, assumptions, seed | statistic distribution, path distribution, tail metrics | 分布、相关性、样本长度、seed、失败条件 | pending / 待联网核验 |

## 3. Notebook Cell Contract

每个 notebook 至少包含以下单元：

1. `模型假设`：列出输入、时间边界、公式和不可核验点。
2. `数据检查`：说明字段、缺失、异常值和是否为手工数据。
3. `公式实现`：用课程公式实现核心计算，不只调用黑箱函数。
4. `诊断输出`：输出表格或图，但必须配文字解释。
5. `常见误区`：对应 lesson 中的误区至少列三条。
6. `验收结论`：明确 Go / Needs Review / No-Go，并说明原因。
7. `来源核验`：保留 `source_validated_at: pending / 待联网核验`，直到完成联网核验。

## 4. Acceptance

- 至少一个 notebook 使用同一份收益率数据贯穿回归、协方差、优化、bootstrap。
- 每个 notebook 要有“模型假设”单元格，不能只给代码输出。
- 涉及 statsmodels / scipy / scikit-learn / numpy / pandas 的 API 参数、默认值、版本差异必须保持 `source_validated_at: pending / 待联网核验`。
- 优化 notebook 不只给最优权重，还要给输入扰动后的敏感性表。
- Bootstrap / Monte Carlo notebook 不只给均值，还要给分位数、尾部或失败路径统计。
- 如果本地数据和依赖未固定，不创建 executable `.ipynb`。

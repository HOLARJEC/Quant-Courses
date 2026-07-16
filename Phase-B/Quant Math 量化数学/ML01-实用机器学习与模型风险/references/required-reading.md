---
course: ML01
doc: required-reading
source_validated_at: pending / 待联网核验
---

# ML01 Required Reading Skeleton

> 本文件只建立阅读契约，不声称外部资料、章节、论文或工具事实已核验。所有条目的 `source_validated_at` 均为 `pending / 待联网核验`。

## Reference Entries

### financial machine learning validation discipline

| field | value |
|---|---|
| title | Financial machine learning validation discipline |
| source_type | book / paper |
| url_or_citation | Marcos Lopez de Prado, financial ML related material; exact edition/chapter pending / 待联网核验 |
| why_read | Understand why random K-fold, overlapping labels, data snooping, purging and embargo matter in financial time series. |
| related_lessons | L2, L3 |
| required_scope | Label overlap, purging, embargo, backtest overfitting, validation discipline. |
| after_reading | Explain when a time split still leaks information and how to document the correction. |
| enters_assessment | yes |
| source_validated_at | pending / 待联网核验 |
| known_uncertainties | Exact citation, chapter names, terminology and beginner-safe implementation details. |

### model evaluation and calibration

| field | value |
|---|---|
| title | Model evaluation, calibration and inspection documentation |
| source_type | docs |
| url_or_citation | scikit-learn or project-approved equivalent docs; exact URL/API pending / 待联网核验 |
| why_read | Keep accuracy, AUC, calibration, feature importance and inspection outputs from being misused as trading proof. |
| related_lessons | L1, L3 |
| required_scope | Train/test split, cross-validation, classification/regression metrics, calibration, permutation importance or equivalent inspection tools. |
| after_reading | Write a model evaluation report that separates predictive metrics from tradable edge. |
| enters_assessment | yes |
| source_validated_at | pending / 待联网核验 |
| known_uncertainties | API names, default behavior, version differences, calibration method details. |

### statistical learning baseline

| field | value |
|---|---|
| title | Statistical learning baseline reading |
| source_type | book / course notes |
| url_or_citation | Elements of Statistical Learning or equivalent; exact edition/chapter pending / 待联网核验 |
| why_read | Build intuition for linear models, regularization, trees and bias/variance before adding complex models. |
| related_lessons | L1, L3 |
| required_scope | Baseline model, regularization, overfit, cross-validation, model complexity. |
| after_reading | Justify why a complex model beats a simple baseline after costs and risk controls. |
| enters_assessment | no |
| source_validated_at | pending / 待联网核验 |
| known_uncertainties | Exact sections and which examples are appropriate for financial time series. |

### model risk management

| field | value |
|---|---|
| title | Model risk and monitoring references |
| source_type | official / paper / internal |
| url_or_citation | Regulatory, institutional or internal model risk references; exact source pending / 待联网核验 |
| why_read | Convert research metrics into production gates, monitoring thresholds and retirement rules. |
| related_lessons | L3 |
| required_scope | Model inventory, validation, monitoring, override, periodic review, retirement. |
| after_reading | Draft上线 / 观察 / 降级 / 停用 rules that can be audited. |
| enters_assessment | yes |
| source_validated_at | pending / 待联网核验 |
| known_uncertainties | Applicability to personal learning environment and current regulatory wording. |

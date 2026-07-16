---
course: ML01
doc: tool-docs
source_validated_at: pending / 待联网核验
---

# ML01 Tool Docs Skeleton

> API/tool facts are pending validation. Do not rely on function names, defaults, return fields or package behavior until verified in the local environment and official docs.

## Reference Entries

### tabular modeling toolkit

| field | value |
|---|---|
| title | scikit-learn model selection, metrics, calibration and inspection docs |
| source_type | docs |
| url_or_citation | 待联网核验 |
| why_read | Define a reproducible baseline, time-aware validation wrapper, metrics table and calibration check. |
| related_lessons | L1, L2, L3 |
| required_scope | Pipelines, preprocessing, train/test split, cross-validation, metrics, calibration, feature inspection. |
| after_reading | State which APIs are used, which defaults are overridden and which outputs enter assessment. |
| enters_assessment | yes |
| source_validated_at | pending / 待联网核验 |
| known_uncertainties | Version behavior, scorer names, calibration defaults, inspection method availability. |

### data manipulation toolkit

| field | value |
|---|---|
| title | pandas / numpy time-series and tabular processing docs |
| source_type | docs |
| url_or_citation | 待联网核验 |
| why_read | Avoid accidental future information in rolling windows, joins, fills, ranks and resampling. |
| related_lessons | L2 |
| required_scope | Rolling windows, groupby, shifting, joins, asof joins, missing value handling, ranking. |
| after_reading | Document every transformation with its input timestamp and output availability timestamp. |
| enters_assessment | yes |
| source_validated_at | pending / 待联网核验 |
| known_uncertainties | Default window closure, sort requirements, timezone behavior, missing value defaults. |

### statistical diagnostics toolkit

| field | value |
|---|---|
| title | statsmodels / scipy or equivalent diagnostics docs |
| source_type | docs |
| url_or_citation | 待联网核验 |
| why_read | Add uncertainty estimates, calibration diagnostics and rolling model checks without overstating precision. |
| related_lessons | L3 |
| required_scope | Rolling statistics, regression diagnostics, confidence intervals, drift or stability checks. |
| after_reading | Identify which diagnostics are descriptive and which can support a gate decision. |
| enters_assessment | no |
| source_validated_at | pending / 待联网核验 |
| known_uncertainties | API availability, assumptions, small-sample behavior, financial time-series suitability. |

## Local Verification Checklist

- [ ] Record package name and version.
- [ ] Run a tiny fixture that proves train/test split order is preserved.
- [ ] Verify rolling and shifting conventions on a 5-row toy table.
- [ ] Verify metric direction: higher-is-better, lower-is-better or signed cost.
- [ ] Save any changed API behavior into the model evaluation report.

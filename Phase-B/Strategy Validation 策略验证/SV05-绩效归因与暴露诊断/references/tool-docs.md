# SV05 Tool Docs Skeleton

> API/data-source facts are pending validation. SV05 is draft-phase scaffolding.

## Reference Entries

### statsmodels regression attribution

| field | value |
|---|---|
| title | statsmodels OLS / robust covariance for performance attribution |
| source_type | docs |
| url_or_citation | 待联网核验 |
| why_read | Estimate market, industry, style, and residual alpha exposure while reusing SV02 significance standards. |
| related_lessons | syllabus sections 5-7 |
| required_scope | Regression setup, factor matrix alignment, robust standard errors, residual interpretation. |
| after_reading | Produce an attribution table with coefficient, t-stat, p-value, and caveat. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Exact APIs, covariance choice, multicollinearity diagnostics, factor construction. |

### pandas exposure and holdings joins

| field | value |
|---|---|
| title | pandas portfolio exposure calculations |
| source_type | docs / internal |
| url_or_citation | 待联网核验 |
| why_read | Join positions, returns, industry tags, and style factors into a consistent exposure table. |
| related_lessons | syllabus sections 5-7 |
| required_scope | Weighted exposure aggregation, date alignment, missing factor values, turnover links. |
| after_reading | Build a time-varying exposure matrix without silent look-ahead. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Field names, factor source timing, industry classification history. |

### visualization stack

| field | value |
|---|---|
| title | Exposure heatmap and attribution chart tooling |
| source_type | docs |
| url_or_citation | 待联网核验 |
| why_read | Standardize charts used in SV05 reports and CAP01 dossiers. |
| related_lessons | syllabus sections 5-7 |
| required_scope | Heatmaps, stacked attribution bars, rolling coefficient plots, drawdown contribution plots. |
| after_reading | Choose a minimal chart set that supports diagnosis without decorative noise. |
| enters_assessment | no |
| source_validated_at | pending |
| known_uncertainties | Library choices and visual style are not fixed in the draft syllabus. |

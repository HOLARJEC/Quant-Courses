# SV03 Tool Docs Notes

> API/tool facts are pending validation. Keep entries as draft scaffolding until official docs are checked.

## Reference Entries

### walk-forward engine

| field | value |
|---|---|
| title | Walk-forward analysis implementation notes |
| source_type | internal / docs |
| url_or_citation | 待联网核验 |
| why_read | Define rolling, anchored, and expanding validation windows before implementation. |
| related_lessons | syllabus sections 5-7 |
| required_scope | Window generation, train/test separation, parameter refit schedule, fold-level reports. |
| after_reading | Produce a fold table that can call SV01 backtests and SV02 significance checks. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Exact window conventions, benchmark persistence, fold aggregation rules. |

### purged and embargo time-series CV

| field | value |
|---|---|
| title | Purged / embargo cross-validation references |
| source_type | paper / book / article |
| url_or_citation | 待联网核验 |
| why_read | Prevent leakage when labels overlap or features see nearby future information. |
| related_lessons | syllabus sections 5-7 |
| required_scope | Purging, embargo period, overlap, why random K-fold is invalid for financial time series. |
| after_reading | Explain the contrast between random K-fold and time-respecting validation. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Citation, exact definitions, parameter choices, beginner implementation scope. |

### rolling diagnostics

| field | value |
|---|---|
| title | pandas/statsmodels rolling statistics and breakpoint diagnostics |
| source_type | docs / paper |
| url_or_citation | 待联网核验 |
| why_read | Diagnose changing Sharpe, alpha, beta, and parameter stability across regimes. |
| related_lessons | syllabus sections 5-7 |
| required_scope | Rolling mean/volatility/Sharpe, rolling regression, structural-break intuition. |
| after_reading | Mark suspected edge-decay periods without overstating causal explanations. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | API details, breakpoint-test selection, small-sample reliability. |

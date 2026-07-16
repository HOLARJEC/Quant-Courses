# SV04-lite Tool Docs Skeleton

> API and package facts are pending validation. Verify locally before writing executable examples.

## Reference Entries

### pandas event-time alignment

| field | value |
|---|---|
| title | pandas date alignment and window extraction |
| source_type | docs |
| url_or_citation | 待联网核验 |
| why_read | Implement estimation/event windows around market-knowable dates without silent calendar mistakes. |
| related_lessons | L1, L3 |
| required_scope | DatetimeIndex alignment, reindexing to trading days, joins, groupby, relative-day labels. |
| after_reading | Build a window table that exposes missing days, non-trading dates, and insufficient history. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Non-trading-day handling, timezone/date granularity, local trading-calendar source. |

### statsmodels OLS for market model

| field | value |
|---|---|
| title | statsmodels OLS market-model implementation |
| source_type | docs |
| url_or_citation | 待联网核验 |
| why_read | Estimate normal returns with alpha/beta on the estimation window. |
| related_lessons | L2 |
| required_scope | `OLS`, constant term, fitted parameters, prediction on event window. |
| after_reading | Explain how estimated normal return differs from realized return before computing AR. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | API signatures, missing-data handling, robust covariance if used later. |

### scipy / SV02 significance tools

| field | value |
|---|---|
| title | scipy.stats and SV02 significance wrappers for CAR samples |
| source_type | docs / internal |
| url_or_citation | 待联网核验; SV02 references |
| why_read | Avoid inventing a separate event-study significance standard. |
| related_lessons | L4 |
| required_scope | One-sample tests, confidence intervals, multiple-testing caveats, sample-size caveats. |
| after_reading | Produce a CAR verdict that references SV02 checklist fields. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Test choice, one-sided/two-sided convention, dependence across events, overlap handling. |

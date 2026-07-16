# DE01 Data Sources Skeleton

> R2 scope: local-course-derived source inventory only. No internet validation has been performed.

## Validation Policy

- `source_validated_at`: pending for every external, official, API, ToS, or rule fact.
- Do not treat API names, field names, units, or availability as validated until `api-validation-log.md` records a fresh check.
- Local lesson claims are learning context, not external source validation.

## Candidate Sources

| source | source_type | local_course_use | related_lessons | required_scope | source_validated_at | known_uncertainties |
|---|---|---|---|---|---|---|
| AKShare | docs/API | A-share daily OHLCV, stock list, trade calendar candidates | L1, L2 | Function names, parameters, returned columns, units, rate limits, ToS | pending | API names and column order can change; lessons contain version-specific claims that need recheck |
| Project `data/fetcher.py` Eastmoney wrapper | internal/API wrapper | Daily OHLCV path and sample-data boundary | L1-L4, lab01 | Upstream endpoint behavior, fallback behavior, attrs such as `is_real` | pending | Wrapper behavior must be checked against current code before use |
| pandas / Parquet stack | docs | Time index, cleaning, storage, loading | L2, L4 | DatetimeIndex handling, dtype preservation, Parquet engine behavior | pending | Library versions in lessons are not validated here |
| mplfinance | docs | Candlestick visualization and A-share color style | L3, L4 | Required column contract, style behavior, non-trading display | pending | Package API and default behavior need local version check |

## Entry Template

| field | value |
|---|---|
| title |  |
| source_type | official/docs/API/internal |
| url_or_citation | pending |
| why_read |  |
| related_lessons |  |
| required_scope |  |
| after_reading |  |
| enters_assessment | yes/no |
| source_validated_at | pending |
| known_uncertainties |  |

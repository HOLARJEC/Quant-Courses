# SV01 Tool Docs Skeleton

> R2 skeleton only. External/tool API facts are not validated yet.

## Reference Entries

### backtesting.py core API

| field | value |
|---|---|
| title | backtesting.py documentation: `Backtest`, `Strategy`, `bt.run`, `bt.optimize` |
| source_type | docs |
| url_or_citation | 待联网核验 |
| why_read | Align SV01 examples with the actual event-driven backtest API and stats output. |
| related_lessons | L2, L4, L5, L6 |
| required_scope | Data format, strategy lifecycle, orders, commission/spread, optimization, stats fields. |
| after_reading | Explain which API assumptions are safe to teach and which need live code verification. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Version, defaults, commission/spread semantics, stats field names, plotting behavior. |

### pandas / numpy return-series operations

| field | value |
|---|---|
| title | pandas and numpy docs for time series, returns, rolling windows, vector operations |
| source_type | docs |
| url_or_citation | 待联网核验 |
| why_read | Support metric calculation, IS/OOS slicing, drawdown curves, and benchmark alignment. |
| related_lessons | L1, L3, L4, labs |
| required_scope | DatetimeIndex alignment, pct_change, cumprod, rolling, resample, missing data behavior. |
| after_reading | Identify the minimal data-contract checks before a return series enters SV01 analysis. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | API edge cases around calendar gaps, missing values, dtype coercion, and resampling. |

### local project data adapter

| field | value |
|---|---|
| title | DE01 clean data contract for SV01 backtests |
| source_type | internal |
| url_or_citation | `DE01` local lessons and labs |
| why_read | Avoid inventing backtest input fields beyond the course's local data contract. |
| related_lessons | L2, L6 |
| required_scope | OHLCV column names, adjustment status, trading calendar, benchmark series. |
| after_reading | State which assumptions must be checked before comparing strategy and benchmark. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Local implementation may change; external market-data rules still need validation. |

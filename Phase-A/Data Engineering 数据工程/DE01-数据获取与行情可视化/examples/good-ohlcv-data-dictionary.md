---
course: DE01-数据获取与行情可视化
artifact: good-ohlcv-data-dictionary
status: example
source_validated_at: 待联网核验
---

# Good Example: OHLCV Data Dictionary

> 用途：展示一份合格的行情数据字典应该怎样写。示例中的 API、字段、版本、数据供应商和市场规则事实均为 `pending / 待联网核验`，不得当成已核验事实引用。

## 1. Dataset Card

| item | value |
|---|---|
| dataset_id | `de01_ohlcv_600519_daily_2024_hfq_example` |
| symbol | `600519` |
| market | A 股；交易制度、涨跌停、停复牌规则 `pending / 待联网核验` |
| frequency | daily |
| date_range | `2024-01-01` to `2024-12-31` |
| source | `akshare.stock_zh_a_hist` candidate API；API 名称、参数和字段 `pending / 待联网核验` |
| data_vendor | akshare wrapper / upstream vendor unknown；数据供应商和 ToS `pending / 待联网核验` |
| version | akshare / pandas / Python 版本记录应来自本地 `pip freeze`；示例版本事实 `pending / 待联网核验` |
| adjust | `hfq` for research return series; raw price required for execution replay |
| pulled_at | `2026-07-12T10:35:00+08:00` |
| source_validated_at | `待联网核验` |
| source_validated_by | not yet validated |
| consumer | DE01 L2 validation, DE02 asset gate, SV01 backtest input |

## 2. Field Dictionary

| field | meaning | type | unit_or_basis | available_time | validation_rule | source_validated_at |
|---|---|---|---|---|---|---|
| `date` | trading date index | date | exchange trading calendar; calendar source pending | after daily bar publication | unique, sorted ascending, no duplicate index | 待联网核验 |
| `open` | daily open price | float | adjusted price under `adjust=hfq`; raw screen price not implied | after daily bar publication | `low <= open <= high`, positive | 待联网核验 |
| `high` | daily high price | float | same adjustment basis as `open` | after daily bar publication | `high >= open`, `high >= close`, positive | 待联网核验 |
| `low` | daily low price | float | same adjustment basis as `open` | after daily bar publication | `low <= open`, `low <= close`, positive | 待联网核验 |
| `close` | daily close price | float | adjusted close under `adjust=hfq` | after daily bar publication | `low <= close <= high`, positive | 待联网核验 |
| `volume` | trading volume | numeric | unit pending; do not assume shares or hands before source check | after daily bar publication | non-negative; never forward-fill through suspension | 待联网核验 |
| `amount` | turnover amount | numeric | currency unit pending | after daily bar publication | non-negative; cross-check rough scale with price * volume only after unit validation | 待联网核验 |
| `pct_change` | source-provided daily change | float | percent vs decimal pending | after daily bar publication | do not mix with computed returns until unit is confirmed | 待联网核验 |
| `turnover` | source-provided turnover rate | float | float-share basis pending | after daily bar publication | optional for research; requires source definition | 待联网核验 |
| `is_real` | internal authenticity marker | boolean / attrs | `True` means not sample fallback | generation time | must be true before research use | 待联网核验 |

## 3. Adjustment And PIT Notes

- `adjust: hfq` is recorded because this example is intended for return research, not execution replay.
- Raw prices must be retained or recoverable when the question is "what could I actually trade at then?"
- `qfq` cache drift risk is acknowledged: historical qfq values may change when future corporate actions are incorporated; exact vendor behavior is `pending / 待联网核验`.
- PIT assumption: daily OHLCV is only available after the daily bar is observable. Signals must use a one-bar delay unless the strategy explicitly models intraday availability.
- Corporate action factors, trading calendar, suspension records, current-vs-historical universe membership, and delisting coverage remain `pending / 待联网核验`.

## 4. Required Validation Checks

| check | expected result | failure action |
|---|---|---|
| schema | required fields exist by name, not by column position | reject or quarantine |
| sort and uniqueness | `date` is ascending and unique | reject until fixed |
| OHLC identity | every row satisfies `low <= open/close <= high` | reject row batch; inspect mapping |
| positive prices | `open/high/low/close > 0` | reject |
| volume and amount | non-negative; units recorded as pending if unverified | quarantine if negative or silently filled |
| adjustment metadata | every file records `adjust`, `pulled_at`, `source`, `source_validated_at` | reject as undocumented |
| PIT metadata | field availability and signal lag are written down | reject for backtest use |
| source facts | API, field, version, vendor, market-rule facts marked pending until verified | do not promote to reference truth |

## 5. Known Uncertainties

```yaml
known_uncertainties:
  - akshare API function name, parameters, return fields, and version behavior: pending / 待联网核验
  - upstream data_vendor, redistribution rights, rate limits, and ToS: pending / 待联网核验
  - volume and amount units: pending / 待联网核验
  - adjustment algorithm for raw/qfq/hfq and factor drift behavior: pending / 待联网核验
  - A-share trading calendar, suspension handling, close formation, limit rules, and special-board rules: pending / 待联网核验
  - whether current symbol list includes delisted securities for historical research: pending / 待联网核验
```

## 6. Why This Is 合格

- It names the data source and `adjust`口径 instead of saying "downloaded from the internet".
- It records `pulled_at`, `source_validated_at`, and `known_uncertainties`, so future reviewers know what was and was not verified.
- It separates adjusted research prices from raw execution prices.
- It states PIT assumptions and warns that same-bar signals are not allowed without timing proof.
- It marks all unstable external facts as `pending / 待联网核验` instead of turning them into undocumented course truth.

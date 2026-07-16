# DE01 Data Dictionary Skeleton

> Scope: OHLCV, adjustment, trading-calendar, and visualization fields used by DE01. External/API facts are pending validation.

## Field Contract Draft

| canonical_field | local_meaning | expected_type | unit_or_basis | available_time | source_validated_at | notes |
|---|---|---|---|---|---|---|
| `date` | Trading date index | date/datetime | trading calendar date | after market data publication | pending | Confirm timezone and index normalization per source |
| `open` | Open price | numeric | price unit from source | after bar close for daily bar | pending | Validate raw vs adjusted basis |
| `high` | High price | numeric | price unit from source | after bar close for daily bar | pending | Must satisfy OHLC range checks |
| `low` | Low price | numeric | price unit from source | after bar close for daily bar | pending | Must satisfy OHLC range checks |
| `close` | Close price | numeric | price unit from source | after bar close for daily bar | pending | Backtest signal timing must avoid same-bar look-ahead |
| `volume` | Trading volume | numeric | unit pending validation | after bar close for daily bar | pending | Local lessons say "hand"; must be rechecked per source |
| `amount` | Turnover amount | numeric | currency unit pending validation | after bar close for daily bar | pending | Confirm whether adjusted or raw |
| `pct_change` | Daily return-like change from source | numeric | percent or decimal pending validation | after bar close for daily bar | pending | Do not mix percent and decimal without validation |
| `turnover` | Turnover rate from source | numeric | percent or decimal pending validation | after bar close for daily bar | pending | Requires source definition and float-share basis |
| `adjust` | Adjustment mode selector | enum/string | raw/qfq/hfq candidates | query-time parameter | pending | API values and semantics need validation |
| `is_real` | Data authenticity marker | boolean/attrs | internal metadata | generation time | pending | Check current project code before relying on it |

## Required Checks

- Schema: canonical fields exist before downstream use.
- Range: prices are positive and `low <= open/close <= high`.
- Completeness: missing trading days are explained as suspension, source gap, or calendar mismatch.
- Timing: daily bars are not usable for decisions before the bar is observable.

## Open Items

- Confirm per-source volume and amount units.
- Confirm exact adjusted-price semantics and whether factor drift affects cached data.
- Confirm fallback/sample data markers in current code.

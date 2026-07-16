---
course: DE02-数据资产治理
artifact: data-validation-report-example
status: example
source_validated_at: 待联网核验
---

# Data Validation Report Example

> 用途：展示 DE02 入库前的数据校验报告格式。示例不代表真实联网核验结果；API、字段、版本、数据供应商和市场规则事实均为 `pending / 待联网核验`。

## 1. Report Summary

| item | value |
|---|---|
| report_id | `de02_validation_600519_daily_2024_20260712_example` |
| asset_id | `daily_ohlcv/600519/2024/raw_plus_factor` |
| source | `akshare.stock_zh_a_hist` candidate API and local asset pipeline |
| data_vendor | pending / 待联网核验 |
| version | package, Python, pandas, and pipeline versions pending / 待联网核验 |
| symbol | `600519` |
| date_range | `2024-01-01` to `2024-12-31` |
| adjust | raw + factor stored; `hfq` view generated for research |
| as_of | `2026-07-12` |
| pulled_at | `2026-07-12T10:45:00+08:00` |
| generated_at | `2026-07-12T10:48:00+08:00` |
| source_validated_at | `待联网核验` |
| validator | local deterministic checks; no internet validation |
| verdict | Conditional Pass: usable for course exercise, not production truth |

## 2. Metadata Gate

| gate | status | evidence | failure mode if missing |
|---|---|---|---|
| source recorded | 合格 | `source` present, API facts marked pending | source drift cannot be diagnosed |
| adjust recorded | 合格 | raw + factor storage, `hfq` research view | missing adjustment/PIT assumptions contaminate returns |
| pulled_at recorded | 合格 | timestamp present | future replay cannot explain differences |
| source_validated_at recorded | 合格 | `待联网核验` | unverified vendor/API facts appear official |
| known_uncertainties recorded | 合格 | see section 6 | reviewers cannot price data risk |
| code version recorded | 合格 | commit hash should be captured by pipeline; exact hash pending in this example | asset cannot be reproduced |
| checksum recorded | 合格 | checksum field required; value omitted in teaching example | replay evidence missing |

## 3. Validation Results

| check | result | status | notes |
|---|---|---|---|
| schema | required OHLCV fields exist by canonical name | 合格 | field mapping still pending / 待联网核验 |
| index | DatetimeIndex, ascending, unique | 合格 | timezone convention pending / 待联网核验 |
| OHLC identity | no rows violate `low <= open/close <= high` | 合格 | catches field-order corruption |
| positive prices | no non-positive OHLC prices | 合格 | hard failure if violated |
| volume/amount | no negative volume or amount | 合格 | units pending / 待联网核验 |
| missing values | no null in required OHLCV fields | 合格 | suspension gaps require calendar alignment |
| calendar completeness | gaps checked against candidate trading calendar | 待联网核验 | trading calendar source and suspension semantics pending |
| adjustment replay | `hfq` view generated from raw + factor under `as_of` | 待联网核验 | factor source and algorithm pending |
| PIT universe | current symbol list not used as historical universe | 待联网核验 | delisted/security history coverage pending |
| source consistency | cross-source or re-pull comparison not performed | 不合格 | required before production use |
| is_real | sample/fallback marker must be true-real | 待联网核验 | current code path marker pending |

## 4. Failure Triage

| severity | condition | action |
|---|---|---|
| Blocker | `is_real` is false or absent | reject asset; do not feed downstream Agent |
| Blocker | missing `source`, `adjust`, `pulled_at`, or `source_validated_at` | reject asset as undocumented |
| Blocker | OHLC identity fails or prices are non-positive | reject and inspect field mapping/source |
| Blocker | qfq cache used as permanent truth without `as_of` or factor lineage | rebuild from raw + factor or mark unusable |
| Important | calendar gaps not classified as suspension/source gap/calendar mismatch | quarantine for manual review |
| Important | PIT universe or delisting coverage unknown | allow only with explicit bias warning |
| Important | volume/amount units unknown | forbid liquidity/capacity claims |
| Minor | optional fields such as `turnover` missing | document limitation; do not block OHLCV-only analysis |

## 5. Reviewer Notes

- This report is **合格 for classroom validation practice** because it records the source, `adjust`, `pulled_at`, `source_validated_at`, known uncertainties, and explicit pass/fail outcomes.
- This report is **not production-ready** because API facts, data vendor rights, field units, version behavior, market rules, trading calendar, factor algorithm, and PIT coverage are still `pending / 待联网核验`.
- Missing adjustment assumptions or missing PIT assumptions are treated as red-line failures for backtest consumption.
- Cross-source comparison or re-pull checksum comparison must be added before this asset can be promoted from exercise data to governed data asset.

## 6. Known Uncertainties

```yaml
known_uncertainties:
  - API signature, package version behavior, and returned field names: pending / 待联网核验
  - data vendor identity, redistribution rights, ToS, and rate limits: pending / 待联网核验
  - volume, amount, pct_change, turnover units and formulas: pending / 待联网核验
  - A-share trading calendar, suspension, price limit, close formation, and market-rule details: pending / 待联网核验
  - raw/qfq/hfq adjustment algorithm, factor source, and qfq drift behavior: pending / 待联网核验
  - delisted securities and historical universe membership coverage: pending / 待联网核验
  - is_real marker behavior in current local fetch path: pending / 待联网核验
```

## 7. Final Verdict

```text
verdict: Conditional Pass
allowed_use:
  - DE01/DE02 course exercise
  - local validation workflow demonstration
blocked_use:
  - production research dataset
  - SV01 backtest evidence
  - Agent input without additional source validation
required_before_promotion:
  - verify API, field, version, vendor, and market-rule facts online
  - add checksum evidence from two identical as_of queries
  - validate trading calendar and suspension handling
  - confirm PIT universe and delisting coverage
```

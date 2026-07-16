# DE01 API Validation Log

> No entries are validated in R2. Add a row only after a fresh local or online validation pass.

## Log

| date | validator | source/API | version_or_endpoint | validation_scope | result | source_validated_at | notes |
|---|---|---|---|---|---|---|---|
| pending | pending | AKShare | pending | Daily OHLCV function, columns, units, adjustment parameters | pending | pending | Must verify against current package/docs |
| pending | pending | Project `data/fetcher.py` wrapper | pending | Upstream endpoint, fallback behavior, returned schema, attrs | pending | pending | Must inspect and run current local code |
| pending | pending | mplfinance | pending | Required column names, color/style behavior, non-trading display | pending | pending | Must verify local installed version |
| pending | pending | pandas/Parquet stack | pending | DatetimeIndex, dtype preservation, read/write behavior | pending | pending | Must verify project environment |

## Required Evidence Per Validation

- Command or notebook used.
- Package version or endpoint URL.
- Raw returned columns and dtypes.
- Minimal sample output or checksum.
- Any mismatch from local lessons.

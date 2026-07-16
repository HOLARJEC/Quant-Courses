# DE02 API Validation Log

> No API, official, or rule fact is validated in R2.

## Log

| date | validator | source/API | version_or_endpoint | validation_scope | result | source_validated_at | notes |
|---|---|---|---|---|---|---|---|
| pending | pending | Stock list API | pending | Current listed universe and returned identifiers | pending | pending | Needed for survivorship baseline |
| pending | pending | Delist/suspension APIs | pending | Exchange coverage, status labels, dates, returned columns | pending | pending | Needed for delisted registry |
| pending | pending | Index constituent APIs | pending | Current constituents, inclusion dates, weights, historical coverage | pending | pending | Needed for PIT snapshots |
| pending | pending | Daily market data APIs | pending | Raw OHLCV schema and source metadata | pending | pending | Needed for asset store |
| pending | pending | Adjustment factor APIs | pending | Factor source, symbol format, qfq/hfq semantics | pending | pending | Needed for raw+factor rebuild |
| pending | pending | Project asset-store code | pending | Validation gate, lineage, checksum, `load_clean_data()` behavior | pending | pending | Must inspect local implementation before production use |

## Required Evidence Per Validation

- Exact command or script path.
- Package version or source endpoint.
- Raw returned columns and sample rows.
- Source license/ToS note when applicable.
- Resulting change to dictionary or PIT/adjustment files.

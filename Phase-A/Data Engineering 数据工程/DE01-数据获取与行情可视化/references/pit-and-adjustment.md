# DE01 PIT And Adjustment Skeleton

> Scope: DE01-level safeguards for point-in-time use, adjusted prices, trading-calendar alignment, and sample-data boundaries.

## Core Rules To Validate

| topic | draft_control | related_lessons | source_validated_at | known_uncertainties |
|---|---|---|---|---|
| Daily bar availability | Treat a daily OHLCV row as available only after the bar is complete | L1-L4 | pending | Exact publication timing varies by source and must be validated |
| Signal timing | Shift signals before using same-day close-derived features for trading decisions | L2 | pending | Consumer courses must define execution assumptions |
| Adjustment basis | Track whether data is raw, qfq, hfq, or rebuilt from raw+factor | L2, L4 | pending | API semantics and factor stability must be checked |
| Long-term storage | Prefer governance-compatible storage that records pull date and adjustment basis | L2, L4 | pending | DE02 owns production raw+factor design |
| Trading calendar | Align against a validated trading calendar before interpreting missing rows | L2 | pending | Calendar API/source and holidays need validation |
| Suspension gaps | Record gap days and treatment; do not silently forward-fill volume/amount | L2 | pending | Source may omit, mark, or backfill suspended days differently |
| Sample fallback | Reject or label generated/sample data before analysis | L1, lab01 | pending | Must verify current `data/fetcher.py` behavior |

## Metadata Skeleton

| field | required | note |
|---|---|---|
| `source` | yes | Data source or internal wrapper |
| `pulled_at` | yes | When the data was fetched/generated |
| `source_validated_at` | yes | Use `pending` until externally checked |
| `adjustment_mode` | yes | Raw/qfq/hfq/raw+factor view |
| `as_of` | recommended | Required when a view depends on an availability cutoff |
| `is_real` | yes | Must distinguish real upstream data from fallback/sample data |
| `known_gaps` | yes | Missing trading days, source outages, or unverified calendar gaps |

## Handoff To DE02

DE01 can teach and test the mechanics. DE02 owns production-grade PIT membership, raw+factor adjustment governance, lineage, and asset-store validation gates.

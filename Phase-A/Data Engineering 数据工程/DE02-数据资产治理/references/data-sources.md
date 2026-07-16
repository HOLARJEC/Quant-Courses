# DE02 Data Sources Skeleton

> R2 scope: governance source inventory from local course docs only. No source is validated.

## Validation Policy

- `source_validated_at`: pending for every external, official, API, ToS, or rule fact.
- API names in local lessons are candidates, not confirmed facts.
- Production use requires current docs/code validation and a log entry in `api-validation-log.md`.

## Candidate Source Classes

| source_class | local_course_use | related_lessons | required_scope | source_validated_at | known_uncertainties |
|---|---|---|---|---|---|
| Current stock list API | Survivorship baseline and alive universe | L1 | Function name, returned columns, listed-only semantics | pending | Whether delisted/suspended names are included must be validated |
| Delist/suspension list APIs | Delisted registry and survivorship mitigation | L1 | Exchange coverage, identifiers, delist dates, status definitions | pending | API names, legal values, and returned columns may differ |
| Index constituent APIs | PIT membership snapshots | L2 | Current constituent fields, inclusion dates, weights, coverage | pending | Full historical coverage is not assumed |
| Daily market data and adjustment factors | Raw+factor asset design | L3 | Raw OHLCV, factor fields, qfq/hfq semantics, code format | pending | Factor source and stability require validation |
| Project asset store | Governed snapshots, lineage, checksum | L4 | Directory layout, metadata fields, validation gates | pending | Must align with current project code |

## Reference Entry Template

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

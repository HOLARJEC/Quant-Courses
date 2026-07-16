# DE03 Data Sources Skeleton

> R2 scope: source candidates from local syllabus only. No source is validated.

## Validation Policy

- `source_validated_at`: pending for every external, official, API, ToS, accounting, or disclosure fact.
- Do not use a financial field in backtests until disclosure timing and revision behavior are validated.

## Candidate Source Classes

| source_class | local_course_use | required_scope | source_validated_at | known_uncertainties |
|---|---|---|---|---|
| Financial statement data API/vendor | Narrow financial data probe and Phase B production asset | Report period, disclosure date, field units, consolidated vs parent-company basis | pending | Availability, field definitions, and revision behavior unknown |
| Exchange/company disclosure source | Announcement/disclosure timestamp anchor | First public disclosure time, report publication, corrections/restatements | pending | Official source and timestamp precision need validation |
| Existing governed market asset | Join financial facts to prices/universe | PIT universe, adjusted returns, lineage | pending | Depends on DE02 asset-store readiness |
| Internal factor interface | Downstream SD02 consumption | Field names, `as_of` query, lag rules | pending | Interface not yet implemented |

## Reference Entry Template

| field | value |
|---|---|
| title |  |
| source_type | official/docs/API/internal |
| url_or_citation | pending |
| why_read |  |
| related_lessons | syllabus |
| required_scope |  |
| after_reading |  |
| enters_assessment | yes/no |
| source_validated_at | pending |
| known_uncertainties |  |

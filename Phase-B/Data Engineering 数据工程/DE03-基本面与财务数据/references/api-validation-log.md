# DE03 API Validation Log

> No financial data source, official disclosure source, API field, or timestamp rule is validated in R2.

## Log

| date | validator | source/API | version_or_endpoint | validation_scope | result | source_validated_at | notes |
|---|---|---|---|---|---|---|---|
| pending | pending | Financial data source candidate | pending | Narrow Phase A field availability, units, report period, disclosure timestamp | pending | pending | Needed for go/no-go probe |
| pending | pending | Disclosure/announcement source candidate | pending | First-known timestamp, corrections, restatements | pending | pending | Needed for PIT alignment |
| pending | pending | Internal governed price/universe assets | pending | Join keys, `as_of`, adjustment basis | pending | pending | Depends on DE02 |
| pending | pending | Downstream factor interface | pending | SD02-compatible query contract | pending | pending | Not implemented in R2 |

## Required Evidence Per Validation

- Raw source rows for at least one company and one report period.
- Field definitions, units, and scale.
- Disclosure timestamp precision and timezone.
- Restatement or correction handling.
- License/ToS note when applicable.

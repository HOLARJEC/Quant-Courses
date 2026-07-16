# DE04 Data Sources Skeleton

> R2 scope: event and announcement source inventory from local syllabus only. No source is validated.

## Validation Policy

- `source_validated_at`: pending for every external, official, API, ToS, announcement, or event-rule fact.
- Event timestamps are not usable for event studies until source precision and availability are validated.

## Candidate Source Classes

| source_class | local_course_use | required_scope | source_validated_at | known_uncertainties |
|---|---|---|---|---|
| Official disclosure/announcement source | Market first-known event timestamp | Announcement time, issuer, title, event category, correction chain | pending | Exact source, timestamp precision, and access terms unknown |
| Event calendar API/vendor | Structured event table | Event type, effective date, implementation date, identifiers | pending | May expose final dates but not first-known dates |
| Company action datasets | Dividends, splits, suspensions/resumptions, unlocks, M&A candidates | Event lifecycle and status | pending | Definitions and update timing need validation |
| Governed market data asset | Join events to returns and trading calendar | Prices, trading days, suspensions, adjustment basis | pending | Owned by DE02 |
| SV04 event-study interface | Downstream event consumption | Event window anchor, precision, exclusions | pending | Interface not implemented in R2 |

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

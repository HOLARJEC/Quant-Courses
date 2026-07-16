# DE04 API Validation Log

> No announcement source, event API, official source, timestamp rule, or event-type definition is validated in R2.

## Log

| date | validator | source/API | version_or_endpoint | validation_scope | result | source_validated_at | notes |
|---|---|---|---|---|---|---|---|
| pending | pending | Official announcement source candidate | pending | Timestamp precision, issuer identifier, title, source citation | pending | pending | Needed for first-known event anchor |
| pending | pending | Structured event calendar candidate | pending | Event types, effective/implementation dates, revision status | pending | pending | Must distinguish first-known vs final dates |
| pending | pending | Company action source candidate | pending | Dividends, suspensions, resumptions, unlocks, M&A candidates | pending | pending | Coverage and definitions unknown |
| pending | pending | Governed market data asset | pending | Trading calendar, price adjustment, suspension gaps | pending | pending | Depends on DE02 |
| pending | pending | SV04 event-study interface | pending | Event anchor, window input, exclusion flags | pending | pending | Not implemented in R2 |

## Required Evidence Per Validation

- Raw rows for at least one event.
- Timestamp precision and timezone.
- Event lifecycle fields and revision/cancellation behavior.
- Source citation or stable identifier.
- License/ToS note when applicable.

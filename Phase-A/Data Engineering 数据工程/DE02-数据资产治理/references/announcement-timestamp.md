# DE02 Announcement Timestamp Skeleton

> Scope: timestamps needed to keep governed assets reproducible and to hand off correctly to DE03/DE04.

## Governance Timestamp Fields

| field | meaning | owner | source_validated_at | notes |
|---|---|---|---|---|
| `generated_at` | When this asset/version was produced | DE02 | pending | Use timezone-aware values |
| `source_pulled_at` | When upstream data was fetched | DE02 | pending | Distinguish fetch time from market/event availability |
| `as_of` | Information cutoff for a PIT query or adjusted view | DE02 | pending | Required for replay |
| `snapshot_date` | Membership or registry snapshot date | DE02 | pending | Must not be later than query `as_of` |
| `announcement_time` | Market first-known timestamp for event/fundamental data | DE03/DE04 | pending | DE02 stores but does not define event semantics |
| `effective_date` | Date an event/accounting fact takes effect | DE03/DE04 | pending | Not a substitute for `announcement_time` |

## Guardrails

- A governed asset can be generated today but still represent an `as_of` cutoff in the past.
- A report-period date is not a disclosure timestamp.
- A future snapshot must never satisfy a historical `as_of` query.
- If only date precision is known, record precision and use conservative downstream lags.

## Handoff

DE03 owns financial report disclosure and restatement version timestamps. DE04 owns corporate announcement and event calendar timestamps. DE02 owns storing those timestamps with lineage and PIT query discipline.

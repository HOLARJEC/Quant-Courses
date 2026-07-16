# DE03 Announcement Timestamp Skeleton

> Scope: financial statement and fundamental-data timestamp discipline.

## Timestamp Model

| field | meaning | required | source_validated_at | notes |
|---|---|---|---|---|
| `report_period` | Accounting period the data describes | yes | pending | Not a usable signal date |
| `announcement_time` | Market first-known disclosure timestamp | yes | pending | Primary PIT anchor |
| `source_published_at` | Timestamp recorded by the upstream source | recommended | pending | May differ from official first-known time |
| `signal_effective_at` | Earliest time downstream can use the fact | yes | pending | Add conservative lag when timestamp precision is weak |
| `revision_announced_at` | First-known time for a correction/restatement | yes when applicable | pending | Required for versioned facts |
| `version_observed_at` | When this dataset observed/stored the version | yes | pending | Supports replay and lineage |

## Alignment Rules

- Never align a financial fact to `report_period` for a historical signal.
- If only announcement date is known, record precision as date-only and apply a conservative availability convention.
- Restated data must not overwrite the historical version without preserving lineage.

## Open Items

- Choose timestamp precision values: date-only, datetime, unknown.
- Define the default conservative lag for date-only disclosures.

# DE03 PIT And Adjustment Skeleton

> Scope: financial PIT, disclosure lag, and restatement versioning. Price adjustment remains owned by DE02.

## PIT Controls

| control | draft_rule | source_validated_at | known_uncertainties |
|---|---|---|---|
| Disclosure-date alignment | Align facts by market first-known disclosure time, not report period end | pending | Source timestamp precision unknown |
| Signal lag | Apply a conservative lag after disclosure when intraday timing is unavailable | pending | Lag convention needs course-wide agreement |
| Restatement versioning | Store every observed version or snapshot of financial facts | pending | Source may overwrite history |
| `as_of` query | Return only facts and versions observable at or before `as_of` | pending | Requires validated timestamps |
| Derived metrics | Use only input facts available at the signal time | pending | TTM/YoY dependencies need explicit lineage |

## Price Adjustment Dependency

DE03 does not define price adjustment. When financial facts are joined to returns or valuations, use DE02-governed price assets with recorded adjustment basis and `as_of`.

## Acceptance Skeleton

- [ ] Each fact has `report_period`.
- [ ] Each fact has `announcement_time` or an explicit timestamp gap marker.
- [ ] Each fact has `version_id` or snapshot lineage.
- [ ] Derived metrics record input facts and availability.
- [ ] `source_validated_at` remains `pending` until source checks are logged.

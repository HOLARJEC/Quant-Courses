# DE04 PIT And Adjustment Skeleton

> Scope: event PIT, event-chain versioning, and adjustment dependencies for event studies.

## PIT Controls

| control | draft_rule | source_validated_at | known_uncertainties |
|---|---|---|---|
| First-known anchor | Anchor event availability to `announcement_time`, not final/effective date | pending | Source may only provide date precision |
| Event chain versioning | Preserve pre-announcement, revision, implementation, cancellation records separately | pending | Source linkage fields unknown |
| Conservative lag | If intraday time is unavailable, use a documented lag before signal use | pending | Lag convention needs course-wide agreement |
| `as_of` query | Return only events announced at or before `as_of` | pending | Requires validated timestamps |
| Duplicate handling | De-duplicate repeated source records without dropping true revisions | pending | Needs source-specific keys |

## Adjustment Dependency

DE04 does not define price adjustment. Event-study returns must use DE02-governed price assets with recorded adjustment basis, trading calendar, and source validation state.

## Acceptance Skeleton

- [ ] Event has `announcement_time` or a clear timestamp gap marker.
- [ ] Event separates first-known, effective, and implementation dates when available.
- [ ] Event version/revision status is preserved.
- [ ] Event-to-price join records calendar and adjustment basis.
- [ ] `source_validated_at` remains `pending` until source checks are logged.

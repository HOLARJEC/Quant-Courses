# DE04 Announcement Timestamp Skeleton

> Scope: market first-known time, event effective time, and trading-day alignment for announcements.

## Timestamp Model

| field | meaning | required | source_validated_at | notes |
|---|---|---|---|---|
| `announcement_time` | When the market first could know the event | yes | pending | Primary PIT and event-study anchor |
| `timestamp_precision` | datetime/date-only/unknown | yes | pending | Controls conservative lag |
| `source_published_at` | Timestamp recorded by source system | recommended | pending | May differ from actual first-known time |
| `effective_date` | Date the event takes effect | recommended | pending | Not a substitute for first-known time |
| `implementation_date` | Date an event is implemented/executed | optional | pending | Useful for event chain analysis |
| `revision_announced_at` | First-known time for revisions/corrections | yes when applicable | pending | Must preserve earlier versions |
| `event_anchor_date` | Trading day used for event-window alignment | yes for SV04 | pending | Derived from timestamp and calendar convention |

## Alignment Rules

- If an announcement is known only after the trading decision point, anchor to the next eligible trading day.
- If only a date is known, record date-only precision and apply a documented conservative lag.
- Never replace `announcement_time` with `effective_date` to make an event appear earlier.
- Preserve cancelled/revised events; do not overwrite prior market-known records.

## Open Items

- Define event timestamp precision enum shared with DE03.
- Define next-trading-day convention for after-hours or date-only announcements.
- Validate source timezone and calendar mapping.

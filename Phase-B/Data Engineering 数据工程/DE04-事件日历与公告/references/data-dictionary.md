# DE04 Data Dictionary Skeleton

> Scope: event calendar and announcement fields. Concrete event types and source fields remain pending validation.

## Event Core Fields

| field | meaning | required | source_validated_at | notes |
|---|---|---|---|---|
| `event_id` | Stable internal event identifier | yes | pending | Define deterministic key before production use |
| `code` | Security identifier | yes | pending | Match governed universe identifier |
| `event_type` | Event category | yes | pending | Controlled vocabulary pending |
| `announcement_time` | Market first-known timestamp | yes | pending | Primary event-study anchor |
| `effective_date` | Date the event becomes economically/legal effective | recommended | pending | Do not use as first-known time |
| `implementation_date` | Execution/implementation date when applicable | optional | pending | Separate from announcement and effective dates |
| `source_title` | Original announcement title/name | recommended | pending | Useful for audit |
| `source_url_or_id` | Source citation or identifier | yes | pending | URL/citation pending validation |
| `version_id` | Announcement chain version | yes | pending | Needed for revised/cancelled events |
| `status` | Proposed, revised, implemented, cancelled, etc. | recommended | pending | Values need validation |
| `timestamp_precision` | datetime/date-only/unknown | yes | pending | Drives conservative lag |
| `source_validated_at` | Source/API validation date | yes | pending | Must remain pending until checked |

## Join Fields

| field | meaning | required | source_validated_at | notes |
|---|---|---|---|---|
| `event_anchor_date` | Trading date used for event-window alignment | yes for SV04 | pending | Derived from announcement availability rules |
| `trading_calendar_source` | Calendar used to map timestamp to trading day | yes | pending | Owned by DE02/DE01 validation |
| `price_adjustment_basis` | Return series adjustment basis | yes for event returns | pending | Owned by DE02 |

# DE01 Announcement Timestamp Skeleton

> DE01 is primarily market-data focused. This file defines the minimum timestamp discipline needed when OHLCV data is later joined to announcements or events.

## Timestamp Fields

| field | owner | purpose | source_validated_at | known_uncertainties |
|---|---|---|---|---|
| `market_date` | DE01 | Daily OHLCV trading date | pending | Source timezone and publication timing need validation |
| `bar_available_at` | DE01/consumer | Earliest time a completed daily bar may be used | pending | Depends on source delivery and trading calendar |
| `pulled_at` | DE01 | Fetch timestamp for reproducibility and cache review | pending | Local clock/timezone discipline required |
| `announcement_time` | DE04 | When market first could know an event | pending | Not owned by DE01; required when joining events to prices |
| `effective_date` | DE04/DE03 | When an event/accounting fact takes economic or reporting effect | pending | Must not substitute for market first-known time |

## Join Guardrails

- Do not align an event to `effective_date` if the market first learned it later.
- When joining events to daily bars, record whether the event was known before that bar's decision time.
- If only a date is available and intraday time is unknown, mark the timestamp precision and add a conservative lag.

## Open Items

- Define a shared timestamp precision enum with DE03/DE04.
- Validate the source timezone for market data and announcements.

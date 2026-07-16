---
course: DE04
doc: example
status: draft
source_validated_at: pending / 待联网核验
---

# Event Calendar Example

> 本文件只使用 synthetic symbols、synthetic event types 和 synthetic timestamps。它展示字段关系，不代表任何真实公司、公告、交易日历、API 或事件来源事实。

## 0. 样例表

| event_id | parent_event_id | code | event_type | status | announcement_time | timestamp_precision | event_anchor_date | effective_date | implementation_date | version_id | source_validated_at |
|---|---|---|---|---|---|---|---|---|---|---|---|
| E001 | E001 | SYN001 | synthetic_forecast | proposed | 2024-05-10 | date-only | 2024-05-13 conservative-next-trading-day | pending | pending | v1 | pending / 待联网核验 |
| E002 | E002 | SYN002 | synthetic_dividend_notice | implemented | 2024-05-20 | date-only | 2024-05-21 conservative-next-trading-day | 2024-06-01 | 2024-06-15 | v1 | pending / 待联网核验 |
| E003-1 | E003 | SYN003 | synthetic_restructuring | proposed | 2024-06-03 | date-only | 2024-06-04 conservative-next-trading-day | pending | pending | v1 | pending / 待联网核验 |
| E003-2 | E003 | SYN003 | synthetic_restructuring | cancelled | 2024-06-18 | date-only | 2024-06-19 conservative-next-trading-day | pending | pending | v2 | pending / 待联网核验 |

## 1. SV04 输入视图

| event_id | code | event_type | event_anchor_date | exclusion_flags | price_adjustment_basis | source_validated_at |
|---|---|---|---|---|---|---|
| E001 | SYN001 | synthetic_forecast | 2024-05-13 conservative-next-trading-day | source_pending;timestamp_date_only | pending / 待联网核验 | pending / 待联网核验 |
| E002 | SYN002 | synthetic_dividend_notice | 2024-05-21 conservative-next-trading-day | source_pending;timestamp_date_only | pending / 待联网核验 | pending / 待联网核验 |
| E003-1 | SYN003 | synthetic_restructuring | 2024-06-04 conservative-next-trading-day | source_pending;event_chain_has_later_cancellation | pending / 待联网核验 | pending / 待联网核验 |
| E003-2 | SYN003 | synthetic_restructuring | 2024-06-19 conservative-next-trading-day | source_pending;cancellation_event | pending / 待联网核验 | pending / 待联网核验 |

## 2. Bad example

```sql
-- bad example: uses final implementation/effective date as event window anchor
select code, event_type, coalesce(implementation_date, effective_date) as event_date
from event_calendar_latest;
```

问题：

- 最终日期不是市场首次获知时间。
- `event_calendar_latest` 可能覆盖了历史 proposed/revised/cancelled 链条。
- 没有记录 timestamp precision、exclusion flags 或 `source_validated_at`。

## 3. 验收提示

- good example 必须明确 `announcement_time -> event_anchor_date` 的推导。
- cancelled/revised events 必须保留事件链，不得静默删除。
- 所有真实公告、API、交易日历和价格复权事实保持 `pending / 待联网核验`。

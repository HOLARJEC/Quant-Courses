---
course: DE03
doc: example
status: draft
source_validated_at: pending / 待联网核验
---

# Fundamental PIT Table Example

> 本文件只使用 synthetic symbols 和 synthetic values。它展示字段关系，不代表任何真实公司、API、公告、会计口径或数据源事实。

## 0. 样例表

| fact_id | code | field_name | report_period | field_value | unit | announcement_time | timestamp_precision | signal_effective_at | version_id | version_observed_at | source_validated_at |
|---|---|---|---|---:|---|---|---|---|---|---|---|
| F001 | SYN001 | net_profit | 2024-03-31 | 100 | pending | 2024-04-25 | date-only | 2024-04-26 conservative-open | v1 | 2024-04-26 | pending / 待联网核验 |
| F002 | SYN001 | net_profit | 2024-03-31 | 92 | pending | 2024-07-20 | date-only | 2024-07-22 conservative-open | v2 | 2024-07-22 | pending / 待联网核验 |
| F003 | SYN001 | revenue | 2024-03-31 | 1000 | pending | 2024-04-25 | date-only | 2024-04-26 conservative-open | v1 | 2024-04-26 | pending / 待联网核验 |

## 1. as_of 查询样例

```text
as_of = 2024-05-10
visible facts: F001, F003
not visible: F002
reason: F002 的 signal_effective_at 和 version_observed_at 都晚于 as_of。
```

```text
as_of = 2024-08-01
visible facts: F002, F003
superseded for net_profit: F001
reason: F002 是 as_of 时可观察到的较新 net_profit 版本。
```

## 2. 错误查询样例

```sql
-- bad example: ignores version availability
select *
from fundamental_latest
where report_period <= :as_of;
```

问题：

- `report_period <= :as_of` 不是披露可用性。
- `fundamental_latest` 可能已经覆盖历史版本。
- 没有 `source_validated_at` 和 timestamp precision 约束。

## 3. 验收提示

- good example 必须说明哪些事实可见、哪些不可见、为什么。
- bad example 必须能指出具体前视来源。
- 任何真实公司、字段、API、公告时间、交易日历和单位事实都必须保持 `pending / 待联网核验`。

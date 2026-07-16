---
course: DE04
title: 事件日历与公告 · 课程索引
doc: README
status: draft
source_validated_at: pending / 待联网核验
---

# DE04 事件日历与公告

> Phase B 数据工程课。DE04 负责把公告和公司事件治理成可回放、无前视的 event calendar；它不负责计算 CAR，也不替代 DE03 的财务字段 PIT。

## 文件导览

| 文件 | 用途 |
|---|---|
| [syllabus.md](./syllabus.md) | 课程定位、边界、lesson sequence、验收标准 |
| [lessons/L1-市场首次获知时间.md](./lessons/L1-市场首次获知时间.md) | 区分公告时间、生效日、实施日和事件锚点 |
| [lessons/L2-事件日历表与事件窗口锚点.md](./lessons/L2-事件日历表与事件窗口锚点.md) | 构造 event calendar 和 SV04 输入 |
| [lessons/L3-事件链修订取消与验证日志.md](./lessons/L3-事件链修订取消与验证日志.md) | 处理修订、取消、重复和 validation log |
| [examples/event-calendar-example.md](./examples/event-calendar-example.md) | synthetic event calendar 样例，不代表真实公告 |
| [review-checklist.md](./review-checklist.md) | 事件日历进入 SV04/SD04 前的审查清单 |
| [references/README.md](./references/README.md) | 来源、事件字段和时间戳核验骨架 |

## 本课通过线

- 能区分 `announcement_time`、`effective_date`、`implementation_date` 和 `event_anchor_date`。
- 能构造一张最小事件日历表，保留事件链版本、状态和来源核验状态。
- 能说明 date-only、盘后、非交易日或 unknown timestamp 如何触发保守锚点规则。
- 能把公告修订、取消和重复记录分开处理。
- 能把所有外部来源、事件类型、API、公告和公司事实标记为 `pending / 待联网核验`，直到 validation log 有证据。

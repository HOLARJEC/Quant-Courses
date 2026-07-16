---
course: DE04
doc: review-checklist
status: draft
source_validated_at: pending / 待联网核验
---

# DE04 Review Checklist

> 用途：审查事件日历是否可以交给 SV04/SD04 做 draft 事件研究或事件驱动策略。DE04 只判断事件数据资产的时间语义、版本链和核验状态，不判断事件 alpha。

## 0. 输入材料

- [ ] event calendar table。
- [ ] event type dictionary。
- [ ] timestamp model：`announcement_time`、`effective_date`、`implementation_date`、`event_anchor_date`。
- [ ] 事件链版本表：预案、修订、实施、取消。
- [ ] `api-validation-log.md` 中的来源、字段、时间戳、ToS 核验记录。
- [ ] DE02 price/trading-calendar dependency note。

## 1. 时间语义

- [ ] `announcement_time` 是市场首次获知锚点。
- [ ] `effective_date` 和 `implementation_date` 未被用作首次获知时间。
- [ ] 每条事件有 `timestamp_precision`。
- [ ] date-only/unknown timestamp 使用保守 `event_anchor_date`。
- [ ] 交易日历、时区、盘中/盘后规则仍为 `pending / 待联网核验` 时，没有给出正式结论。

## 2. 事件日历结构

- [ ] 每条事件有稳定 `event_id`。
- [ ] 每条事件有 `event_type`，且事件类型定义状态明确。
- [ ] SV04 input view 包含 `event_anchor_date` 和 exclusion flags。
- [ ] 价格窗口、停牌、复权和交易日历依赖引用 DE02-governed asset。
- [ ] `source_title`、`source_url_or_id` 或 stable citation 字段存在；真实值待核验时保持 pending。

## 3. 事件链与版本

- [ ] 同一事件主题使用 `parent_event_id` 串联。
- [ ] 预案、修订、实施、取消保留为不同市场可知记录。
- [ ] 修订/取消不会回填覆盖更早 `as_of`。
- [ ] duplicate candidate 和 true revision 有不同标记。
- [ ] source may overwrite history 的风险写入 validation log。

## 4. No-Go 红线

任一项为真，应判 `No-Go`：

- [ ] 事件窗口按 `effective_date` 或 `implementation_date` 锚定。
- [ ] 没有公告时间戳或 timestamp precision。
- [ ] 最终状态覆盖历史事件链。
- [ ] 删除 cancelled events 而不保留取消公告。
- [ ] 真实 vendor/API/company/announcement/source facts 未保持 `pending / 待联网核验` 或未写 validation log。

## 5. 复核记录模板

```text
评审日期：______
事件日历版本：______
样本范围：______
公告/API/事件类型核验：pending / 待联网核验

时间语义：[ 合格 / 条件合格 / 不合格 ]
事件表结构：[ 合格 / 条件合格 / 不合格 ]
事件链版本：[ 合格 / 条件合格 / 不合格 ]
SV04 输入视图：[ 合格 / 条件合格 / 不合格 ]

最终结论：[ Go / Conditional Go / No-Go ]
必须修复：
  -
必须回填：
  - DE04 references/api-validation-log.md：______
  - SV04 event-study input note：______
  - SD04 event-driven rule note：______
```

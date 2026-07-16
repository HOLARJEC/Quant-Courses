---
status: draft
course: DE04
title: 事件日历与公告
tier: phaseB
source_validated_at: pending / 待联网核验
---

# DE04 事件日历与公告 — Syllabus（draft）

> **v3.1 双主线定位（重要）：** DE04 是个人 alpha 主线的**数据探针之一，也是单点故障**。按 v3.1 收紧口径分两档：
> - **Phase A 只做"服务模块"（非课）**：只支持**一类事件 + 一套时间戳对齐流程**，喂 [[SV04]]-lite / QM02-lite，不追求完整课程。
> - **完整课留 Phase B（本目录）**：多类公告/事件的生产级治理在主攻阶段展开。
> - ⚠️ **PIT 无前视是生死线**：事件的"市场首次获知日 vs 生效日"对齐错了，整条 alpha 就是幻觉。Phase A 第一件该确认的不是画图谱，而是**"能不能免费/低成本拿到一类干净、无前视、时间戳正确的事件数据"**——把窄数据集当**早期 go/no-go 探针**，两周内验证数据可得性，拿不到就早亮红灯、调整战场。详见 [[UPGRADE-v3-双主线]] 第 3、5、8 节。

## 1. 课程编号与名称
DE04 — 事件日历与公告数据（Event Calendar & Corporate Announcements）

## 2. 一句话定位
治理公告与事件日历数据（业绩预告、分红送配、停复牌、解禁、并购等），让事件的"发生日/生效日"可被精确、无前视地对齐。**（Phase A 只做窄"服务模块"：一类事件 + 时间戳对齐；完整课留 Phase B。）**

## 3. 前置 / 后续
前置：[[DE02]]（治理底座）、[[DE03]]（与财务披露事件衔接）。后续：[[SV04]] 事件研究法（直接消费事件日历）、[[SD04]] 事件驱动策略、[[AI01]]。

## 4. 为什么这门课存在
事件数据的核心坑是时间戳：用事件的"最终生效日"而非"市场首次获知日"对齐就会前视。DE04 专门把各类公告/事件整理成带准确时间戳、可无前视消费的事件日历资产。

## 5. 学完能得到什么能力
能采集并治理多类公司事件，建立带"获知日/生效日"双时间戳的事件日历；能把事件无前视地对齐到行情时间轴，供事件研究与事件驱动策略调用。

## 6. 核心问题（3-5 条）
- 这个事件的"市场首次获知日"和"生效日"分别是哪天？我对齐对了吗？
- 业绩预告、正式财报、分红实施是三个不同时点，我混用了吗？
- 停复牌事件怎么和行情停牌缺口对上？
- 同一事件多次公告（预案→修订→实施），我该锚定哪一次？

## 7. 最小交付物
事件日历表（事件类型 + 市场首次获知时间 + 生效日/实施日 + 版本链）+ 无前视的事件对齐接口，供 [[SV04]] 直接调用。

## 8. Draft lesson sequence

| lesson | title | 训练重点 | 交付物 |
|---|---|---|---|
| L1 | 市场首次获知时间 | 区分 `announcement_time`、`effective_date`、`implementation_date` | announcement timestamp map |
| L2 | 事件日历表与事件窗口锚点 | 构造 event table，生成 `event_anchor_date` | synthetic event calendar |
| L3 | 事件链、修订取消与验证日志 | 处理预案/修订/实施/取消和来源核验 | event-chain validation log |

## 9. 课程文件

| 文件 | 用途 |
|---|---|
| [README.md](./README.md) | 课程入口、文件导览、通过线 |
| [lessons/L1-市场首次获知时间.md](./lessons/L1-市场首次获知时间.md) | 公告时间戳、事件生效日、保守滞后 |
| [lessons/L2-事件日历表与事件窗口锚点.md](./lessons/L2-事件日历表与事件窗口锚点.md) | 事件表、交易日锚点、SV04 输入 |
| [lessons/L3-事件链修订取消与验证日志.md](./lessons/L3-事件链修订取消与验证日志.md) | 事件链版本、修订取消、validation log |
| [examples/event-calendar-example.md](./examples/event-calendar-example.md) | synthetic 事件日历样例 |
| [review-checklist.md](./review-checklist.md) | 事件日历资产审查清单 |
| [references/README.md](./references/README.md) | 来源、字段、时间戳和 PIT 核验骨架 |

## 10. 验收标准

- 能解释为什么事件研究必须优先锚定市场首次获知时间，而不是最终生效日。
- 能设计一张最小事件日历表，包含 `announcement_time`、`timestamp_precision`、`effective_date`、`implementation_date`、`event_anchor_date`、`version_id`、`source_validated_at`。
- 能处理同一事件的预案、修订、实施、取消，不覆盖历史公告。
- 能把 event table 交给 SV04：每个事件都有窗口锚点、排除标记和价格/交易日历依赖说明。
- 能用 validation log 标记公告来源、事件类型、API、时间戳和 ToS 仍为 `pending / 待联网核验`。

## 11. 暂缓范围（先不讲什么 + 交给哪门课）
事件研究方法（异常收益/CAR）→ [[SV04]]；事件驱动策略 → [[SD04]]；财务数字本身 → [[DE03]]；行情/复权治理 → [[DE02]]；显著性 → [[SV02]]。

## 12. 来源 / 规则核验

- 本课当前只使用本地课程边界和 synthetic examples。
- 所有 vendor/API/company/announcement/source facts 均保持 `pending / 待联网核验`。
- 真实公告来源、事件分类、时间戳精度、交易日历、ToS 和商用边界必须写入 [references/api-validation-log.md](./references/api-validation-log.md) 后才能进入生产事件日历。

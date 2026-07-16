---
course: DE03
title: 基本面与财务数据 · 课程索引
doc: README
status: draft
source_validated_at: pending / 待联网核验
---

# DE03 基本面与财务数据

> Phase B 数据工程课。DE03 负责把财务字段变成可回放、无前视的 Point-in-Time 数据资产；它不负责解释因子是否有效，也不替代 DE04 的事件日历。

## 文件导览

| 文件 | 用途 |
|---|---|
| [syllabus.md](./syllabus.md) | 课程定位、边界、lesson sequence、验收标准 |
| [lessons/L1-报告期不是可用日期.md](./lessons/L1-报告期不是可用日期.md) | 区分报告期、披露时间和信号生效时间 |
| [lessons/L2-基本面PIT表与as-of查询.md](./lessons/L2-基本面PIT表与as-of查询.md) | 设计版本化 PIT 表和 `as_of` 查询 |
| [lessons/L3-衍生指标重述与验证日志.md](./lessons/L3-衍生指标重述与验证日志.md) | 管住 TTM/YoY、重述版本和 validation log |
| [examples/fundamental-pit-table-example.md](./examples/fundamental-pit-table-example.md) | synthetic PIT 表样例，不代表真实公司或来源 |
| [review-checklist.md](./review-checklist.md) | 基本面数据资产进入 SD02/SV04 前的审查清单 |
| [references/README.md](./references/README.md) | 字段、来源、时间戳和 PIT 核验骨架 |

## 本课通过线

- 能把 `report_period`、`announcement_time`、`signal_effective_at` 分开建模。
- 能构造一张最小 PIT fact table，保留版本和来源核验状态。
- 能说明 `as_of` 查询为什么不能读取未来披露或未来重述。
- 能为衍生指标记录输入事实、输入版本和最晚可用时间。
- 能把所有外部来源、字段、API、公告和公司事实标记为 `pending / 待联网核验`，直到 validation log 有证据。

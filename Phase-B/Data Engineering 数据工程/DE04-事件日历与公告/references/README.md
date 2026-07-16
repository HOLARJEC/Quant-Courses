# DE04 References

source_validated_at: pending / 待联网核验

> 范围：公告/事件数据来源、市场首次获知时间、生效日、事件版本、事件日历接口。R2 阶段只建立骨架，尚未联网核验。

## 1. 服务对象

- DE04 syllabus。
- SV04-lite 事件研究。
- QM02-lite / AI01 事件简报。
- 后续 SD04 事件驱动策略。

## 2. 必备文件

| 文件 | 状态 | 用途 |
|---|---|---|
| `data-sources.md` | exists/skeleton | 公告、事件日历、公司行为来源边界 |
| `data-dictionary.md` | exists/skeleton | 事件字段、双时间戳、版本字段 |
| `pit-and-adjustment.md` | exists/skeleton | 事件 PIT、市场获知日、生效日和行情调整依赖 |
| `announcement-timestamp.md` | exists/skeleton | 公告时间戳精度、交易日对齐、保守滞后 |
| `api-validation-log.md` | exists/skeleton | API/来源版本和核验记录 |

## 3. 待核验主题

- 公告来源、事件类型、字段定义、时间戳精度。
- 市场首次获知日 vs 生效日 vs 实施日。
- 多次公告链条：预案、修订、实施、取消。
- 数据源 ToS、版权、个人/商用边界。

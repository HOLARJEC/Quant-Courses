# DE03 References

source_validated_at: pending / 待联网核验

> 范围：基本面/财务数据来源、PIT 披露日对齐、财务重述版本、字段口径。R2 阶段只建立骨架，尚未联网核验。

## 1. 服务对象

- DE03 syllabus。
- SD02 基本面因子输入。
- SV04-lite / QM02-lite 的窄财务数据探针。
- AI01 基本面数据消费。

## 2. 必备文件

| 文件 | 状态 | 用途 |
|---|---|---|
| `data-sources.md` | exists/skeleton | 财务/基本面数据源和披露来源边界 |
| `data-dictionary.md` | exists/skeleton | 财务字段、报告期、披露日、版本字段 |
| `pit-and-adjustment.md` | exists/skeleton | 财务 PIT、披露滞后、重述版本化 |
| `announcement-timestamp.md` | exists/skeleton | 财报公告时间、信号生效时间、时间戳精度 |
| `api-validation-log.md` | exists/skeleton | API/来源版本和核验记录 |

## 3. 待核验主题

- 财务数据来源、字段、单位、合并口径。
- 报告期、披露日、公告时间、修订/重述版本。
- 免费或低成本来源是否足够支撑 Phase A 窄探针。
- 基本面数据 ToS、版权、个人/商用边界。

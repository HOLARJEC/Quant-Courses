# DE02 References

source_validated_at: pending / 待联网核验

> 范围：PIT、复权、成分股历史、退市样本、字段治理、数据验收。R2 阶段只建立骨架，尚未联网核验。

## 1. 服务对象

- `数据资产验收标准.md`。
- SV01/SV02/SV04。
- SD02 截面多因子。
- ML01 模型风险。

## 2. 必备文件

| 文件 | 状态 | 用途 |
|---|---|---|
| `data-sources.md` | exists/skeleton | 行情、成分、退市、复权因子、资产库来源边界 |
| `data-dictionary.md` | exists/skeleton | 字段、单位、可得时间、缺失处理 |
| `pit-and-adjustment.md` | exists/skeleton | Point-in-Time、复权、幸存者偏差 |
| `announcement-timestamp.md` | exists/skeleton | 披露/公告/生效时间与资产血缘时间字段 |
| `api-validation-log.md` | exists/skeleton | 数据源版本和核验记录 |

## 3. 待核验主题

- 成分股历史和退市样本来源。
- 财务数据发布时间和修订处理。
- 除权除息、复权因子、停牌和交易日历。
- 数据版本化和可复现口径。

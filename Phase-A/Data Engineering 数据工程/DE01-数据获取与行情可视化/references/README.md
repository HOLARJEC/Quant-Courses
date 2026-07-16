# DE01 References

source_validated_at: pending / 待联网核验

> 范围：数据源、行情字段、复权、交易日历、OHLCV 可视化。R2 阶段只建立骨架，尚未联网核验。

## 1. 服务对象

- DE01 lessons 和 lab。
- SV01 回测输入。
- SD01/SD02 策略实验。
- QM/SV 事件与行情对齐。

## 2. 必备文件

| 文件 | 状态 | 用途 |
|---|---|---|
| `data-sources.md` | exists/skeleton | 行情数据源、接口边界、ToS/可用性待核验项 |
| `data-dictionary.md` | exists/skeleton | OHLCV 字段、单位、交易日历、复权字段 |
| `pit-and-adjustment.md` | exists/skeleton | DE01 层面的 PIT、复权、停牌与样本兜底约束 |
| `announcement-timestamp.md` | exists/skeleton | 取数时间、可得时间、行情/公告对齐的最小口径 |
| `api-validation-log.md` | exists/skeleton | API 版本、字段变更、实跑核验记录 |

## 3. 待核验主题

- A 股日线字段名、单位、复权口径。
- 交易日历和停牌处理。
- 样本数据与真实数据边界。
- 数据源 ToS 和个人使用边界。

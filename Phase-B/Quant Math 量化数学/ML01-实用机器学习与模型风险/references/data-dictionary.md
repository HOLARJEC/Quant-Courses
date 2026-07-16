---
course: ML01
doc: data-dictionary
source_validated_at: pending / 待联网核验
---

# ML01 Data Dictionary Skeleton

> 用途：定义最小机器学习数据契约。所有行情、财务、公告、成分股、复权、停牌、退市、数据源 API 和字段事实均为 `pending / 待联网核验`。

## 1. 最小样本表

| field | meaning | available_at rule | validation status |
|---|---|---|---|
| `sample_id` | 样本编号，通常由 `date + symbol` 构成 | 内部生成 | internal |
| `as_of_date` | 预测发生的日期 | 交易日历 pending / 待联网核验 | pending / 待联网核验 |
| `symbol` | 标的代码 | 代码规则和历史代码变更 pending / 待联网核验 | pending / 待联网核验 |
| `universe_flag` | 当时是否属于可交易股票池 | 成分股、停牌、退市和过滤规则 pending / 待联网核验 | pending / 待联网核验 |
| `feature_timestamp` | 特征在系统中可用的最早时间 | 必须不晚于预测时点 | pending / 待联网核验 |
| `label_start` | 标签窗口开始时间 | 必须晚于预测时点和交易动作 | pending / 待联网核验 |
| `label_end` | 标签窗口结束时间 | 用于 purge/embargo 判断 | pending / 待联网核验 |

## 2. 特征字段模板

| field | feature family | required metadata |
|---|---|---|
| `ret_20d` | price/return | price source, adjustment, window closure, available_at |
| `vol_20d` | risk/liquidity | volume source, suspension handling, window closure |
| `turnover_rank` | cross-section | universe definition, rank date, missing value rule |
| `fundamental_metric` | fundamental | report period, announcement date, data vendor available_at |
| `event_flag` | event/news | event timestamp, source, delay, deduplication rule |

All rows above are placeholders. Real feature names and definitions must be replaced by the project's data source records after validation.

## 3. Label字段模板

| field | meaning | leakage risk |
|---|---|---|
| `future_return_5d` | 未来 5 日收益 | 只能作为标签，不能进入特征 |
| `future_excess_return_5d` | 相对基准的未来 5 日超额收益 | 基准收益和复权口径 pending / 待联网核验 |
| `target_direction` | 未来收益是否大于阈值 | 阈值必须事前确定 |
| `target_rank` | 横截面未来收益分位 | 只能在标签构造阶段使用 |

## 4. 验收要求

- 每个特征必须有 `available_at`，不能只写财报期末日、行情日期或文件拉取日期。
- 每个标签必须有 `label_start` 和 `label_end`，用于判断训练/测试窗口重叠。
- 每次 join、fill、standardize、rank、winsorize 都必须说明是否只使用当时可得数据。
- 如果字段来自外部 API、数据库或模型输出，字段定义和版本必须保持 `pending / 待联网核验`，直到正式核验记录存在。

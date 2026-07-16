# QF02 Rule Validation Log

> 用途：记录 QF02 规则真值表的后续联网核验。R2 阶段只放模板，不标记任何来源已验证。

## Validation Status

| item | related_file | latest_status | source_validated_at | next_action |
|---|---|---|---|---|
| 官方来源入口 | `official-sources.md` | pending | pending | 补具体页面、版本、发布日期 |
| T+1 / 可卖量 / 资金口径 | `a-share-rules.md` | pending | pending | 按交易所、中国结算、券商三类来源核验 |
| 涨跌停 / ST / 新股 | `a-share-rules.md` | pending | pending | 按沪深北和板块分别核验 |
| 集合竞价 / 交易时段 / 订单类型 | `a-share-rules.md` | pending | pending | 按市场和品种分别核验 |
| 停牌 / 复牌 / 状态约束 | `a-share-rules.md` | pending | pending | 核验停复牌指引、上市规则、异常波动安排 |
| 费用事实对可行性筛的影响 | `fees-and-taxes.md` | pending | pending | 与 QF01/SV01/TCA01 对齐 |

## Log Template

| validation_date | item | source_title | source_url_or_citation | result | files_to_update | reviewer |
|---|---|---|---|---|---|---|
| pending | pending | pending | pending | pending | pending | pending |

## Rules

- 不用“记得是这样”更新 `A股硬规则速查表.md`。
- 每个关键数字必须有来源、核验日期和适用范围。
- 规则变更时同步检查 QF01、SV01、EX01、RM05 是否引用了旧口径。

---
course: TCA01
artifact: notebooks-roadmap
status: draft
source_validated_at: pending / 待联网核验
---

# TCA01 Notebooks Roadmap

> 本目录当前只放 notebook README 路线图，不创建可执行 `.ipynb` 文件。后续真正建 notebook 前，必须先核验券商字段、费用规则、交易所规则、行情数据、滑点口径和软件包版本。当前全部为 pending / 待联网核验。

## 目标

把 TCA01 的三节 lesson 落成一组可复算 notebook，但先明确边界、输入、输出和验收标准，避免直接写出不可审计的实验。

## 计划 Notebook

| 文件名 | 对应 lesson | 目标 | 输入 | 输出 |
|---|---|---|---|---|
| `01-slippage-direction.ipynb` | L1/L2 | 验证买入、卖出 slippage 方向 | `execution/tca_trade_log.csv` | 每笔方向正确的 `slippage_bp` |
| `02-fill-rate-opportunity-cost.ipynb` | L2 | 估算未成交机会成本 | 委托、成交、后续行情 | fill_rate 与 opportunity cost 表 |
| `03-tca-report-summary.ipynb` | L3 | 生成 TCA 聚合表和图 | 成交日志 + 费用字段 | 分方向、分标的、分时段成本摘要 |
| `04-execution-improvement-review.ipynb` | L3 | 复审执行改进是否有效 | 改进前后两批交易 | 阈值对照和 Go/No-Go 建议 |

## 数据契约

最小输入字段：

```text
trade_id,date,symbol,side,decision_time,decision_price,order_time,order_price,
order_qty,fill_time,fill_price,fill_qty,commission,tax,exchange_fee,
benchmark_price,benchmark_type
```

字段核验状态：

| 字段类别 | 需要核验的事实 | 当前状态 |
|---|---|---|
| 券商 | 成交回报字段名、订单状态、条件单记录 | pending / 待联网核验 |
| 费用 | 佣金、税费、交易所相关费用、最低收费 | pending / 待联网核验 |
| 交易所 | 交易日历、交易时间、价格单位、涨跌停约束 | pending / 待联网核验 |
| 数据 | 行情来源、复权、时间戳、延迟、缺失值 | pending / 待联网核验 |
| 滑点 | arrival price、VWAP、implementation shortfall 口径 | pending / 待联网核验 |
| 软件包 | pandas、numpy、quantstats 或替代包版本 | pending / 待联网核验 |

## 计算验收

每个 notebook 必须通过这些人工验收：

1. 买入和卖出 slippage 方向不混用。
2. `fill_rate < 100%` 的订单不能只用已成交均价评价。
3. 显性费用未核验时，不得输出"总成本已完整统计"。
4. 聚合报告必须同时显示平均值、中位数、最大值和分方向结果。
5. 输出结论必须包含下一步执行动作和复审阈值。

## 反例：不合格 Notebook 结论

```text
平均滑点 12 bp，可以接受，策略继续。
```

失败原因：

- 没有说明买入和卖出方向是否分别正确。
- 没有检查尾部滑点和低 fill rate。
- 没有说明 12 bp 是否低于策略 alpha。
- 没有纳入费用、交易所规则和券商字段核验。
- 没有给出执行改进动作或复审标准。

## 后续创建顺序

1. 先用 `examples/slippage-direction-test-questions.md` 人工确认公式方向。
2. 再用 `examples/trade-log-example.md` 生成最小 CSV 样本。
3. 然后创建 `01-slippage-direction.ipynb`，只做方向验证。
4. 方向验证通过后，再扩展到机会成本、费用和报告汇总。

## 不做范围

- 本轮不创建 `.ipynb`。
- 本轮不接入真实券商 API。
- 本轮不抓取外部行情。
- 本轮不把示例费率写成真实费率。

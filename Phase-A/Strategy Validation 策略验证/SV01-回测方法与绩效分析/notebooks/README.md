---
course: SV01
artifact: notebooks-roadmap
status: roadmap
source_validated_at: pending
---

# SV01 Notebook Roadmap

> 这里不创建 `.ipynb` 文件。本 README 只定义未来 notebook 的结构、输入、输出和验收。所有包行为、公式、交易费用、证券代码、数据可得性和日期边界均为 `pending / 待联网核验`。

## 目标

未来 notebook 用于复现一份合格的《回测可信度报告》，而不是追求漂亮曲线。它应帮助学习者从数据契约、策略执行、指标、样本内外、参数热力图、成本敏感性一路走到“是否进模拟盘”的结论。

## 建议文件

| 顺序 | Notebook 名称 | 目的 | 对应产物 |
|---:|---|---|---|
| 1 | `01-data-contract-and-baseline.ipynb` | 检查 OHLCV、复权、交易日历、基准对齐 | 数据可信检查表 |
| 2 | `02-first-backtest-and-metrics.ipynb` | 跑双均线回测并手算 CAGR/MDD/Sharpe | 指标对拍表 |
| 3 | `03-is-oos-and-heatmap.ipynb` | 做样本内外切分和参数热力图 | IS/OOS 对比与高原/孤峰判读 |
| 4 | `04-cost-sensitivity-and-verdict.ipynb` | 跑零成本到全成本敏感性 | 回测可信度报告 |

## 输入契约

- `load_clean_data(symbol, start, end)` 输出 `Open/High/Low/Close/Volume` 和 DatetimeIndex，接口事实待联网核验。
- 标的示例：`510300.SH` 或同类 ETF，代码、复权、费用和交易规则待联网核验。
- 基准示例：沪深300或同 ETF 买入持有，指数/ETF口径待联网核验。

## 验收标准

- 每个 notebook 顶部写明 `source_validated_at: pending`，直到联网核验完成。
- 每个图表都必须配一句解释和一句限制。
- 不允许只展示样本内最优结果；必须展示样本外。
- 成本敏感性必须至少包含零成本、佣金、税费、滑点四档。
- 结尾必须输出“通过 / 黄灯 / 否决”的模拟盘准入判定。

## 解释边界

Notebook 跑通不等于策略可信。可信来自数据、执行假设、样本外、成本、统计显著性和人工解释共同过关。

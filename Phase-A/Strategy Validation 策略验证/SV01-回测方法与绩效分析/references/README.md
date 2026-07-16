# SV01 References

source_validated_at: pending / 待联网核验

> 范围：回测框架、成本、样本内外、过拟合、绩效指标。R2 阶段只建立骨架，尚未联网核验。

## 1. 服务对象

- SV01 lessons 和 labs。
- `回测可信度检查清单.md`。
- SD01/SD02 策略实验。
- CAP01 策略档案包。

## 2. 必备文件

| 文件 | 状态 | 用途 |
|---|---|---|
| `tool-docs.md` | exists | backtesting.py、pandas、numpy 等工具文档 |
| `performance-metrics.md` | planned | Sharpe、Sortino、max drawdown、turnover 等定义 |
| `bias-and-overfit.md` | exists | 前视、幸存者、过拟合、数据窥探 |
| `problem-set.md` | exists | 回测可信度、指标、成本敏感性练习 |

## 3. 待核验主题

- backtesting.py 当前版本参数、commission/spread/stats 口径。
- 成本、滑点、成交假设如何进入回测。
- 样本内外和 walk-forward 的最小标准。

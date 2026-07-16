# RM02 Notebook Roadmap

| notebook | purpose | inputs | outputs | related_lessons | source_validated_at |
|---|---|---|---|---|---|
| `position-sizer.ipynb` | 从风险金额倒推股数 | capital, entry, stop, risk_pct | shares, capital_used, max_loss | L2 | pending |
| `kelly-vs-one-percent.ipynb` | 比较半 Kelly 与 1% 法则 | p, b, capital, price, stop | final shares by min rule | L3 | pending |
| `atr-stop-sizing.ipynb` | 用 ATR 止损倒推仓位 | entry, atr, atr_multiple | stop, per_share_risk, shares | L4 | pending |
| `portfolio-heat.ipynb` | 汇总账户总风险 | positions with stops | heat table, budget flag | L9 | pending |

## Acceptance

- 每个 notebook 必须输出可人工复核的中间变量。
- 涉及交易规则、滑点、T+1、ATR 数据口径时，统一标记 `source_validated_at: pending`。

# RM01 Notebook Roadmap

> R2 skeleton。notebook 只复现实验，不替代 lesson。

| notebook | purpose | inputs | outputs | related_lessons | source_validated_at |
|---|---|---|---|---|---|
| `drawdown-calc.ipynb` | 复现 MDD、回撤持续期、回本涨幅 | 手写资金曲线 CSV | MDD 表、回撤图 | L1 | pending |
| `risk-of-ruin-monte-carlo.ipynb` | 对拍单笔风险占比与 ruin 概率 | `p_win`, `win_amt`, `loss_amt`, `f` | ruin 概率柱状图 | L1 | pending |
| `ev-geometric-growth.ipynb` | 比较 EV、算术平均、几何平均 | 交易 R 序列或收益率序列 | EV 表、几何增长说明 | L7 | pending |
| `kelly-growth-curve.ipynb` | 绘制 `g(f)` 并标注 `f*`、`2f*` | `p`, `b` | Kelly 曲线图 | L8 | pending |

## Acceptance

- 每个 notebook 必须包含一个本地 lesson 的已知算例对拍。
- 所有外部公式说明保留 `source_validated_at: pending`，直到联网核验。

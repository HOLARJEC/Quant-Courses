# MQ01 Notebook Roadmap

| notebook | purpose | inputs | outputs | related_topics | source_validated_at |
|---|---|---|---|---|---|
| `bayes-update-table.ipynb` | 用表格做先验/似然/后验更新 | prior, hit_rate, false_alarm | posterior table | Bayes | pending |
| `ev-odds-simulator.ipynb` | 模拟胜率/赔率对 EV 的影响 | p, b, n_trades | R distribution | EV | pending |
| `kelly-sizing-grid.ipynb` | 扫描 `p,b` 下的 Kelly | p grid, b grid | Kelly heatmap | Kelly | pending |
| `losing-streak-sim.ipynb` | 观察连亏和样本路径 | p, n_trades, n_sims | longest losing streak chart | ruin intuition | pending |

## Acceptance

- 所有随机模拟固定 seed。
- notebook 输出必须能回填 `problem-set.md` 的答案草稿。

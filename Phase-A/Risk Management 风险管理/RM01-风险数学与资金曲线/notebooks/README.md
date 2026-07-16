---
course: RM01
artifact: notebook-roadmap
type: notebook_readme
source_validated_at: pending
---

# RM01 Notebooks Roadmap

> 本目录只登记 notebook 路线图。本轮不创建可执行 `.ipynb` 文件。

## 1. 统一约束

- notebook 必须复现 lesson 或 example 中已有的手工算例，再扩展到参数扫描。
- 所有输出都要包含中间变量，方便人工复核。
- 图表只能辅助理解，不能替代公式、假设和验收标准。
- 公式结果是模型输出，不是实盘收益、止损成交或破产概率保证。
- 外部公式来源、书籍引用、A 股执行规则、真实数据口径统一标记为 pending / 待联网核验。

## 2. Roadmap

| notebook | 目的 | 输入 | 输出 | 对应 lesson/example | 验收 |
|---|---|---|---|---|---|
| `drawdown-calc.ipynb` | 复现最大回撤、回撤持续期、回本涨幅 | 手写权益序列 | 回撤表、MDD、恢复日期、回本涨幅 | L1, `examples/drawdown-worksheet-example.md` | 样例 MDD = 27.3%，回本涨幅 = 37.5% |
| `risk-of-ruin-monte-carlo.ipynb` | 对比单笔风险占比对破产比例的影响 | `p_win`, `win_amt`, `loss_amt`, `risk_pct`, `ruin_level` | 不同风险占比下的破产比例表 | L1 | 输出必须写明独立同分布、固定参数、无跳空成本等假设 |
| `ev-geometric-growth.ipynb` | 比较 EV、算术平均和几何增长 | R 序列或收益率序列 | EV 表、`E[log(1+r)]` 对比 | L7 | 能解释正 EV 但过大仓位会拖累几何增长 |
| `kelly-growth-curve.ipynb` | 绘制 Kelly 增长曲线并标记保守仓位 | `p`, `b`, `q` | `f*`、半 Kelly、过度下注区间 | L8 | 明确 Kelly 是上限参考，不是实盘仓位指令 |

## 3. Notebook 验收清单

通过标准：

- 首个单元格写明 `source_validated_at: pending`。
- 至少有一个“手工算例对拍”单元格，输出与 lesson/example 完全一致。
- 每个公式旁边写出适用假设和“不保证”说明。
- 所有图表有表格数字支撑，不只展示图片。
- 如果接入真实 A 股数据，先列出交易规则、费用、复权、停牌、涨跌停、成交可得性假设，并标记待联网核验。

不通过标准：

- 直接下载真实数据运行，却不说明数据源、字段单位、复权或交易规则。
- 把蒙特卡洛破产比例写成真实账户破产概率。
- 只有图，没有中间变量和手工复核。
- 创建了 `.ipynb` 文件但没有 README 里列出的验收单元。

## 4. 待核验事项

- 最大回撤、回撤持续期、破产风险、Kelly 公式的外部标准定义和书籍出处：pending / 待联网核验。
- A 股真实权益曲线的数据源、费用、复权、停牌、涨跌停、T+1 影响：pending / 待联网核验。
- 书籍引用：pending / 待联网核验。

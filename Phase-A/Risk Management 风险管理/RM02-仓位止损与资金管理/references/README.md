# RM02 References

source_validated_at: pending / 待联网核验

> 范围：仓位、止损、ATR、账户熔断、心理熔断。R2 阶段只建立骨架，尚未联网核验。

## 1. 服务对象

- RM02 lessons。
- `risk-rules-500k.md`。
- TR02 Go/No-Go。
- EX01/EX03 风控硬约束。

## 2. 必备文件

| 文件 | 状态 | 用途 |
|---|---|---|
| `position-sizing.md` | planned | 1% 法则、固定风险、波动率仓位 |
| `stop-loss-and-atr.md` | planned | 止损、ATR、滑点和跳空 |
| `risk-rule-validation-log.md` | planned | 规则复核和样本表现 |
| `math-reading-path.md` | skeleton | 从 RM01 数学到 RM02 动作的阅读路径 |
| `problem-set.md` | skeleton | 仓位、止损、Kelly 取小、组合热度题目 |
| `kelly-and-risk-of-ruin.md` | skeleton | Kelly / ruin 在动作层的使用边界 |
| `notebook-roadmap.md` | skeleton | position sizing、组合热度、Kelly 对比 notebook 路线 |

## 3. 待核验主题

- ATR 计算窗口和数据口径。
- 止损执行中的滑点、涨跌停和 T+1 约束。
- 账户级熔断和策略级熔断的分层。

# Kelly and Risk of Ruin Boundary Notes

> R2 skeleton。本文只整理本地课程边界，不新增已核验外部主张。

## 1. Local Claims Allowed

| claim | local_anchor | course_boundary | source_validated_at |
|---|---|---|---|
| Kelly 在 RM01 中作为最大化几何增长的数学推导 | `courses/Phase-A/Risk Management 风险管理/RM01-风险数学与资金曲线/lessons/L8-凯利公式的数学推导.md` | 只推导，不给实盘仓位建议 | pending |
| Risk of ruin 在 RM01 中用于说明单笔风险占比的指数级影响 | `courses/Phase-A/Risk Management 风险管理/RM01-风险数学与资金曲线/lessons/L1-破产风险与回撤数学.md` | 只讲生存数学，不讲具体买卖动作 | pending |
| EV 是策略入场资格，负 EV 不能靠仓位管理救活 | `courses/Phase-A/Risk Management 风险管理/RM01-风险数学与资金曲线/lessons/L7-期望值与几何增长.md` | EV 的落地读取交给 RM02/SV02 | pending |

## 2. Model Caveats To Keep Visible

- Kelly 假设 `p` 和 `b` 可估计；实盘参数误差由 RM02 处理。
- 简化 risk of ruin 公式只服务直觉；真实交易路径应使用 Monte Carlo 对拍。
- `source_validated_at` 在联网核验前保持 `pending`。

## 3. Assessment Hooks

- 推导 `f*=(bp-q)/b`。
- 解释为什么 `f>2f*` 可能让正 EV 系统出现负几何增长。
- 比较同一胜率下不同单笔风险占比的 ruin 量级。
- 说明本课为什么不能写“买多少股”。

# MQ01 Kelly and Risk of Ruin Notes

> R2 skeleton。MQ01 强调概率直觉；严格推导和动作落地分别回到 RM01/RM02。

## 1. Teaching Role

| topic | MQ01 role | upstream/downstream | source_validated_at |
|---|---|---|---|
| EV | 用概率和赔率判断交易是否正期望 | RM01 L7 / SD01 | pending |
| Kelly | 作为“胜率 + 赔率 -> 下注比例”的概率题 | RM01 L8 / RM02 L3 | pending |
| Risk of ruin | 作为“正 EV 也可能死于仓位”的生存题 | RM01 L1 / RM02 L2 | pending |
| Bayes | 用新信息更新交易假设概率 | SV02 / RG01 | pending |

## 2. Problem Patterns

- 给定 `p,b`，算 EV、Kelly、半 Kelly。
- 给定连亏概率，解释样本路径压力。
- 给定先验与事件命中率，做 Bayes 更新。
- 给定小样本胜率，列出不能下结论的原因。

## 3. Boundaries

- 不重写 RM01 的 Kelly 求导。
- 不写 RM02 的具体股数和止损动作。
- 不把 Bayes 示例或 textbook 引用标记为已核验。

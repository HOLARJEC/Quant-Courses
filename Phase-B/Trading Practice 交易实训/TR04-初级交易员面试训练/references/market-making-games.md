---
course: TR04
doc: market-making-games
status: skeleton
source_validated_at: 待联网核验
---

# Market Making Game Templates

> 用途：训练 fair value、bid/ask、spread、inventory skew、成交后更新。规则为内部训练模板，真实公司面试规则待联网核验。

## 1. 单轮记录表

| 字段 | 填写 |
|---|---|
| game_id | TR04-MMG-001 |
| product | 虚拟资产 / 骰子和 / 卡牌点数 / 事件合约 |
| information_set | 已知信息 |
| fair_value | 我的公允价值估计 |
| bid | 买价 |
| ask | 卖价 |
| spread_reason | 报价宽窄理由 |
| inventory_before | 开始库存 |
| trade | bought / sold / no_trade |
| inventory_after | 结束库存 |
| new_information | 成交或外部信息 |
| updated_quote | 更新后的报价 |
| pnl_mark | 训练用 mark-to-fair，不作真实交易口径 |
| source_validated_at | 待联网核验 |

## 2. 基础游戏：未知数字报价

```text
规则：
  1. 面试官设定一个隐藏值 V，或给出能推断 V 的概率结构。
  2. 候选人给出双边报价 bid / ask。
  3. 面试官选择与候选人成交或不成交。
  4. 每次成交后，候选人更新 fair value、库存和下一轮报价。

回答要求：
  - 先说 fair value。
  - 再说 spread 宽度来自不确定性、风险预算和库存。
  - 最后说在买入或卖出后如何 skew 下一轮报价。
```

## 3. 骰子 / 卡牌类模板

| 场景 | 训练重点 | 常见陷阱 |
|---|---|---|
| 两个骰子点数和 | 概率分布不是均匀的 | 把 2-12 当作等概率 |
| 抽一张牌的点数 | 样本空间和条件信息 | 忘记已抽出牌 |
| 多轮信号更新 | Bayesian updating 直觉 | 新信息只改方向，不改幅度 |

## 4. 库存偏斜规则

| 库存状态 | 报价倾向 | 解释 |
|---|---|---|
| long | 降低 bid，降低 ask 或收窄卖出意愿 | 鼓励减仓，控制继续买入风险 |
| short | 提高 bid，提高 ask 或收窄买回意愿 | 鼓励回补，控制继续卖出风险 |
| flat | 围绕 fair value 对称报价 | 无库存压力时主要反映不确定性 |

## 5. 复盘问题

- fair value 是否随新信息更新，而不是机械维持原值？
- spread 是因为不确定性、库存、对手选择权，还是只是随口报宽？
- 成交后是否能解释为什么下一轮报价偏移？
- 是否知道何时拒绝报价、撤价或扩大 spread？
- 是否把正期望交易和无限加仓混为一谈？

---
course: TR04
doc: interview-question-bank
status: skeleton
source_validated_at: 待联网核验
---

# Interview Question Bank Skeleton

> 用途：沉淀 probability、EV、mental math、game theory prompt 训练。题源和外部事实均待联网核验；当前只提供分类、记录字段和自测模板。

## 1. 题目记录字段

| 字段 | 填写 |
|---|---|
| id | TR04-Q-001 |
| category | probability / EV / mental_math / game_theory / communication |
| prompt | 题面 |
| assumptions | 主动声明的假设 |
| solution_outline | 关键步骤，不写长篇推导 |
| final_answer | 数字或判断 |
| common_traps | 条件概率、单位、遗漏风险、过度下注等 |
| time_limit | 目标完成时间 |
| source | internal / 待补外部来源 |
| source_validated_at | 待联网核验 |

## 2. Probability 概率

训练目标：快速识别样本空间、条件更新、独立性和停止规则。

| id | prompt 模板 | 验收点 |
|---|---|---|
| TR04-P-001 | 骰子 / 硬币 / 扑克抽样后，给出某事件概率 | 先定义样本空间，再计算 |
| TR04-P-002 | 已知部分信息后更新某事件概率 | 明确条件事件，避免把先验当后验 |
| TR04-P-003 | 连续观察信号后更新胜率 | 能说明每个信号如何改变判断 |

## 3. EV 期望值

训练目标：把赔率、胜率、亏损上限和下注规模放在同一张表里。

| id | prompt 模板 | 验收点 |
|---|---|---|
| TR04-EV-001 | 给定 payoff table，判断是否正期望 | 写出 `EV = Σ 概率 × payoff` |
| TR04-EV-002 | 给定赔率，求盈亏平衡胜率 | 能把赔率转换为 break-even probability |
| TR04-EV-003 | 正期望但高波动游戏，问是否重仓 | 说明资本约束、破产风险和仓位上限 |

## 4. Mental Math 心算

训练目标：在压力下保持单位、数量级和近似误差可控。

| id | prompt 模板 | 验收点 |
|---|---|---|
| TR04-MM-001 | 百分比、基点、涨跌幅换算 | 单位清楚，误差可解释 |
| TR04-MM-002 | 快速估算分数、组合数或概率 | 先给近似，再给校正 |
| TR04-MM-003 | 多步收益、亏损、仓位换算 | 中间步骤口述清楚 |

## 5. Game Theory Prompt 博弈表达

训练目标：讲清对手、信息、策略、激励和均衡直觉。

```text
题目：
  你和另一位交易员同时报价 / 出价 / 选择是否交易。规则如下：____

回答结构：
  1. 玩家是谁？
  2. 每个玩家知道什么、不知道什么？
  3. 我的目标函数是什么？
  4. 对手最可能如何响应？
  5. 我的策略如何随新信息调整？
  6. 哪个假设一旦改变，结论会变？
```

## 6. 错题复盘

| 日期 | 题号 | 错因 | 正确方法 | 下次触发提醒 |
|---|---|---|---|---|
| ____ | ____ | 计算 / 条件 / 表达 / 风险 | ____ | ____ |

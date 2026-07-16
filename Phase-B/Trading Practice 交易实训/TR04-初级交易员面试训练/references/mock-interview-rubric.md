---
course: TR04
doc: mock-interview-rubric
status: skeleton
source_validated_at: 待联网核验
---

# Mock Interview Rubric

> 用途：给 TR04 模拟面试打分。此表为内部训练 interview rubric，不代表任何公司官方标准；外部题型和评分口径待联网核验。

## 1. 评分维度

| 维度 | 1 分 | 3 分 | 5 分 |
|---|---|---|---|
| 概率与条件更新 | 样本空间混乱 | 能算基础概率但解释不稳 | 主动定义条件并随信息更新 |
| EV 与风险 | 只给直觉答案 | 能算 EV，风险解释粗略 | 同时说明 EV、方差、仓位和破产风险 |
| 心算与数量级 | 单位错、数量级错 | 结果大致正确但过程慢 | 近似快，误差边界清楚 |
| Market making | 只报单边或固定报价 | 能给 bid/ask，但更新慢 | fair value、spread、inventory skew 都能解释 |
| 博弈表达 | 忽略对手反应 | 能说出基本 trade-off | 明确玩家、信息、激励和策略响应 |
| 沟通与纠错 | 沉默或硬撑错误 | 能在提示后修正 | 主动讲假设、发现错误并重算 |

## 2. 通过线

| 结论 | 条件 |
|---|---|
| Go | 总分 >= 24，且无 1 分维度 |
| Conditional Go | 总分 18-23，且可在两周内补齐短板 |
| No-Go | 总分 < 18，或概率/EV/沟通任一维度为 1 |

## 3. 面试记录模板

```text
日期：
模拟面试官：
轮次：
题型覆盖：
  [ ] Probability
  [ ] EV
  [ ] Mental math
  [ ] Market making game
  [ ] Game theory prompt

总分：
最低维度：
最强维度：
必须复盘的 3 个错误：
  1.
  2.
  3.
下一次训练重点：
```

## 4. 红线

- 不声明假设就直接给数字。
- 算错后不愿回到样本空间或 payoff table。
- 把正期望等同于重仓。
- Market making 报价无法解释 spread 或库存偏斜。
- 在不知道题源是否可靠时，把外部题目当作官方标准。

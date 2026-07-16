---
course: RM04
title: 压力测试与尾部风险 · 课程索引
doc: README
status: draft
source_validated_at: pending / 待联网核验
---

# RM04 压力测试与尾部风险

> Phase B 风险补强课。RM04 负责回答：当市场走到常态指标之外，组合会亏多少、为什么亏、还能不能接受，以及失败后该降仓、对冲、暂停还是补证据。

## 文件导览

| 文件 | 用途 |
|---|---|
| [syllabus.md](./syllabus.md) | 课程定位、边界、交付物 |
| [lessons/L1-压力测试不是预测最坏一天.md](./lessons/L1-压力测试不是预测最坏一天.md) | 压力测试目的、类型和反直觉点 |
| [lessons/L2-VaR-ES与肥尾直觉.md](./lessons/L2-VaR-ES与肥尾直觉.md) | VaR、ES、肥尾和过度解释风险 |
| [lessons/L3-情景设计失败解释与仓位反推.md](./lessons/L3-情景设计失败解释与仓位反推.md) | 情景设计、损失计算、失败解释和仓位反推 |
| [examples/stress-scenario-pack-example.md](./examples/stress-scenario-pack-example.md) | 压力情景包样例 |
| [stress-test-checklist.md](./stress-test-checklist.md) | 学习者自查清单 |
| [review-checklist.md](./review-checklist.md) | 评审清单 |
| [references/README.md](./references/README.md) | 待核验来源骨架 |

## 本课通过线

- 能把一个宽泛恐惧写成可计算情景：冲击变量、方向、幅度、影响路径、组合损失。
- 能解释 VaR 与 ES 的区别，并说明它们为什么不能替代情景设计。
- 能至少完成历史情景、假设情景、反向压力测试各一个。
- 能把压力损失反推出仓位上限或策略停用条件。
- 能写清所有外部事实、历史事件、制度口径和数据来源仍为 `pending / 待联网核验`。

## 推荐学习顺序

1. 先读 L1，建立"压力测试不是预测"的口径。
2. 再读 L2，用损失分布理解 VaR/ES，但不要把分位数当承诺。
3. 最后读 L3，把情景变成组合损失和动作阈值。
4. 填写 `examples/stress-scenario-pack-example.md` 的同款情景包。
5. 用 `stress-test-checklist.md` 自查，再交给 `review-checklist.md` 评审。

## 与相邻课程的接口

- 从 RM03 读取：组合权重、行业/主题集中度、基础 VaR 或波动率指标。
- 向 RM05 输出：压力情景下需要退出的头寸、可能无法成交的规模和时间窗口。
- 向 EX03 输出：熔断阈值、降仓阈值、暂停策略条件。
- 向 IC01/CAP01 输出：压力测试证据、失败解释和风险动作。

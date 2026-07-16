---
course: TR04
status: draft
title: 初级交易员面试训练
tier: sidecar
source_validated_at: pending / 待联网核验
---

# TR04 初级交易员面试训练 · Syllabus

## 1. 课程编号与名称
**TR04 · 初级交易员面试训练**（Junior Trader Interview Training）

## 2. 一句话定位
把概率、期望值、心算、报价、做市游戏和博弈表达练成可面试输出的肌肉记忆，服务初级交易员 / trading intern / quant trader 面试。

## 3. 前置 / 后续
- **前置：** [[MQ01]] 交易概率与统计直觉、[[QF04]] 交易底层逻辑、[[RM01]] 风险数学
- **并行：** [[TR02]] 模拟交易实训（真实交易纪律）、[[SD01]] 策略实验课（知道策略类型）
- **后续：** 若转向更硬核研究岗，补 [[MQ02]]；若转向衍生品/做市，补 Phase C [[MQ03]] / [[DV03]]

## 4. 为什么这门课存在
现有课程能训练研究、数据、风控、执行闭环，但量化交易员面试有独立题型：快速概率、EV、条件更新、market making game、报价解释、心算压力、对手盘思维。这些题不是多读策略课就能自然通过，需要专门训练。

本课是 Phase B sidecar，不是主线必修。只有当目标明确包含初级交易员/交易助理/prop trader 面试时才启动。

## 5. 学完能得到什么能力
- 快速计算期望值、赔率、盈亏平衡概率和下注规模
- 在不完整信息下更新 fair value，并给出 bid/ask quote
- 解释报价宽窄、库存偏斜、风险上限和撤价理由
- 在骰子、扑克、抽样、停时类题目中识别条件概率和陷阱
- 用清晰语言讲出 trade-off，而不是只给数字答案

## 6. 核心问题（3-5 条）
1. 一个游戏正期望，为什么仍然不能重仓下注？
2. market making game 里，fair value、spread、inventory skew 分别怎么决定报价？
3. 面试官给出新成交/新信息后，如何快速更新概率和报价？
4. 什么样的题是在考心算，什么样的题是在考风险思维？
5. 答错数字后，如何用合理假设和纠错过程保住沟通分？

## 7. 最小交付物
- 一套 100 题《概率/EV/心算训练记录》：记录题型、错误原因、复盘
- 10 轮 market making mock：每轮保存 fair value、quote、成交、库存、复盘
- 一份《交易员面试表达模板》：如何讲假设、计算、报价、风险、更新

## 8. Lesson 路线

| lesson | 主题 | 训练产出 |
|---|---|---|
| L1 | 概率 EV 与风险表达 | `TR04-probability-ev-log.md` |
| L2 | 心算校准与数量级检查 | `TR04-mental-math-calibration.md` |
| L3 | Market Making 游戏与报价更新 | `TR04-market-making-rounds.md` |
| L4 | 模拟面试流程与 Rubric 复盘 | `TR04-mock-interview-sheet.md` |

## 9. 暂缓范围
- 正式概率论和统计推导 → 交给 [[MQ01]] / [[MQ02]]
- 市场微观结构机制本体 → 交给 [[QF04]] / [[QF03]]
- 实盘交易能力证明 → 交给 [[TR02]] / [[TR03]]
- 简历项目包装与行为面试 → 可另设求职材料模块，本课只管交易题型

---
*sidecar draft syllabus：仅在求职目标需要时启动，不挤占 Phase B alpha 工业化主线。真实题源、公司流程和评分口径均为 pending / 待联网核验。*

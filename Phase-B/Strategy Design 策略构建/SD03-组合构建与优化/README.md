---
course: SD03
title: 组合构建与优化 · 课程索引
doc: README
status: draft
source_validated_at: pending / 待联网核验
---

# SD03 组合构建与优化

> Phase B 策略设计课。SD03 消费 SD02/SD04 给出的候选资产、信号分数或策略 sleeve，把它们转成带权重、带约束、可检查、可再平衡的组合。

## 文件导览

| 文件 | 用途 |
|---|---|
| [syllabus.md](./syllabus.md) | 课程定位、边界、lesson 路线和交付物 |
| [lessons/L1-从信号到权重.md](./lessons/L1-从信号到权重.md) | 从因子分数、策略信号或事件机会转成目标权重 |
| [lessons/L2-协方差直觉与风险预算.md](./lessons/L2-协方差直觉与风险预算.md) | 理解相关性、波动和风险贡献，不把资金权重误当风险权重 |
| [lessons/L3-约束换手与可执行组合.md](./lessons/L3-约束换手与可执行组合.md) | 把行业、单票、换手、流动性和交易成本约束写成组合规则 |
| [lessons/L4-优化器失灵与稳健替代.md](./lessons/L4-优化器失灵与稳健替代.md) | 识别均值-方差优化器的输入敏感、角点解和伪精确问题 |
| [examples/portfolio-construction-example.md](./examples/portfolio-construction-example.md) | A 股教学组合构建样例，所有外部事实待核验 |
| [review-checklist.md](./review-checklist.md) | 组合进入回测、模拟盘或投委会前的审查清单 |

## 本课通过线

- 能解释“选股好”为什么不等于“该重仓”，并能写出从信号到权重的转换规则。
- 能用组合方差、边际风险贡献和风险预算判断集中度，而不是只看持仓金额。
- 能把单票、行业、风格、换手、流动性、成本和禁买条件落成可检查约束。
- 能同时提交一个朴素基线组合和一个约束优化组合，并说明为什么不盲信优化器。
- 能对输出组合给出 `Go / Conditional Go / No-Go`，并列明待联网核验事项。

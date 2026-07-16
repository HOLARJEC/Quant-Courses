---
course: SV03
title: Walk-Forward 与稳健性 · 课程索引
doc: README
status: draft
source_validated_at: pending / 待联网核验
---

# SV03 Walk-Forward 与稳健性

> Phase B 验证课。SV03 负责把一次性样本外结果升级成滚动、时序正确、能经受参数漂移和市场状态变化质询的稳健性证据。

## 文件导览

| 文件 | 用途 |
|---|---|
| [syllabus.md](./syllabus.md) | 课程定位、边界、产出物和考核标准 |
| [lessons/L1-WalkForward折设计与时间边界.md](./lessons/L1-WalkForward折设计与时间边界.md) | 训练窗、验证窗、滚动窗、锚定窗、扩展窗 |
| [lessons/L2-PurgedEmbargo与泄漏防线.md](./lessons/L2-PurgedEmbargo与泄漏防线.md) | 随机 K-fold、标签重叠、purge/embargo 的直觉 |
| [lessons/L3-稳健性判读参数漂移与放行裁决.md](./lessons/L3-稳健性判读参数漂移与放行裁决.md) | 折级证据、参数稳定性、edge decay 和裁决 |
| [examples/walk-forward-report-example.md](./examples/walk-forward-report-example.md) | Walk-forward 报告样例 |
| [review-checklist.md](./review-checklist.md) | 上线前稳健性审查清单 |
| [references/](./references/README.md) | 待联网核验的 reading/tool/problem 骨架 |

## 本课通过线

- 能把“全样本回测很好”改写成时序正确的 walk-forward 验证设计。
- 能说明 rolling、anchored、expanding 三种窗口的取舍。
- 能识别随机切分、标签重叠、gap 不足、全样本选参和多次试窗造成的泄漏。
- 能用逐折结果、参数稳定性、成本后收益和 SV02 摘录给出 `Pass / Conditional Pass / Reject`。
- 能在报告中明确所有真实 A 股规则、证券、日期、字段、费用、工具行为和外部方法来源均为 `pending / 待联网核验`。

## 学习顺序

1. 先读 [syllabus.md](./syllabus.md)，确认前置和暂缓范围。
2. 完成 L1 的折表设计，不写任何全样本后验参数。
3. 完成 L2 的泄漏诊断 memo，把错误切分改成时序正确方案。
4. 完成 L3 的折级判读，给出上线前裁决。
5. 对照 [examples/walk-forward-report-example.md](./examples/walk-forward-report-example.md) 和 [review-checklist.md](./review-checklist.md) 复核自己的报告。

## 源验证口径

本课不联网。所有外部事实、工具行为、论文归属、交易制度、费用、证券样本、公告字段、交易日历和真实市场例子一律保持 `pending / 待联网核验`。教学数字只用于说明报告结构和判断逻辑，不代表真实市场结论。

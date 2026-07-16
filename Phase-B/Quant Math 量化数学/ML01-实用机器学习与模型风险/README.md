---
course: ML01
title: 实用机器学习与模型风险 · 课程索引
status: draft
doc: README
source_validated_at: pending / 待联网核验
---

# ML01 实用机器学习与模型风险

> Phase B 补强课。它不是深度学习课，也不是"用模型找圣杯"。它只回答一个问题：当你真的要把机器学习放进量化研究流程时，怎样避免特征泄漏、过拟合、模型漂移和不可解释的上线风险。

## 文件导览

| 文件 | 用途 |
|---|---|
| [syllabus.md](./syllabus.md) | 课程定位、边界、交付物 |
| [lessons/L1-机器学习在量化里到底解决什么.md](./lessons/L1-机器学习在量化里到底解决什么.md) | 建立 ML 在量化中的正确心智模型 |
| [lessons/L2-特征工程交叉验证与泄漏.md](./lessons/L2-特征工程交叉验证与泄漏.md) | 特征、标签、时序验证、泄漏防线 |
| [lessons/L3-模型风险漂移与上线闸门.md](./lessons/L3-模型风险漂移与上线闸门.md) | 模型漂移、概率校准、上线准入 |
| [references/README.md](./references/README.md) | 必读、工具文档和数据契约核验入口 |
| [examples/leakage-example.md](./examples/leakage-example.md) | 泄漏审查样例 |
| [examples/model-evaluation-report-example.md](./examples/model-evaluation-report-example.md) | 模型评估报告样例 |
| [notebooks/README.md](./notebooks/README.md) | 后续 notebook 路线图 |
| [review-checklist.md](./review-checklist.md) | 模型进入评审前的检查清单 |

## 本课通过线

- 能把一个监督学习问题写成 `样本 -> 特征 -> 标签 -> 预测窗 -> 交易动作` 的契约。
- 能解释为什么金融时间序列不能随机 K-fold。
- 能写出一份模型上线前检查清单，明确哪些情况一票否决。

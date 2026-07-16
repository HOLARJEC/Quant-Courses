---
course: SV05
title: 绩效归因与暴露诊断 · 课程索引
doc: README
status: draft
source_validated_at: pending / 待联网核验
---

# SV05 绩效归因与暴露诊断

> Phase B 策略验证课。SV05 负责回答：策略收益到底来自市场、行业、风格、择时、选股、执行，还是无法解释的残差？所有真实市场、证券、指数、行业分类、因子定义、API 和外部来源事实均保持 `pending / 待联网核验`。

## 文件导览

| 文件 | 用途 |
|---|---|
| [syllabus.md](./syllabus.md) | 课程定位、边界、交付物 |
| [lessons/L1-收益分解与基准选择.md](./lessons/L1-收益分解与基准选择.md) | 把总收益拆成基准、beta 和残差 alpha |
| [lessons/L2-暴露矩阵与隐藏押注诊断.md](./lessons/L2-暴露矩阵与隐藏押注诊断.md) | 用持仓权重诊断行业、风格和个股集中度 |
| [lessons/L3-行业风格与市场状态归因.md](./lessons/L3-行业风格与市场状态归因.md) | 区分配置、选择、择时和 regime 依赖 |
| [lessons/L4-执行拖累容量与解释边界.md](./lessons/L4-执行拖累容量与解释边界.md) | 解释回测到实盘的缺口，并写清归因不能解释什么 |
| [examples/sv05-attribution-report-example.md](./examples/sv05-attribution-report-example.md) | SV05 归因诊断报告样例 |
| [review-checklist.md](./review-checklist.md) | 归因报告放行审查清单 |
| [references/](./references/) | 归因、暴露、统计和工具来源骨架 |

## 本课通过线

- 能把策略收益拆成市场 beta、行业/风格暴露、配置/选择贡献、执行拖累和残差 alpha。
- 能说明每个归因结论依赖哪个基准、因子集、行业分类、数据时间戳和统计判据。
- 能用 A 股研究语境写出可复核的暴露诊断报告，但不把任何外部事实写成已核验结论。
- 能给 SD03、TCA01、IC01 和 CAP01 输出 `Pass / Conditional Pass / Reject` 级别的解释边界。

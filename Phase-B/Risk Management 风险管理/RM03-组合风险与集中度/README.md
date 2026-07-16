---
course: RM03
title: 组合风险与集中度 · 课程索引
doc: README
status: draft
source_validated_at: pending / 待联网核验
---

# RM03 组合风险与集中度

> Phase B 风险管理课程。RM03 负责把单标的风控升级为组合风控：风险不是每只股票单独看完就结束，而是看它们是否在同一时间、同一原因、同一流动性条件下一起亏钱。

## 文件导览

| 文件 | 用途 |
|---|---|
| [syllabus.md](./syllabus.md) | 课程定位、边界、lesson sequence 和交付物 |
| [lessons/L1-组合波动率与分散化.md](./lessons/L1-组合波动率与分散化.md) | 用协方差和相关性理解分散化 |
| [lessons/L2-集中度与独立风险源.md](./lessons/L2-集中度与独立风险源.md) | 用行业、主题、持仓权重和有效持仓数识别假分散 |
| [lessons/L3-相关性矩阵与相关性上行.md](./lessons/L3-相关性矩阵与相关性上行.md) | 构造相关性矩阵，理解危机时相关性上行 |
| [lessons/L4-因子暴露与拥挤交易.md](./lessons/L4-因子暴露与拥挤交易.md) | 从名称分散转向风险因子分散，识别 crowding |
| [lessons/L5-风险限额与组合复审.md](./lessons/L5-风险限额与组合复审.md) | 把组合风险诊断转成可执行限额和复审流程 |
| [examples/portfolio-risk-register-example.md](./examples/portfolio-risk-register-example.md) | 组合风险登记表示例 |
| [review-checklist.md](./review-checklist.md) | RM03 课程产出物审查清单 |
| [references/README.md](./references/README.md) | 后续来源核验清单 |

## 本课通过线

- 能用组合波动率公式解释为什么“买很多只”不等于“真的分散”。
- 能把持仓拆成独立风险源，而不是只数股票数量。
- 能识别行业、主题、风格、事件和流动性集中。
- 能用相关性矩阵、集中度表和风险限额表给组合做一次可复核体检。
- 能把所有外部事实、行业分类、证券样例、数据字段和交易规则标为 `pending / 待联网核验`，不伪装成已核验事实。

## 最小交付物

学习者完成本课后，应交付：

1. `risk/portfolio-risk-register.md`：组合持仓、权重、行业/主题/风格标签、集中度和限额状态。
2. `risk/correlation-review.md`：相关性矩阵、组合波动率、相关性簇、相关性上行情景。
3. `risk/portfolio-risk-limits.md`：单票、行业、主题、因子、组合波动、单日 VaR 前置指标和复审触发器。
4. `risk/source-validation-log.md`：行业分类、行情数据、指数成分、财务字段、交易制度和外部资料的 `pending / 待联网核验` 记录。

## 课程边界

- RM03 讲组合层风险诊断和限额，不替代 RM01 的资金曲线数学。
- RM03 讲多标的相互作用，不替代 RM02 的单笔仓位、止损和资金管理。
- RM03 只把 VaR 当组合限额语言的前置指标；尾部、压力测试和极端情景归 RM04。
- RM03 不做容量、成交失败和流动性冲击的完整建模；那部分归 RM05/TCA01。
- RM03 不讲组合优化器实现；风险预算进入 SD03 时再转成建仓算法。

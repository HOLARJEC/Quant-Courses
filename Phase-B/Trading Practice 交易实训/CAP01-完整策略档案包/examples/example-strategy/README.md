---
course: CAP01
doc: example-strategy-readme
type: example
source_validated_at: pending / 待联网核验
---

# EVT-REV-001 公告后反转策略档案包样例

> 用途：展示 CAP01 的完整策略档案包如何把研究证据、数据与回测、风控执行监控、复审退役机制连成一条可审查证据链。所有外部/公司/市场事实、交易规则、费用、数据字段、API、券商能力和示例日期均为 `pending / 待联网核验`；示例数字为教学构造，不代表真实策略表现或投资建议。

## 1. 策略一句话

EVT-REV-001 是一个教学用事件后反转策略样例：在公告后短期价格冲击被验证为可复审候选信号时，只允许小资金模拟盘按预设规则观察成本后表现。

## 2. 当前状态

| 字段 | 内容 |
|---|---|
| strategy_id | EVT-REV-001 |
| current_status | Conditional Go for simulated trading / 模拟盘条件通过 |
| version | v0.3-teaching |
| owner | CAP01 learner |
| next_review_trigger | 20 笔模拟交易后，或 2026-09-30，以先到者为准；日期为教学占位，待联网核验 |
| source_validated_at | pending / 待联网核验 |

## 3. 档案文件

| 文件 | 回答的问题 | 下游用途 |
|---|---|---|
| [research-evidence.md](./research-evidence.md) | 这条策略为什么值得进入验证？证据链是否诚实？ | IC01 评审、RG01 台账 |
| [data-and-backtest-summary.md](./data-and-backtest-summary.md) | 数据、样本、回测、显著性和成本假设是否可复审？ | SV01/SV02/SV04 复查 |
| [risk-execution-monitoring.md](./risk-execution-monitoring.md) | 仓位、止损、成交、TCA 和监控触发如何执行？ | RM02、TR02、TCA01 |
| [review-and-retirement.md](./review-and-retirement.md) | 版本如何变更？何时暂停、降级或退役？ | CAP01 复审、TR03 灰度 |
| [../../review-checklist.md](../../review-checklist.md) | 档案包是否能交给 IC01 或退回补证？ | CAP01 自检、IC01 评审 |
| [../../strategy-dossier-quality-rubric.md](../../strategy-dossier-quality-rubric.md) | 档案包质量如何打分，红线如何退回？ | CAP01 作业评分、IC01 预检 |

## 4. 总体准入结论

本样例的结论是 **Conditional Go / 条件通过**，只适合课堂模拟盘演练：

- 研究假设已被写成可证伪命题，但公告来源、事件日期、证券代码和可得时间仍待联网核验。
- 数据与回测报告展示了应交代的字段、样本、窗口、成本和不确定性，但不声称真实数据已经验证。
- 风控和执行规则可以机械执行，但券商字段、条件单能力、成交可得性、费用和交易制度仍待联网核验。
- 复审和退役触发条件已写清，禁止在触发后继续新增交易。
- 若 IC01 后续改判为 `Go`、`No-Go`、`Paused` 或 `Retired`，本档案必须同步更新 `current_status`、复审触发、暂停/退役原因和回填路径。

## 5. 合格使用方式

- 作为 CAP01 作业的结构样例，学习如何把多个课程产出物收口到一个策略档案。
- 作为 IC01 审查的证据包目录，逐项检查是否缺来源、缺版本、缺复审触发。
- 作为反向模板：任何未标 `pending / 待联网核验` 的外部事实都应退回修正。

## 6. 不合格使用方式

- 把本样例中的标的、日期、收益、滑点、费用或规则当成真实已验证事实。
- 只复制结论，不补自己的 RG01、DE02、SV01、SV02、RM02、TR02 和 TCA01 证据。
- 在缺少复审触发、暂停条件和退役条件时声称策略可以进入实盘。

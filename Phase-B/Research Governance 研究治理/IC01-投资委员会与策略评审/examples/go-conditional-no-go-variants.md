---
course: IC01
doc: go-conditional-no-go-variants
type: example
source_validated_at: pending / 待联网核验
---

# Go / Conditional Go / No-Go Variants

> 用途：给 IC01 评审练习提供三类结论样例。所有外部/公司/市场事实、交易规则、费用、数据字段、API、券商能力和示例数字均为 `pending / 待联网核验`；本文件只示范决策写法，不构成投资建议。

## 1. 共用输入

| 字段 | 样例 |
|---|---|
| strategy_id | EVT-REV-001 |
| hypothesis_id | H-EVT-REV-001 |
| dossier | `CAP01/examples/example-strategy/` |
| evidence_pack | `IC01/examples/evidence-pack-outline.md` |
| source_validated_at | pending / 待联网核验 |

评审人必须先确认同一套输入材料，再改变结论。不能因为想得到 `Go` 而删掉坏证据，也不能因为想保守而把可补证缺口写成永久否决。

## 2. Variant A: Go

```text
final_decision: Go
allowed_stage: simulated trading / 灰度前模拟盘
capital_scope: 教学占位；真实金额 pending / 待联网核验
position_limit: 教学风控上限；真实约束 pending / 待联网核验
review_trigger: 到达预设交易笔数、触发 TCA 异常、或任一来源核验失败
source_validated_at: pending / 待联网核验
```

合格理由：

- RG01 台账、SV01/SV02/SV04 结论、RM02 风控和 TCA01 成本假设能互相引用，且没有关键断链。
- 反方质询已经覆盖数据、统计、归因、成本、风险、执行和行为纪律；剩余问题不会改变是否允许进入当前阶段。
- 暂停条件和复审触发可机械执行，触发后会自动回到 IC01。
- 外部事实仍为 `pending / 待联网核验` 时，`Go` 只能适用于课程演示或明确限定的内部环境。

不合格写法：

- “回测很好，批准上线。”
- “风险可控，后续再看。”
- “费用大概不高。”但没有 TCA01 或待核验标记。

## 3. Variant B: Conditional Go

```text
final_decision: Conditional Go
allowed_stage: small-scope simulated trading / 小范围模拟盘
conditions:
  - 补齐公告可得时间、字段单位、交易日历和费用来源，均保持 pending / 待联网核验直到正式记录
  - 只允许按 CAP01 风控页的仓位和订单限制执行
  - 累计指定交易笔数或触发滑点异常后必须复审
auto_downgrade: 任一条件未满足，自动转为 No-Go 或 Paused
source_validated_at: pending / 待联网核验
```

合格理由：

- 主证据链结构完整，但有可被小范围、短周期、低资金或补证任务控制的缺口。
- 条件写成可检查动作：谁补、补什么、到什么时候、失败后如何降级。
- 未核验事实没有被包装成已验证事实。

不合格写法：

- “Conditional Go，建议谨慎推进。”
- “先小仓试试。”但没有仓位、交易范围、监控阈值或复审日期。
- 把红线问题写成条件，例如数据前视、授权缺失、成本后收益为负。

## 4. Variant C: No-Go

```text
final_decision: No-Go
primary_failure: 数据可得时间与交易决策时间无法对齐；真实状态 pending / 待联网核验
secondary_failure: 成本后收益、滑点或成交质量无法支撑当前结论
required_backfill:
  - RG01: 写明否决死因，防止未来重复试错
  - CAP01: 更新 review-and-retirement.md，标记暂停或退役
  - SV02/TCA01: 保留失败证据和复算入口
source_validated_at: pending / 待联网核验
```

合格理由：

- No-Go 不是“观点保守”，而是存在红线缺口或证据无法支撑准入。
- 死因能被未来检索：数据、统计、归因、成本、风险、执行或纪律中的哪一类失败。
- 退回动作清楚：补证、重做、暂停、退役或永久否决。

不合格写法：

- “暂不通过，继续观察。”
- “等行情好再看。”
- 没有说明回填到 RG01/CAP01 的位置。

## 5. 决策一致性自测

- [ ] 同一份证据包下，结论变化来自证据变化，而不是语气变化。
- [ ] `Go` 有阶段、资金、仓位、监控和复审触发。
- [ ] `Conditional Go` 的条件可检查、可截止、可自动降级。
- [ ] `No-Go` 写清红线死因，并保留失败记录。
- [ ] 所有外部事实、规则、费用、数据字段、API 和示例数字仍为 `pending / 待联网核验`。

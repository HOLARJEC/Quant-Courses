---
course: CAP01
doc: review-checklist
status: draft
source_validated_at: pending / 待联网核验
---

# CAP01 策略档案包 Review Checklist

> 用途：检查一份策略档案包是否能交给 IC01 评审、模拟盘复审或退役归档。CAP01 判的是“档案包是否可审查”，不替代 IC01 的准入结论。所有外部/公司/市场事实、交易规则、费用、数据字段、API、券商能力和示例数字均保持 `pending / 待联网核验`。

## 0. 输入材料

- [ ] strategy_id、version、owner、current_status 和 next_review_trigger。
- [ ] RG01 假设编号、实验登记和死因查重。
- [ ] DE01/DE02 数据字典、来源状态和质量验收。
- [ ] SV01/SV02/SV04 回测、显著性和事件研究摘要。
- [ ] RM02 风控规则、TR02 交易日志或周复盘入口。
- [ ] TCA01 成本、滑点、成交质量和执行改进记录。
- [ ] IC01 Go / Conditional Go / No-Go 结论或待评审草案。

## 1. 档案结构完整性

- [ ] README 能在 5 分钟内说明策略状态、版本、文件导览、当前结论和 pending 边界。
- [ ] `research-evidence.md` 写清假设、证据链、反方解释、good/bad 写法。
- [ ] `data-and-backtest-summary.md` 写清数据契约、样本边界、成本后结果、不能升级条件。
- [ ] `risk-execution-monitoring.md` 写清仓位、订单、TCA、监控和暂停动作。
- [ ] `review-and-retirement.md` 写清版本记录、复审计划、暂停、降级和退役条件。
- [ ] 所有文件互相链接，没有只存在于口头说明的关键证据。

## 2. IC01 闸门对齐

- [ ] 档案状态只使用可审查状态：Research、Review、Conditional Go、Go、Paused、Downgraded、Retired、No-Go。
- [ ] `Conditional Go` 必须写清条件、交易范围、仓位限制、监控阈值、复审日期和自动降级规则。
- [ ] `Go` 必须绑定当前阶段，不得默认等于真实实盘可交易。
- [ ] `No-Go` / `Retired` 必须写清死因，并回填 RG01、SV02、TCA01 或 RM02。
- [ ] 触发暂停或退役后，档案禁止继续新增交易计划，直到 IC01 复审。

## 3. 证据链质量

- [ ] 每个结论都能追到上游课程文件或待补证任务。
- [ ] 外部事实、交易制度、数据字段、费用、API 和券商能力没有被标成已验证。
- [ ] 示例数字明确为教学构造或 `pending / 待联网核验`。
- [ ] Good example 展示完整证据链，bad example 展示缺来源、缺版本、缺复审触发为什么不合格。
- [ ] 反方解释没有被删掉；它要么被证据压制，要么改变准入结论。

## 4. 执行与复审质量

- [ ] 交易规则能被第三方按字段执行，不依赖“看情况”。
- [ ] TCA 异常、连续亏损、数据源失效、费用变化和手动覆盖都有复审动作。
- [ ] 版本变更写清原因、影响范围和是否需要重新评审。
- [ ] 退役后保留失败证据，不能删除历史记录或复用旧结论。

## 5. 红线

任一项为真，CAP01 结论应为 `不合格` 或 `退回补证`：

- [ ] 找不到 RG01 假设编号或实验登记。
- [ ] 数据来源、可得时间、字段单位或复权口径缺失，却声称可交易。
- [ ] 成本后结果、显著性或 TCA 证据无法支撑当前状态。
- [ ] 没有客观暂停、降级、退役或复审触发。
- [ ] IC01 结论与 CAP01 当前状态不一致。
- [ ] 未核验外部事实被写成已验证事实。

## 6. 复核记录模板

```text
review_date: pending / 待联网核验
strategy_id:
version:
reviewer:

structure_result: 合格 / 条件合格 / 不合格
evidence_result: 合格 / 条件合格 / 不合格
ic_gate_alignment: Go / Conditional Go / No-Go / 待评审

must_fix_before_next_gate:
  -

required_backfill:
  - RG01:
  - IC01:
  - TCA01/RM02/SV02:

source_validated_at: pending / 待联网核验
```

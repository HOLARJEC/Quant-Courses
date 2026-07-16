---
course: DE03
doc: review-checklist
status: draft
source_validated_at: pending / 待联网核验
---

# DE03 Review Checklist

> 用途：审查基本面数据资产是否可以交给 SD02/SV04 做 draft 研究。DE03 只判断数据资产的时间语义、版本和核验状态，不判断因子有效性。

## 0. 输入材料

- [ ] 基本面 PIT fact table。
- [ ] 字段字典：字段名、单位、币种、报表类型、口径。
- [ ] timestamp model：`report_period`、`announcement_time`、`signal_effective_at`。
- [ ] 重述/修订版本表或 snapshot lineage。
- [ ] `api-validation-log.md` 中的来源、字段、时间戳和 ToS 核验记录。

## 1. 时间语义

- [ ] `report_period` 不被用作信号可用日期。
- [ ] 每条事实有 `announcement_time` 或明确 timestamp gap marker。
- [ ] 每条事实有 `timestamp_precision`，date-only/unknown 有保守滞后。
- [ ] `signal_effective_at` 是下游唯一允许使用的信号时间。
- [ ] 交易日历、时区、决策截点仍为 `pending / 待联网核验` 时，没有给出正式结论。

## 2. PIT 与版本

- [ ] 同一 `code + report_period + field_name` 可保留多个版本。
- [ ] 每个版本有 `version_id` 和 `version_observed_at`。
- [ ] `as_of` 查询不会读取未来披露或未来版本。
- [ ] 重述/修订不会覆盖旧版本。
- [ ] 数据源若可能静默覆盖历史，validation log 明确记录风险。

## 3. 字段与衍生指标

- [ ] 字段单位、币种、合并/母公司口径、报表类型均有字段字典记录。
- [ ] TTM/YoY/QoQ/ratio 记录 input facts、input versions 和 derived availability。
- [ ] 衍生指标生效时间不早于任何输入事实。
- [ ] 基本面 join 到价格或 universe 时引用 DE02-governed asset。

## 4. No-Go 红线

任一项为真，应判 `No-Go`：

- [ ] 回测按 `report_period` 直接 join 财务字段。
- [ ] 只保留当前最新财务值，无法回放历史版本。
- [ ] 缺公告时间戳却声称 PIT 无前视。
- [ ] 字段单位或口径未核验，却进入正式策略结论。
- [ ] 真实 vendor/API/company/source facts 未保持 `pending / 待联网核验` 或未写 validation log。

## 5. 复核记录模板

```text
评审日期：______
数据资产版本：______
样本范围：______
来源/API/公告/字段核验：pending / 待联网核验

时间语义：[ 合格 / 条件合格 / 不合格 ]
PIT 与版本：[ 合格 / 条件合格 / 不合格 ]
字段字典：[ 合格 / 条件合格 / 不合格 ]
衍生指标 lineage：[ 合格 / 条件合格 / 不合格 ]

最终结论：[ Go / Conditional Go / No-Go ]
必须修复：
  -
必须回填：
  - DE03 references/api-validation-log.md：______
  - SD02 factor input note：______
  - SV04 event/fundamental alignment note：______
```

---
course: QM03
doc: review-checklist
status: draft
source_validated_at: pending / 待联网核验
---

# QM03 预期差与市场反应 Review Checklist

> 用途：判断一份预期差笔记是否可以交给 [[SV04]] 做事件研究，或应退回 QM03 补预期、surprise、反应窗口和来源核验。

## 0. 输入材料

- [ ] `expectation-gap-note.md`
- [ ] `surprise-table.md`
- [ ] `reaction-window-map.md`
- [ ] `hypothesis-card.md`
- [ ] 待核验来源清单：analyst consensus、company result、announcement timestamp、vendor/API、market reaction、source facts 均标为 `pending / 待联网核验`

## 1. 预期基线

- [ ] 写清事件前市场大概相信什么，而不是只写公司发生了什么。
- [ ] 至少有 3 条预期线索：一致预期、管理层指引、价格前置、估值、行业叙事、同业反应、买方模型假设等。
- [ ] 区分公开信息、市场叙事和研究者自己的判断。
- [ ] 没有把未经核验的一致预期或市场叙事写成确定事实。

## 2. Surprise 口径

- [ ] 每个 surprise 都有 expected、actual、timestamp、source。
- [ ] 指标口径一致：单位、币种、会计口径、调整项、期间、是否一次性项目。
- [ ] 识别 mixed surprise：例如收入 beat 但利润率 miss。
- [ ] 没有使用公告后修正的一致预期解释公告前交易决策。

## 3. 市场反应

- [ ] 明确定义 T0 和首个可交易窗口。
- [ ] 同时观察 T-20/T-5/T-1/T+1/T+5/T+20 中至少三个关键窗口。
- [ ] 比较标的、指数、行业和核心同行。
- [ ] 观察成交量或关注度变化，若数据缺失则标注缺口。
- [ ] 列出至少 3 个替代解释。

## 4. 可检验假设

- [ ] 假设包含 event、expectation_baseline、surprise_variable、direction、window、benchmark、exclusion_rules、failure_condition。
- [ ] 方向明确：正向、负向、mixed 或不可判定。
- [ ] 事件窗明确，不用"长期修复"替代。
- [ ] failure_condition 能推翻或降级假设。
- [ ] 能直接交给 SV04 定义 AR/CAR 检验，能交给 RG01 登记版本。

## 5. Go / Revise / No-Go

### Go to SV04

- [ ] 预期基线、surprise 口径和反应窗口都清楚。
- [ ] 所有外部事实均已标注核验状态。
- [ ] 假设能被推翻，且事件窗和基准可定义。

### Revise in QM03

- [ ] 故事方向有价值，但预期基线不清。
- [ ] surprise 变量太多，需要收敛到 1-3 个关键变量。
- [ ] 反应窗口缺同业/指数/成交量对照。
- [ ] 替代解释不足。

### No-Go

任一项为真，应判 `No-Go`：

- [ ] 只有"利好/利空"结论，没有预期基线。
- [ ] 使用未经核验的真实 consensus、result、timestamp 或 reaction 作为确定事实。
- [ ] 假设没有失败条件。
- [ ] 事件窗无法定义，或多个事件混在一起无法拆分。
- [ ] 结论依赖 vendor/API 字段但字段含义和可得时间均未说明。

## 6. 复核记录模板

```text
review_date:
hypothesis_id:
reviewer:

expectation_baseline: pass / revise / fail
surprise_definition: pass / revise / fail
reaction_window: pass / revise / fail
source_status: pass / revise / fail
hypothesis_quality: pass / revise / fail

decision: Go to SV04 / Revise in QM03 / No-Go
main_gaps:
  -
required_source_validation:
  - analyst consensus: pending / 待联网核验
  - company result: pending / 待联网核验
  - announcement timestamp: pending / 待联网核验
  - vendor/API: pending / 待联网核验
  - market reaction: pending / 待联网核验
  - source facts: pending / 待联网核验
next_owner:
```

## 9. 来源 / 规则核验

- 本 checklist 不核验真实事实，只检查是否正确标注核验状态。
- 所有 analyst consensus、company result、announcement timestamp、vendor/API、market reaction 和 source facts 在正式来源记录前均保持 `pending / 待联网核验`。

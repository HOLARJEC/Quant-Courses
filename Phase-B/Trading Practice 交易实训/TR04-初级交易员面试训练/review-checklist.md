---
course: TR04
doc: review-checklist
status: skeleton
source_validated_at: 待联网核验
---

# TR04 Review Checklist

> 用途：检查 TR04 sidecar 是否作为可教学的面试训练支撑，不误标为主线 active 课程。

## 1. Scope

- [ ] `syllabus.md` 为 `status: draft`、`tier: sidecar`，不标记为主线 active。
- [ ] 本次新增内容只在 TR04 目录内。
- [ ] 没有把 TR04 标记为 Phase B 主线必修。
- [ ] 没有加入未经核验的公司官方题库或真实面试结论。

## 2. Coverage

- [ ] 覆盖 probability 概率题型。
- [ ] 覆盖 EV、赔率、盈亏平衡概率和下注规模。
- [ ] 覆盖 mental math 心算和数量级检查。
- [ ] 覆盖 market making game：fair value、bid/ask、spread、inventory skew、成交后更新。
- [ ] 覆盖 game theory prompt：玩家、信息、激励、响应。
- [ ] 覆盖 mock interview rubric 和 Go/Conditional Go/No-Go 口径。

## 3. Source Validation

- [ ] 所有外部/官方/API/规则事实均保持 pending / 待联网核验状态。
- [ ] 涉及外部来源的文件包含 `source_validated_at: 待联网核验` 或同等 pending 标记。
- [ ] 明确说明题源、规则、评分口径待后续联网核验。

## 4. Artifact Quality

- [ ] Lesson 使用 0-9 结构，先教概念，再给任务和验收。
- [ ] 每个 artifact 写明用途、输入或记录字段、验收点。
- [ ] `examples/README.md` 区分 available examples 和 planned examples，不伪造真实公司题源。
- [ ] `references/README.md` 包含 reference 条目字段模板。

## 5. Upgrade Gate

TR04 从 sidecar draft 升级为更高成熟度前，至少需要：

- [ ] 完成题源和版权边界核验。
- [ ] 扩充 good answer 和 bad answer 样例到覆盖 5 类题型。
- [ ] 补 10 轮 market making mock 完整记录样例。
- [ ] 与 MQ01、QF04、RM01 的 lesson 边界复核一次。

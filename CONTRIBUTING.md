# 贡献指南

## 课程维护原则

1. **事实核验优先于内容扩写。** 在新增 lesson 之前，优先将已有内容的 `pending` 标签核验为实际日期。
2. **保持 10 节 H2 结构。** 所有 lesson 严格使用 §0-§9 固定结构，见 `可读性/课程语言与可读性标准.md`。
3. **保持语言规范。** 教科书基调——"我们"引导推理，"你"关联操作场景。不使用口语化表达。
4. **外部来源标注。** 任何涉及 A 股规则、券商 API、数据字段、税法的内容，必须标注 `source_validated_at`。

## PR 流程

1. Fork 本仓库
2. 修改内容（lesson / example / notebook / reference）
3. 更新受影响的 `review-checklist.md`
4. 提交 PR，附修改说明
5. 至少一人 Review 通过后合并

## 文件命名规范

- Lesson: `L{编号}-{简短标题}.md` 或 `lesson-{编号}-{简短标题}.md`
- Example: `good-{简短标题}.md` / `bad-{简短标题}.md`
- Notebook: `{简短标题}.ipynb`
- Reference: `{类型}-{主题}.md`

## 质量分级

见 `可读性/COURSE-QUALITY-RUBRIC.md`。新增课程最低要求 B 级（syllabus + lesson + 验收 + reference 骨架）。

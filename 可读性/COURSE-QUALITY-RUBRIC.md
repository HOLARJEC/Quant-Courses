# 课程质量分级标准

> 用途：给 `COURSE-STATUS.md`、R2/R3 改造队列和后续多 Agent 审核提供统一口径。

## 1. 分级

| 等级 | 含义 | 最低要求 |
|---|---|---|
| A | 可直接学习、训练、验收 | 有 lesson、任务、验收、reference、样例或可复现实验 |
| B | 可学习，但产品化不足 | 有 syllabus/lesson，讲解能用；缺 references、examples、notebooks 或统一验收 |
| C | 有内容骨架，但训练价值不足 | 可能偏讲义、清单或迁移稿；需要重组为标准训练单元 |
| D | placeholder/card | 只占位或路线卡；不应标 active，不应进入学习主线 |

## 2. 状态字段

| status | 口径 |
|---|---|
| `active` | 当前阶段可学习，且不只是占位 |
| `draft` | 已有可读首版，但缺配套资产或验收 |
| `placeholder` | 只钉课程边界，不可直接学习 |
| `card` | 只保留长期方向或方法卡 |
| `skeleton` | 只补接口、前置、输入/输出和升级条件，不写正式 lesson |
| `sidecar` | 可选旁路课，不占主线学习格 |
| `deprecated` | 已降权或仅保留历史参考 |

## 3. Lesson 标准

lesson 的结构完整性按本节检查；语言、认知负荷、worked example、反馈、卡点恢复和间隔复习另按 [`课程语言与可读性标准.md`](课程语言与可读性标准.md) 审核。结构合格不自动等于适合独立自学。

标准 lesson 应尽量包含以下 0-9 结构：

| 编号 | 标题 |
|---:|---|
| 0 | 学完你必须能做到 |
| 1 | 问题引入 |
| 2 | 核心概念 |
| 3 | 具体例子 |
| 4 | 常见误区 |
| 5 | 动手任务 |
| 6 | 本节验收 |
| 7 | 自测题 |
| 8 | 后续连接 |
| 9 | 来源 / 规则核验 |

每个 lesson frontmatter 推荐字段：

```yaml
course:
lesson:
title:
status:
source_validated_at:
```

## 4. Artifact 标准

关键 artifact 不只登记“文件存在”，还要说明：

- 上游输入是什么。
- 下游谁消费它。
- 合格标准是什么。
- 是否有 good/bad example。
- 是否依赖官方规则或外部数据源。
- 是否需要 `source_validated_at`。

## 5. Phase 口径

Phase A：目标是跑通一条不自欺的个人 alpha 闭环。整体当前按 B 级管理，优先补 references、examples、artifact 索引和 10 节地基课标准化。

Phase B：目标是工业化、组合化和治理化。`ML01`、`TCA01`、`IC01`、`CAP01` 当前按 B 级 draft 管理；其余 placeholder 不应误标 active。

Phase C：长期进阶方向，默认 `placeholder/card`。当前不进入学习主线，不应标 active；只允许必要课程做 skeleton/interface。

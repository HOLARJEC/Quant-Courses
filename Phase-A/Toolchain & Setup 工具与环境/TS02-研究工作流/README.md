# TS02 — 研究工作流

> 代码：TS02 | 状态：active | 节数：2 | 预估学时：约 5 学时（0.5-1 个全职工作日）

## 这门课解决什么问题

本课是 TS 前置层第二课，承接 [[TS01]]（环境已装好），把 Jupyter Lab、Obsidian、Claude Code 织成一套可重复的研究循环。学完本课，你不再是"notebook 堆了一屏、跑过一次就废"——每次研究都会留下可回溯的 kernel/环境/输入/配置/源码/执行/输出七类证据，任何结论都能找到产生它的那次具体运行；你的知识不再散落在脑子和文件里，而是用 Obsidian 双链 + MOC 织成一张可检索的网；Claude Code 作为研究协作者承担结构性工作，但直觉解释、决策、复盘复盘这三件事始终由你亲手完成。

本课解决的核心问题：工具装好了不等于会用——"研究做了但留不下、回不去、连不起"是工作流缺失，不是能力问题。

## 前置与后续

| 前置课程 | 后续课程 |
|----------|----------|
| [[TS01]] 环境与依赖 | [[SV01]] [[SV02]]（Jupyter 检验/日志）、[[SD01]] [[SD02]]（因子探索 notebook 组织）、[[AI01]]（Claude Code 协作）、[[RG01]]（实验登记规范对接） |

## 课程结构

| Lesson | 标题 | 核心内容 |
|--------|------|----------|
| L1 | 本地库栈与 Jupyter | kernel 执行模型、7 类复现证据（kernel/environment/input/config/source/execution/output）、run ID 构造、核心库职责地图、Restart & Run All 验收硬标准 |
| L2 | Obsidian 知识库搭建与 Claude 协作 | 双链 vs 文件夹、概念卡模板与生成效应、MOC 防孤岛、研究日志模板、Claude Code 职责边界与"不能替代的三件事"、三段复盘节奏（晚间/隔天/周末） |

## 学习路径

1. 按 syllabus.md 中的 lessons 顺序学习（L1 → L2）
2. L1 产出：`notebooks/ts02_minimal.ipynb`（Restart & Run All 无报错）+ 《Notebook 运行清单》
3. L2 产出：3 张概念卡（虚拟环境/依赖锁定/向量化运算）+ MOC 链接 + 至少一次晚间复盘
4. 每节完成后对照 review-checklist.md 自检
5. 全部通过后进入后续课程（[[SV01]] [[SD01]] [[AI01]] 等）

## 文件索引

- `syllabus.md` — 课程大纲与考核标准
- `lessons/` — L1 本地库栈与Jupyter、L2 Obsidian知识库搭建与工作流
- `references/` — （待补）
- `examples/` — （待补）
- `review-checklist.md` — 课程审查清单

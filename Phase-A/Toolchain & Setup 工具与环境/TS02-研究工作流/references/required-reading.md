# 必读与推荐阅读

## 必读

| 材料 | 章节 | 为什么读 | 对应 lesson | 读完回答 |
|------|------|----------|-------------|----------|
| 《卡片笔记写作法》(How to Take Smart Notes) — Sönke Ahrens | 第1-3章（双链原理、生成效应、闪念/文献/永久笔记分类） | 本课知识工作流的理论源：理解为什么双链优于文件夹、为什么要自己写直觉解释 | L2（Obsidian 知识库与工作流） | 用自己的话说：双链笔记和传统文件夹分类的根本区别是什么？ |
| Jupyter Lab 官方文档 | Kernel Management 章节 | kernel 是 notebook 可复现的根——理解 kernel 注册、切换、验证的机制，才能避免"装了却 import 不到" | L1（库栈与 Jupyter） | `sys.executable` 输出和 kernel 显示名不一致时，修复路径是什么？ |
| Obsidian 帮助文档 | Linking notes and backlinks / Templates | 双链语法 `[[]]`、Backlinks 面板、Templates 插件配置是本课 L2 实操的核心操作 | L2（Obsidian 知识库与工作流） | 回链面板显示空白的 3 个排查步骤是什么？ |
| 项目内 `BLUEPRINT-v2.md` | §1 设计原则 7（XM 与 AI 的分工） | 理解 Claude Code 在研究中"该做什么、绝不能做什么"的体系级依据 | L2（AI 协作部分） | AI 不能替代的三件事分别是什么？为什么？ |
| 项目内 `obsidian-templates/` | concept-card / daily-journal / weekly-review 三个模板 | 本课产出物（3 张概念卡 + MOC 链接 + 复盘记录）的格式规范来源 | L2（Obsidian 实操） | `⬜ 直觉解释（自己写）` 字段为什么必须亲手填，不能让 AI 代笔？ |

## 选读

| 材料 | 章节 | 用途 |
|------|------|------|
| pandas 官方文档 | 10 minutes to pandas / Essential basic functionality | L1 最小闭环（读数据→算指标）需要的 pandas 最小知识面；够用就行，不追求全面 |
| mplfinance 文档 | Basic Usage / Customizing the plot | L1 画 K 线图实操；看懂怎么加均线、改颜色即可 |
| backtesting.py 文档 | Quick Start Guide / Strategy class | L1 双均线回测演示的 API 参考；本课只跑通闭环，回测方法论见 [[SV01]] |
| akshare 文档 | A 股数据接口 | L1 取数环节的数据源 API；了解有哪些可用接口 |
| Obsidian Graph View 帮助 | Graph View 章节 | 辅助理解 MOC 防孤岛、Graph View 找灰色节点——L2 的实操环节 |
| Markdown 语法参考 | 基础语法（CommonMark） | L2 的笔记写作基础；若已熟练可跳过 |

## 查阅型

| 材料 | 用途 |
|------|------|
| Jupyter Notebook 最佳实践（官方文档及社区指南） | notebook 命名、cell 组织、Restart & Run All 验收标准——L1 的工作流规范落地参考 |
| numpy 文档（Array creation / Math / Random） | L1 中向量化运算、随机种子设置的参考 |
| scipy / statsmodels 文档 | L1 提及的统计与计量库；需要时查阅，不属本课必修 |
| matplotlib / plotly 文档 | L1 提及的可视化库；按需查阅 |
| 项目内范例卡 `01-Concepts/双均线策略.md` | L2 创建概念卡时的格式参照——看已有范例怎么写 |
| 项目内 [[RG01]] 研究治理 syllabus | 理解本课日志/工作流与正式实验登记的接缝——本课只搭载体，登记规范归 RG01 |

## 官方文档

| 文档 | 用途 | 核验状态 |
|------|------|----------|
| Jupyter Lab 官方文档 | Kernel 管理、执行模型、notebook 格式规范 | pending |
| Obsidian 帮助文档 | `[[wikilink]]` 语法、Backlinks、Templates 插件、Graph View | pending |
| Obsidian 官网 | 安装包下载、vault 创建引导 | pending |
| pandas 官方文档 | 数据清洗/计算的最小知识面 | pending |
| mplfinance (GitHub) | K 线图绘制 API | pending |
| backtesting.py 官方文档 | Strategy 类、Backtest 类 API | pending |
| akshare 文档 | A 股数据接口定义 | pending |
| Python venv 文档 | 虚拟环境创建与激活机制 | pending |
| ipykernel 文档 | kernel 注册命令 `python -m ipykernel install` | pending |
| Markdown 语法规范 (CommonMark) | 笔记写作基础语法 | pending |
| numpy 官方文档 | 向量化运算、随机数生成 | pending |

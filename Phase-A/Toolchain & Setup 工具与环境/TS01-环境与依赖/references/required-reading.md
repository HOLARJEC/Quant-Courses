# 必读与推荐阅读

## 必读

| 材料 | 章节 | 为什么读 | 对应 lesson | 读完回答 |
|------|------|----------|-------------|----------|
| Python `venv` 官方文档 | 全文（重点：创建虚拟环境、激活/退出、`--system-site-packages` 的含义） | 理解虚拟环境的隔离机制——本课的地基。不读透这一点，后续"可复现"全部悬空 | L1、L2 | ①虚拟环境"隔离"了什么？②为什么提示符显示 `(.venv)` 不等于激活成功？ |
| pip 用户指南 | Installing Packages、Requirements Files、`pip freeze` 章节 | 理解依赖声明 vs 锁定 vs 快照三种文件的分工；掌握 `pip freeze` 的语义边界——它不是锁文件 | L1、L2 | ①`pip freeze > requirements.txt` 为什么不是环境管理？②声明文件和锁定文件各解决什么问题？ |
| 项目 `requirements.txt` | 全文（12 个包及其分组注释） | 本课的依赖事实源——哪些包、为什么装、对应哪个下游族。下游 AI01/SV02 报 ModuleNotFoundError 的根多在此 | L2 | ①12 个包是否全部在 `.venv` 中可 import？②运行期依赖和开发期依赖你分得清吗？ |
| 项目 `data/fetcher.py` | `get_stock_daily` 函数及 `allow_sample` 参数设计 | 理解 fetcher 的安全设计——网络失败默认抛异常而非静默返回 GBM 假数据；理解为什么这对喂 AI/回测的数据至关重要 | L1、L2 | ①`allow_sample=False` 是设计还是 bug？②为什么不能把假数据当成真数据喂给回测？ |
| 体系文档 `BLUEPRINT-v2.md` | §1 设计原则、§2 TS 前置层定位 | 理解 TS01 在全体系中的"物理地基"角色——为什么环境不可复现 = 后面所有回测结果作废 | 全部 | ①TS01 被哪些下游学科系依赖？②为什么蓝图 v2 把 TS 从"备注"提升为独立前置层？ |

## 选读

| 材料 | 章节 | 用途 |
|------|------|------|
| akshare 官方文档 | 接口概览、`stock_daily` 等 A 股接口 | 理解本课数据主源的能力边界和接口规范；接口更新频繁，函数名不要凭记忆写 |
| backtesting.py 官方文档 | Getting Started、Example Strategies、`backtesting.test` 模块 | 理解本地回测引擎的基本用法；L2 回测引擎自检需要用 `backtesting.test` 样本数据 |
| Jupyter 官方文档 | Kernel 管理（`sys.executable` 诊断、kernel 与 venv 绑定） | 解决"终端 pip list 能看到包、notebook 里 import 报错"的高频坑——kernel 指向了错误的解释器 |
| 聚宽 JoinQuant 平台文档 | 注册与上手、在线 IDE 使用、策略模板（双均线）、回测功能 | L3 需要在聚宽平台克隆双均线策略并跑回测；理解云端 vs 本地 backtesting.py 的分工（侦察工具 vs 主战场） |
| Git 基础教程（Pro Git 或官方文档） | 基本操作（clone、commit、status、log）、`.gitignore` | 项目管理和版本控制基础；课程代码和产出物需用 Git 管理 |
| tushare 官方文档 | 接口概览、A 股数据覆盖 | 理解为何本课暂缓 tushare——选型是匹配约束而非比好坏；知道它存在及定位即可 |

## 查阅型

| 材料 | 用途 |
|------|------|
| Python 官方文档（标准库：`sys`、`os`、`subprocess`） | 排错时查解释器路径、环境变量语义 |
| VS Code / Cursor Python 环境配置文档 | 配置 IDE 的 Python interpreter 指向项目 `.venv`；配置 Jupyter kernel |
| `pip check` 官方说明 | 验证已安装包的依赖一致性——`pip check` 能发现版本冲突，是 freeze 之外的另一种验证维度 |
| PyPI 包支持矩阵与 Python 版本兼容性 | Python 3.14.5 较新，某些包可能无预编译 wheel——安装失败时查此处而非盲目换版本 |
| `python -m venv --help` | venv 完整参数速查（`--clear`、`--upgrade`、`--without-pip` 等） |

## 官方文档

| 文档 | 用途 | 核验状态 |
|------|------|----------|
| Python `venv` — https://docs.python.org/3/library/venv.html | 虚拟环境创建与管理的权威参考 | pending |
| pip 用户指南 — https://pip.pypa.io/en/stable/user_guide/ | 依赖安装、requirements 文件格式、freeze 命令的权威参考 | pending |
| akshare 文档 — https://akshare.akfamily.xyz/ | 数据接口的官方说明；接口更新频繁，以官方文档为准 | pending |
| backtesting.py 文档 — https://kernc.github.io/backtesting.py/ | 本地回测引擎 API 和示例的权威参考 | pending |
| 聚宽 JoinQuant — https://www.joinquant.com/ | 云端回测平台；平台 UI/政策以登录后为准 | pending |
| Python 标准库文档 — https://docs.python.org/3/library/index.html | 解释器、sys、os 等模块的语义参考 | pending |
| Jupyter 官方文档 — https://docs.jupyter.org/ | Kernel 管理、notebook 配置的权威参考 | pending |
| Git 官方文档 — https://git-scm.com/doc | 版本控制的权威参考 | pending |

> **注意：** 以上所有外部链接和版本标注均标记为 `pending`，需在学习时逐条实测核验后更新状态。课程对"可复现"的定义之一就是——不以未核验的外部文档作为事实源。

---
simulated: true
document_type: 不合格交付物示例
course: TS01
---

# 我的环境配置记录

> 记一下怎么配的环境，免得以后忘了。

---

## Python 安装

Python 3.10 装好了，能用。

> [!warning] **问题：缺少 Python 具体版本号和解释器路径**
> 只写"Python 3.10"没有意义——3.10.0 vs 3.10.13 的行为可能不同；只写"装好了"没有 `which python` 的绝对路径，不知道用的是系统 Python 还是虚拟环境，也就无法确认后续所有 `pip install` 到底装到了哪里。五层环境身份诊断的第一层和第二层（OS/架构、解释器路径）全部缺失。
> → 应该：写明 `Python 3.10.13`，并记录 `which python` 的输出完整路径。

---

## 虚拟环境

没弄虚拟环境，直接用系统自带的 Python 就行，省事。

> [!warning] **问题：没有虚拟环境 = 项目间依赖相互污染**
> 全局安装意味着所有项目共用同一套 site-packages。今天装 `pandas 2.0` 跑项目 A，明天项目 B 升级到 `pandas 3.0`——A 就废了，而且你找不到原因。这是 syllabus §10 明确列出的"红线"之一："把包装到全局环境而非 `.venv`，且不自知"。隔离是可复现的地基，没有隔离就没有可复现。
> → 应该：在项目根目录执行 `python3 -m venv .venv && source .venv/bin/activate`，然后用 `which python` 确认指向 `.venv/bin/python`。

---

## 依赖安装

需要的包就这几个，直接 pip install 就行：

```
pip install pandas numpy matplotlib scipy
```

其他包用到再说。

> [!warning] **问题：没有依赖锁定——半年后必炸**
> 没有写版本约束，pip 会在每次安装时解析最新版本。今天装到 `pandas 2.2.2`，三个月后新机器上可能装到 `pandas 3.0`，其中某个函数签名变了，你的回测代码直接报错。Lesson 2 §2.2 明确区分了声明文件（意图）和锁定文件（精确版本），两者缺一不可。"用到再说"的隐患是：你永远不会知道当时用了哪个版本，复现失败时没有任何线索。
> → 应该：用 `requirements.txt` 写明 `pandas>=2.0,<3.0` 表达意图，再用 `pip freeze > requirements.lock.txt` 锁定本次成功安装的精确版本（如 `pandas==2.2.2`）。

> [!warning] **问题：包列表不完整——只列了 4 个，实际项目需要 12 个**
> 你现在可能顺手 import 了 `seaborn`、`tqdm`，但这些从来没有写进依赖声明。半年后重装环境，这些"没写但用了"的包就会变成 `ModuleNotFoundError`——而且是无声的炸弹：你根本不知道少了什么，因为原始记录里就没写。Lesson 2 的核心观点 "装上了 ≠ 装全了"，指的就是这种场景。
> → 应该：把项目实际 import 的所有包逐项列齐（syllabus 规定 12 个），用 `pip install -r requirements.txt` 全量安装，再用一行 import + 对账脚本逐包验证无遗漏。

> [!warning] **问题：没有验证步骤——"装了"不等于"装上了"**
> `pip install` 的返回码是 0 不代表 12 个包全部成功进入 site-packages。某个包可能安装半途失败但 pip 没报终止，或者装到了错误的 Python 路径（比如全局 Python 而非 `.venv`）。这是 syllabus §10 的又一条红线："声称'装好了'但有包实际没装上（没做对账验证）"。Lesson 2 §2.1 的四层验证中，安装层和导入层必须分开记录——安装成功只能证明文件写入了磁盘，导入成功才能证明解释器能找到它们。
> → 应该：执行 `python -c "import numpy, pandas, scipy, statsmodels, backtesting, quantstats, akshare, matplotlib, seaborn, jupyter, requests, tqdm; print('全部 12 个包 import OK')"`，并记录退出码和输出。

---

## 数据源

用 akshare 就行了，pip install 完就能取数据。

> [!warning] **问题：没有数据源连通性自检**
> akshare 装上了不等于能拉回数据。网络不通、DNS 没解析、代理没配、或者 akshare 服务端接口变更了，都会导致运行时才报错。你要区分"环境问题"还是"网络问题"——前者在重建时可修复，后者需要 Conditional Go。Lesson 1 和 Lesson 2 都强调了 fetcher 的 `ConnectionError` 是设计行为（不是 bug），以及外部连通层必须独立验证。
> → 应该：执行 `python -c "import akshare; akshare.stock_zh_a_hist(symbol='000001', period='daily')"`，记录结果（成功返回 DataFrame 或 ConnectionError），并对失败做分类（网络/权限/接口变更），不笼统写"数据源没问题"。

---

## 验证

跑了一遍回测没报错，环境应该没问题。

> [!warning] **问题："跑了一遍没报错"不是可复现证明**
> 你的机器上能跑，可能是因为 site-packages 里积攒了过去半年的安装残留——某个包虽然没写在 requirements 里，但恰好在你的全局环境里存在。换一个人、换一台机器、或者你自己重装系统后，这份记录完全无法指导重建。Lesson 1 §2.3 和 syllabus §4 反复强调的核心信念："在我机器上能跑 ≠ 可复现"。前者是运气，后者是工程。
> → 应该：完成 Lesson 2 的四层验证（安装 → 导入 → 最小工作流 → 外部连通），每层独立记录命令、退出码、关键输出和时间戳。必须在一台干净环境（新建 `.venv` 或其他机器）上做重建验证，不能依赖旧环境的历史残留。

---

> **这份交付物不合格的原因：**
> 1. **没有虚拟环境**——直接使用系统 Python 全局安装，违反 syllabus §10 红线一，所有项目共用一套 site-packages，依赖冲突必然发生且无法追溯。
> 2. **没有版本信息**——Python 只写了"3.10"，所有包无版本号，五层环境身份诊断的第一、二、四层全部缺失，无法判断解释器身份，无法确认依赖是否兼容。
> 3. **没有依赖锁定**——`pip install pandas numpy matplotlib scipy` 是口头操作而非工程记录，没有 `requirements.txt` 声明文件也没有 `requirements.lock.txt` 锁定文件，违反 syllabus §10 红线四"不锁版本就声称环境'可复现'"。
> 4. **没有验证步骤**——"跑了一遍没报错"用单一观察代替分层证据，没有安装验证（哪些包装上了）、没有导入验证（解释器能不能找到）、没有连通性自检（数据源和回测引擎是否真的可用），违反 syllabus §10 红线二。
> 5. **没有跨机器复现能力**——全文不提如何在另一台机器上重建，依赖全部隐含在"我这台电脑"的现状中。TS01 的终极追问——"凭什么说我的环境可复现，而不只是现在在我电脑上恰好能跑？"——本记录无法回答任何一个字。

---
simulated: true
document_type: 合格交付物示例
course: TS01
---

# 量化研究环境搭建与复现记录

> **学习者**：张伟（虚构）
> **项目**：A 股中长线量化策略研究
> **记录时间**：2026-07-10 14:32 CST
> **记录目的**：证明当前环境可复现——任何人在另一台机器上依本文档操作，应能重建完全相同的运行环境。

---

## 1. 操作系统与硬件架构

| 属性 | 值 |
|---|---|
| 操作系统 | macOS 14.5 (23F79) |
| 架构 | arm64 (Apple Silicon M3) |
| Shell | zsh 5.9 |

---

## 2. Python 解释器

| 属性 | 值 |
|---|---|
| Python 版本 | 3.12.4 |
| 解释器绝对路径 | `/Users/zhangwei/projects/quant-research/.venv/bin/python` |
| 已激活虚拟环境 | `/Users/zhangwei/projects/quant-research/.venv` |

> **一致性验证**：`which python` 输出 `.venv/bin/python`，`which pip` 输出 `.venv/bin/pip`，`pip --version` 末尾显示 `python 3.12` 且路径指向同一 `.venv`。三条路径一致，解释器身份确认无误。

---

## 3. 虚拟环境创建命令记录

```bash
# 创建虚拟环境（在项目根目录下）
python3.12 -m venv .venv

# 激活虚拟环境
source .venv/bin/activate

# 升级 pip 至最新
pip install --upgrade pip
```

> **创建时记要**：使用 Python 3.12.4（通过 Homebrew 安装），未使用系统自带的 Python 3.9。`--upgrade pip` 确保 pip 版本 ≥ 24.0，避免旧版 pip 的 resolver 产生与锁定文件不一致的解析结果。

---

## 4. 关键依赖安装与版本对账

### 4.1 安装命令

```bash
pip install -r requirements.txt
```

安装日志摘要：

```
Successfully installed numpy-1.26.4 pandas-2.2.2 scipy-1.14.0 statsmodels-0.14.2
Successfully installed backtesting-0.3.3 quantstats-0.0.62 akshare-1.14.76
Successfully installed matplotlib-3.9.1 seaborn-0.13.2 jupyter-1.0.0
Successfully installed requests-2.32.3 tqdm-4.66.4
```

### 4.2 关键包版本清单（12 个包全量对账）

| # | 包名 | 安装版本 | 下游学科 | 验证方式 |
|---|---|---|---|---|
| 1 | `numpy` | 1.26.4 | 全体系 | `import numpy; numpy.__version__` |
| 2 | `pandas` | 2.2.2 | DE01, SV01, SV02 | `import pandas; pandas.__version__` |
| 3 | `scipy` | 1.14.0 | SV02 | `import scipy; scipy.__version__` |
| 4 | `statsmodels` | 0.14.2 | SV02 | `import statsmodels.api` |
| 5 | `backtesting` | 0.3.3 | SV01 | `import backtesting` |
| 6 | `quantstats` | 0.0.62 | SV01 | `import quantstats` |
| 7 | `akshare` | 1.14.76 | DE01, DE02 | `import akshare` |
| 8 | `matplotlib` | 3.9.1 | SV01, SV02 | `import matplotlib` |
| 9 | `seaborn` | 0.13.2 | SV01, SV02 | `import seaborn` |
| 10 | `jupyter` | 1.0.0 | TS02, 全体系 | `jupyter --version` |
| 11 | `requests` | 2.32.3 | DE01 | `import requests` |
| 12 | `tqdm` | 4.66.4 | DE01 | `import tqdm` |

### 4.3 一行 import 全量验证

```bash
python -c "
import numpy, pandas, scipy, statsmodels, backtesting, quantstats
import akshare, matplotlib, seaborn, requests, tqdm
print('全部 12 个包 import OK')
"
```

输出：`全部 12 个包 import OK`
退出码：`0`

---

## 5. 依赖锁定文件

### 5.1 生成命令

```bash
pip freeze > requirements.lock.txt
```

### 5.2 锁定文件关键条目摘要

```
# requirements.lock.txt（共 26 行，包含直接依赖 + 传递依赖）
akshare==1.14.76
backtesting==0.3.3
contourpy==1.2.1
cycler==0.12.1
fonttools==4.53.1
kiwisolver==1.4.5
matplotlib==3.9.1
numpy==1.26.4
pandas==2.2.2
packaging==24.1
pillow==10.4.0
pyparsing==3.1.2
python-dateutil==2.9.0
pytz==2024.1
quantstats==0.0.62
requests==2.32.3
scipy==1.14.0
seaborn==0.13.2
six==1.16.0
statsmodels==0.14.2
tqdm==4.66.4
tzdata==2024.1
...
```

> **文件角色说明**：
> - `requirements.txt`（声明文件）：写 `pandas>=2.0,<3.0`，表达"本项目需要 pandas 2.x"的意图，给人读。
> - `requirements.lock.txt`（锁定文件）：`pip freeze` 输出，写 `pandas==2.2.2`，记录本次成功安装的精确版本，给机器复现用。
> - **双文件模式**：声明文件管"要什么范围"，锁定文件管"这次装了什么"。仅有声明 → 半年后解析出新版本可能不兼容；仅有锁定 → 分不清哪些是直接依赖、哪些可以升级。

---

## 6. 四层可复现验证

### 6.1 安装层

| 项目 | 记录 |
|---|---|
| 命令 | `pip install -r requirements.txt` |
| 开始时间 | 2026-07-10 14:15:23 CST |
| 结束时间 | 2026-07-10 14:16:48 CST |
| 退出码 | `0` |
| 结论 | 通过——所有 12 个包解析成功，写入 `.venv/lib/python3.12/site-packages/` |

### 6.2 导入层

| 项目 | 记录 |
|---|---|
| 命令 | 见 §4.3 一行 import |
| 退出码 | `0` |
| 结论 | 通过——关键包可被目标解释器载入 |

### 6.3 最小工作流层

```bash
python -m data.fetcher --symbol 000001 --start 2024-01-01 --end 2024-06-30
```

| 项目 | 记录 |
|---|---|
| 退出码 | `0` |
| 输出 shape | `(118, 8)` |
| 结论 | 通过——核心代码路径在无外部依赖变化时运行正常 |

### 6.4 外部连通层

| 服务 | 验证命令 | 结果 | 分类 |
|---|---|---|---|
| akshare 行情获取 | `python -c "import akshare; akshare.stock_zh_a_hist(symbol='000001', period='daily')"` | 返回 DataFrame (118, 11) | 通过 |
| backtesting 回测引擎 | `python -c "from backtesting.test import EURUSD; from backtesting import Backtest, Strategy; bt = Backtest(EURUSD, Strategy); print(bt.run())"` | 返回 `Return [%]` 指标 | 通过 |

> **分层结论**：本地三层（安装 + 导入 + 最小工作流）全部通过；外部连通层全部通过。综合判定：**Go**——环境完全可复现。

---

## 7. 跨机器复现说明

> 如果你想在另一台机器上重建此环境，按以下步骤操作，每一步产出的结果应与本文档一致。

### 步骤 1：核对前置条件

```bash
# 确认操作系统与架构（arm64 macOS 14.5）
uname -m && sw_vers

# 确认 Python 版本为 3.12.4
python3.12 --version
```

### 步骤 2：创建虚拟环境并安装

```bash
cd /path/to/quant-research
python3.12 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.lock.txt
```

### 步骤 3：执行四层验证

```bash
# 安装层：对比 sha256
pip freeze | shasum -a 256

# 导入层
python -c "import numpy, pandas, scipy, statsmodels, backtesting, quantstats, akshare, matplotlib, seaborn, requests, tqdm; print('全部 12 个包 import OK')"

# 最小工作流
python -m data.fetcher --symbol 000001 --start 2024-01-01 --end 2024-06-30

# 外部连通
python -c "import akshare; akshare.stock_zh_a_hist(symbol='000001', period='daily')"
```

### 步骤 4：对比差异

- 若四层全部通过 → 环境复现成功，标记为 **Go**。
- 若外部层失败（网络/权限）但前三层通过 → 标记为 **Conditional Go**，原因分类为网络。
- 若导入层失败 → 回看 Python 版本是否匹配、锁定文件是否为同一架构（arm64 vs x86）。
- **任何未解释的差异不得写"完全可复现"**。

---

## 8. 凭证安全声明

| 凭证类型 | 存储位置 | 是否写入本文档 |
|---|---|---|
| akshare（无需 token） | — | 不适用 |
| 聚宽账号 | 浏览器 Cookie | 未写入 |
| API Key | 环境变量 `QUANT_API_KEY` | 仅记录"变量已设置，权限验证通过"，不记录值 |

---

> **这是合格交付物的原因：** 本记录完整覆盖了环境身份的五层信息（OS、解释器、虚拟环境、依赖解析、外部能力），提供了精确到补丁版本号的 Python 与 12 个包版本，记录了虚拟环境创建命令与锁定文件双文件模式，给出了四层验证的独立结果和跨机器复现步骤，且不包含任何凭证泄漏。任何人在另一台相同架构的机器上，仅凭本文档和仓库中的 `requirements.lock.txt` 即可重建完全相同的运行环境——这正是 TS01 要求"可复现"的含义。

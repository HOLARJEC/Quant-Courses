---
course: DE01
status: active
updated: 2026-07-15
source_validated_at: pending
---

# Lesson 3：K 线图与 mplfinance

> 所属：[[C4 数据获取与行情可视化]] ｜ 课时：约 3 学时
> 前置：[[L2-复权与数据清洗的坑]]（手上已有干净、复权正确的数据）
> 原稿记录环境：akshare 1.18.64 / mplfinance 0.12.10b0 / pandas 3.0.3 / Python 3.14（本轮未复验，`source_validated_at: pending`）

---

## 0. 学完你必须能做到

- 把项目的小写 OHLCV 表转换成课程约定的 `Open/High/Low/Close/Volume + DatetimeIndex` 绘图输入。
- 画出一张 A 股红涨绿跌、含成交量副图的日 K 图，并保存为可检查的 PNG。
- 用同一区间的普通视图和 `show_nontrading=True` 视图识别复权跳空、日期断档和异常长影线。
- 交付 3 张图片、1 份字段检查输出和 1 段不超过 200 字的数据体检结论。

以上四项能力对应一个统一的场景：**当你拿到一份行情数据，在进入任何量化分析之前，先用图表快速排查数据质量。** 图在这里不是分析工具，而是质检工具——它能在几秒内暴露表格中需要逐行翻找才能发现的异常。

## 1. 问题引入

L1 拿到数据，L2 清洗干净。现在把它**画出来**。

但记住 syllabus 的定位：**K 线图首先是调试工具，其次才是看行情的工具。** 你画图的第一目的是用眼睛抓 L2 那些坑——复权没做对会怎样？有断档会怎样？异常跳变长什么样？一张图扫一眼，比逐行 print 快得多。

例如，同一份 600519 长期日线里，一根突兀的向下跳空可能来自真实行情、除权口径，也可能来自错误字段映射。只看收益率表很难定位；把 raw、qfq 两种口径分别画出来，再检查交易日缺口，问题会立刻变得可定位。图不是结论，而是数据质检的放大镜。

---

## 2. 核心概念

> **延续上述类比：** 把图当作"数据质检的放大镜"意味着绘图本身有一个前提——绘图工具能正确接收你手里的数据。如果把一份列名不对、索引类型错误的数据塞给 mplfinance，它在画任何一根 K 线之前就会直接报错。因此，需要先理解 mplfinance 对输入数据的格式要求，即它的**数据契约**。以下对此进行拆解。

### 2.1 mplfinance 的数据契约

在数据工程中，可视化承担一个关键角色：**它往往是数据进入分析管道后的第一道全局检查。** 在逐行统计异常值之前，一张图可以让你在几秒内回答：日期范围对不对？价格量级是否合理？是否存在肉眼可见的跳空？复权是否生效？这些问题用图回答的效率远高于用 `describe()` 或逐行过滤。mplfinance 正是实现这种"第一眼检查"的工具——但它对输入数据有严格格式要求，未满足要求时连图都画不出来。

mplfinance 不像 matplotlib 那么随意，它对输入有**两条硬性要求**：

1. **列名必须是首字母大写的 `Open / High / Low / Close / Volume`**（注意：和 L1/fetcher 的小写列名不一样！）。
2. **index 必须是 `DatetimeIndex`**。

我们的 `fetcher.py` 和 L1 的 akshare 适配输出都是**小写列名 + DatetimeIndex**，所以 index 已经合规，但列名要转。

以下代码的**目的**是创建一个适配函数，将项目中英文小写列名的 OHLCV 表转换为 mplfinance 要求的首字母大写格式。**输入**是一个包含小写列名（`open/high/low/close/volume`）的 DataFrame，index 为 `DatetimeIndex`。**预期输出**是一个列名为 `Open/High/Low/Close/Volume` 的 DataFrame，可直接传入 `mpf.plot()`。

```python
# data/mpf_adapter.py
import pandas as pd

def to_mpf(df: pd.DataFrame) -> pd.DataFrame:
    """把项目英文小写列转成 mplfinance 要求的首字母大写列。"""
    rename = {"open": "Open", "high": "High", "low": "Low",
              "close": "Close", "volume": "Volume"}
    out = df.rename(columns=rename)[["Open", "High", "Low", "Close", "Volume"]].copy()
    # 防御：index 必须是 DatetimeIndex
    if not isinstance(out.index, pd.DatetimeIndex):
        out.index = pd.to_datetime(out.index)
    return out
```

> **课程环境边界**：上述输入约定来自本课锁定环境的示例和本地材料。当前外部文档核验状态见 `../references/api-validation-log.md`；在换版本前重新实跑最小样例，不把课程观察写成跨版本保证。

> ⚠️ **大小写坑（高频）**：这个首字母大写要求，和 SV01 回测库 `backtesting` 的课程约定**恰好一致**。所以这个适配函数你以后还会反复用——值得现在就写好放进 `data/`。
>
> 另一个坑：`mpf.plot` 默认会画**所有**它认识的列，多余的 `amount/turnover` 留着无妨，但**列名大小写不对它直接抛 KeyError**。

> **核心结论：** mplfinance 的数据契约只有两条——首字母大写的五列和 `DatetimeIndex`——但任何一条不满足都会直接导致绘图失败。`to_mpf()` 函数将这条契约固化为代码，避免每次绘图前手工改列名。

---

### 2.2 A 股配色与非交易时段

考虑一个场景：你第一次画出 600519 的 K 线图，看到一根绿色实体 K 线。你判断这是一根阴线（下跌），但实际上当天涨了 3%。问题出在哪里？

答案是配色方向。软件默认的绘图习惯来自欧美市场——**绿涨红跌**。而 A 股的视觉传统恰好相反——**红涨绿跌**。如果直接使用 mplfinance 的默认配色，涨跌方向会被一眼读反。这不是审美差异，而是方向性错误：把涨读成跌，后续所有基于图形的判断都会颠倒。

解决这个问题需要两步：先用 `make_marketcolors` 定义涨跌的颜色规则，再用 `make_mpf_style` 将配色和其他样式设定打包为一个可复用的 style 对象。此外，中文字体也需要显式指定，否则图表标题和坐标标签会显示为方框。

mplfinance 还有一个容易忽略的默认行为：`show_nontrading=False` 会**压缩掉所有没有数据行的日期**——包括周末、节假日和停牌日。这意味着在一张默认的日 K 图上，一段长达三个月的停牌看起来和普通周末没有区别，K 线无缝衔接，不会留下任何空白。要发现停牌，需要显式设置 `show_nontrading=True`，让缺失数据的日期在横轴上留出空白。

两张图回答的是不同问题，不能互相替代：普通视图用于日常看盘和价格形态分析；非交易时段视图用于数据体检和断档排查。

> **核心结论：** A 股配色必须红涨绿跌——这不是偏好问题，而是方向性正确问题。`show_nontrading` 控制的是停牌和缺数在图上是否可见，体检时务必打开。

## 3. 具体例子

### 3.1 输入：600519 日线；输出：第一张 K 线图

以下代码的**目的**是画出本节第一张 K 线图，验证数据拉取和列名适配的整条链路能否跑通。**输入**是 600519（贵州茅台）2025 年 10 月至 12 月的前复权日线数据。**预期输出**是一张保存到 `docs/screenshots/` 的 PNG 蜡烛图，含成交量副图——但此时还是欧美配色。

```python
# scratch_l3_kline.py —— 项目根目录运行
from data.fetcher import get_stock_daily
from data.mpf_adapter import to_mpf
import mplfinance as mpf

SYMBOL = "600519"
df = get_stock_daily(SYMBOL, "20251001", "20251231", adjust="qfq")  # 看图用前复权
data = to_mpf(df)

mpf.plot(
    data,
    type="candle",          # 蜡烛图
    volume=True,            # 成交量副图
    title=f"{SYMBOL} 日K",
    figsize=(12, 7),
    savefig="docs/screenshots/l3_kline_default.png",
)
print("已保存（注意：此时还是欧美红跌绿涨配色，下一步改）")
```

跑完你会发现一个**致命问题**：mplfinance 默认是**欧美配色——绿涨红跌**，和 A 股完全相反。直接拿去给人看，涨跌一眼读反。这是 syllabus 的判负红线之一。下一节修。

> **暂停检查：** 你能否说出 `to_mpf()` 函数具体改了什么？它处理的是列名还是数据值？如果不是 `DatetimeIndex`，`pd.to_datetime()` 会做什么？确认能回答后继续。

---

### 3.2 A 股配色：红涨绿跌（必改，否则判负）

A 股的正确配色是**上涨红、下跌绿**。mplfinance 通过 `make_marketcolors`（定义蜡烛的实体、边框、影线和成交量的上涨/下跌色）和 `make_mpf_style`（打包为可直接传入 `mpf.plot` 的 style 对象）两步来自定义配色。

以下代码的**目的**是定义一个可复用的 A 股配色样式函数，供后续所有绘图调用。**输入**无参数。**预期输出**是一个 mplfinance style 对象，设置了红涨绿跌、浅灰网格、白底和中文字体。

```python
# data/mpf_style.py
import mplfinance as mpf

def cn_style():
    """A 股红涨绿跌配色 + 中文友好风格。"""
    mc = mpf.make_marketcolors(
        up="red", down="green",        # A 股：涨红跌绿
        edge="inherit",                # 蜡烛边框跟随实体色
        wick="inherit",                # 影线跟随实体色
        volume="inherit",             # 成交量柱也红涨绿跌
    )
    style = mpf.make_mpf_style(
        marketcolors=mc,
        gridstyle="--",
        gridcolor="#dddddd",
        facecolor="white",
        rc={"font.family": "PingFang SC"},   # macOS 中文字体，防标题/坐标乱码
    )
    return style
```

> 💡 **中文乱码**：matplotlib 默认字体不含中文，标题里的中文会变成方框。macOS 用 `PingFang SC`，Windows 用 `Microsoft YaHei`，Linux 用 `WenQuanYi Micro Hei`。本机是 macOS（Darwin），用 `PingFang SC`。

以下代码的**目的**是用刚才定义的 A 股配色重新绘图，产出本节第一张正式交付图。**输入**为 §3.1 中已适配的 `data`（600519 日线，Open/High/Low/Close/Volume + DatetimeIndex）。**预期输出**为一张红涨绿跌的 K 线图 PNG，中文标题正常显示。

```python
from data.mpf_style import cn_style

mpf.plot(
    data,
    type="candle",
    volume=True,
    style=cn_style(),               # ← A 股配色
    title=f"{SYMBOL} 日K（红涨绿跌）",
    ylabel="价格 (元)",
    ylabel_lower="成交量 (源单位)",  # 单位以已核验的数据源字典为准
    figsize=(12, 7),
    savefig="docs/screenshots/l3_kline_cn.png",
)
```

> **暂停检查：** 你现在能否说出 `make_marketcolors` 和 `make_mpf_style` 各自负责什么？为什么不能直接在 `mpf.plot()` 里用 `color="red"` 来改配色？如果中文标题显示为方框，排查顺序是什么？确认能回答后继续。

---

### 3.3 把图当调试工具：一眼抓出三类数据病

这才是这节课的灵魂。画完图，**先别看行情，先体检**。

我们以一个完整的诊断流程来示范：打开刚画出的 K 线图，从左到右逐段扫视，依次排查以下三类问题。

#### 3.3.1 病症 1：复权没做对 / 用错复权

**症状**：长期图上出现一根孤立的、巨大的**向下跳空缺口**（实体之间断开一大截）。

**诊断示例**：以 600519 的 2018—2025 年日线为例，用 `adjust=""`（不复权）拉取数据并画图。在除权除息日附近，你会看到一根明显的向下跳空——前一日收盘价与除权日开盘价之间出现了大段空白，实体完全断开。这个缺口不是价格真的暴跌了，而是除权后股价被向下调整而前一日仍按含权价显示。

**修正**：将 `adjust` 改为 `"qfq"`（前复权），用同一日期区间重新拉取数据并画图。除权日的向下跳空应当消失，K 线恢复连续。如果 qfq 图仍有跳空，换 hfq 再试——不同复权方式对历史数据的处理方向不同。

**诊断**：多半是**用了不复权价**，那个缺口就是除权除息（L2 第 1 节）。换成 qfq/hfq 重画，缺口应消失。

#### 3.3.2 病症 2：有断档（停牌没对齐）

**症状**：K 线横轴日期**不连续**，或某段蜡烛挤在一起、日期跳跃。

**诊断示例**：在默认 `show_nontrading=False` 的图上，茅台的日 K 线看起来连续无间断——即使中间有一段停牌，mplfinance 也会把有数据的交易日无缝拼接在一起。这恰恰**掩盖**了停牌的存在。切换到 `show_nontrading=True` 重新绘图：如果出现一段横轴空白，那段空白对应的就是无数据日期。

但注意：出现的空白不一定全是停牌。周末、节假日、上游数据源缺数都可能造成空白。

**诊断**：停牌缺口（L2 第 2 节）。注意 mplfinance **默认会跳过非交易日**（不画周末空隙），所以正常停牌它也会"无缝"连上——这恰恰会**掩盖**停牌。要查停牌得回到 L2 的交易日历对齐，光看图不够。

> ⚠️ **反直觉点**：mplfinance 的 `show_nontrading=False`（默认）会让停牌"看不出来"。想用图发现停牌，可设 `show_nontrading=True`，停牌段会留出空白横轴。

#### 3.3.3 病症 3：异常跳变

**症状**：某根 K 线实体或影线**异常长**，远超周边。

**诊断示例**：在图上定位到那根异常 K 线，记录日期。回到 L2 的 `validate_ohlcv()` 输出，检查该日期对应的 OHLC 关系是否合规（例如 High >= max(Open, Close) 等）、涨跌幅是否超过涨跌停限制。如果 OHLC 关系合法且涨跌幅在正常范围，则可能是真实行情（如利好/利空公告引发的剧烈波动）；如果 OHLC 不合规或涨跌幅异常，则很可能是数据错误，需隔离该日期或换数据源交叉验证。

**诊断**：可能是数据错误，也可能是真实涨跌停/除权。结合 L2 的 `validate_ohlcv()` 的异常涨幅检查交叉确认。

以下代码的**目的**是生成一张便于体检的 K 线图——打开 `show_nontrading=True`，让停牌和缺数日期的空白在横轴上可见。**输入**与 §3.2 相同。**预期输出**为一张在横轴上保留非交易日空白的体检视图。

```python
# 体检式画图：开 show_nontrading 让停牌现形
mpf.plot(data, type="candle", volume=True, style=cn_style(),
         show_nontrading=True,            # ← 停牌段留白，便于发现
         title=f"{SYMBOL} 数据体检视图",
         savefig="docs/screenshots/l3_debug_view.png")
```

> **暂停检查：** 现在闭卷回答——三类数据病各自的症状和诊断路径分别是什么？如果在 qfq 图上仍看到跳空缺口，你的下一步行动是什么？确认能回答后继续。

以上三类体检构成了 K 线图作为调试工具的核心用法。每拿到一份新数据，先用这三步扫一遍，再进入后续分析——这个习惯可以帮你省去大量在错误数据上浪费的时间。

### 3.4 生成 raw-vs-qfq 与字段检查工件

有时候单看一张图不足以判断复权是否生效——你需要把 raw（不复权）和 qfq（前复权）两种口径并排对比，让差异可视化。同时，你还需要一份字段检查记录，确认两份输入是在相同的 symbol、日期区间和拉取时刻下获取的，否则比较本身就没有意义。

下面的练习代码使用**相同 symbol、日期区间和拉取时刻**生成 raw/qfq 对照，并把字段、索引、来源和真伪标记写入 JSON。它只证明两份输入如何被取得和比较；复权语义仍按 references 的核验状态处理。

整个脚本按三个逻辑阶段组织：**① 数据拉取**——用相同参数拉取 raw 和 qfq 两份数据；**② 字段验证**——记录两份数据的列名、索引类型、行数和来源标记，输出为 JSON；**③ 并排绘图**——将两份数据分别画在左右两个子图中对比。

```python
# scratch_l3_compare.py —— 项目根目录运行
from datetime import datetime, timezone
from pathlib import Path
import json

import mplfinance as mpf
from data.fetcher import get_stock_daily
from data.mpf_adapter import to_mpf
from data.mpf_style import cn_style

# ===== 阶段 1：拉取 raw 和 qfq 两份数据 =====
OUT = Path("artifacts/de01_l3")
OUT.mkdir(parents=True, exist_ok=True)
SYMBOL, START, END = "600519", "20180101", "20251231"
pulled_at = datetime.now(timezone.utc).isoformat()

raw = get_stock_daily(SYMBOL, START, END, adjust="", use_cache=False)
qfq = get_stock_daily(SYMBOL, START, END, adjust="qfq", use_cache=False)

# ===== 阶段 2：生成字段检查 JSON =====
checks = {}
for label, frame, adjust in (("raw", raw, ""), ("qfq", qfq, "qfq")):
    checks[label] = {
        "symbol": SYMBOL,
        "start": START,
        "end": END,
        "adjust": adjust,
        "pulled_at": pulled_at,
        "rows": len(frame),
        "columns": list(frame.columns),
        "mpf_columns": list(to_mpf(frame).columns),
        "index_type": type(frame.index).__name__,
        "index_min": str(frame.index.min()),
        "index_max": str(frame.index.max()),
        "data_source": frame.attrs.get("data_source", "unknown"),
        "is_real": frame.attrs.get("is_real"),
    }

(OUT / "columns-and-index.json").write_text(
    json.dumps(checks, ensure_ascii=False, indent=2), encoding="utf-8")

# ===== 阶段 3：并排画图对比 =====
fig = mpf.figure(style=cn_style(), figsize=(16, 6))
ax_raw = fig.add_subplot(1, 2, 1)
ax_qfq = fig.add_subplot(1, 2, 2, sharex=ax_raw)
mpf.plot(to_mpf(raw), type="candle", ax=ax_raw, show_nontrading=False)
mpf.plot(to_mpf(qfq), type="candle", ax=ax_qfq, show_nontrading=False)
ax_raw.set_title(f"{SYMBOL} raw (adjust='')")
ax_qfq.set_title(f"{SYMBOL} qfq (adjust='qfq')")
fig.suptitle(f"同区间 raw vs qfq | pulled_at={pulled_at}")
fig.savefig(OUT / "l3_raw_vs_qfq.png", dpi=140, bbox_inches="tight")
```

运行后执行三步人工核验：

1. 打开 `columns-and-index.json`，确认两份数据的 symbol、区间相同，`is_real is True`，且来源不是 `unknown`；否则停止比较。
2. 检查两边日期交集与 OHLC 字段，不用"行数相近"代替同区间验证。
3. 在 `inspection-note.md` 记录具体异常日期，并把"视觉差异""可能原因""已查证证据"分栏书写。

以下表格汇总了本节练习的完整输入、过程和输出。在开始动手之前，先明确每项内容的对应关系：

| 项目 | 明确内容 |
|---|---|
| 输入 | 600519、同一日期区间、raw 与 qfq 两种口径、原始列名和 index 类型 |
| 过程 | `to_mpf()` 适配、A 股配色、普通/非交易时段两种视图 |
| 输出 | `l3_kline_cn.png`、`l3_debug_view.png`、raw/qfq 对照图、字段检查文本 |
| 判定 | PNG 非空；涨日为红、跌日为绿；五列齐全；index 为 `DatetimeIndex`；异常均有日期证据 |

从上表可以得出一个判断：**本节的全部产出物构成了一套最小化的数据质检包——三张图覆盖不同排查维度（日常视图、体检视图、对比视图），加上一份字段检查 JSON 和一段体检结论，形成一个完整的"画图→排查→记录"的闭环。**

> **暂停检查：** 在进入动手任务之前，确认你能说出 raw/qfq 对照脚本的三个阶段各做了什么，以及为什么字段检查 JSON 中要记录 `pulled_at`、`is_real` 和 `data_source`。若无法回答，回看 §3.4 开头和阶段 2 的字段列表。

---

## 4. 常见误区

### 误区一：图能画出来就算数据正确

**错误描述**：认为只要 mplfinance 没有报错、PNG 文件生成成功，就说明输入数据经过了所有必要的质检。

**错误来源**：将"代码不报错"等同于"数据正确"。在日常编程中，程序正常运行通常意味着逻辑无误，因此学习者容易将这一经验迁移到数据处理场景中。

**实际情况**：mplfinance 作为绘图库，只验证数据的**可绘制性**——五列存在、index 是日期类型、数值不是 NaN。它不验证复权是否正确、不验证成交量单位、不检查 PIT（Point-in-Time）合规性、不判断数据是否为真实行情。图能画出来是绘图的起点，不是数据质检的终点。

---

### 误区二：把空白都叫停牌

**错误描述**：在 `show_nontrading=True` 的图上看到横轴空白，直接断言"这段时间停牌了"。

**错误来源**：第一次看到"图表空白=无交易"时，学习者容易将图上的视觉空白简化理解为单一原因。日常看图的经验中，横轴空白往往被归因为"没有数据"——但"没有数据"本身有多个可能来源。

**实际情况**：横轴空白可能来自周末（正常非交易日）、法定节假日、停牌（上市公司主动申请暂停交易）或上游数据源缺数（akshare 未返回该日数据）。仅凭一张图无法区分这些情况——必须与交易日历（L2 的 `trade_cal`）及数据源原始返回记录交叉确认。

---

### 误区三：把异常长 K 线直接删掉

**错误描述**：看到某根 K 线实体或影线异常长，第一反应是"这行数据有问题"，直接删除该日期。

**错误来源**：在数据清洗课程（L2）中学习过异常值处理的必要性，学习者可能将"删除异常值"作为默认操作，而没有区分"统计异常"和"数据错误"。

**实际情况**：异常长的 K 线可能是真实行情——例如财报公布、重大利好/利空公告、涨跌停板打开的瞬间，都可能产生极端 K 线。正确的处理顺序是：先记录日期，核对 raw/qfq 两种口径下该日的 OHLC 关系是否合规，再与另一数据源交叉验证。只有在有明确证据证明是脏数据时才隔离该行，否则应保留并标注。

---

### 误区四：固定写"成交量（手）"

**错误描述**：在图表的成交量 y 轴标签上直接写"成交量（手）"，认为 `Volume` 列的单位天然是"手"。

**错误来源**：A 股行情的常见展示习惯让学习者默认成交量单位为"手"。不同数据接口的返回单位可能不同（手、股、甚至万元），课程的 references 中该字段目前仍为 `pending` 核验状态。

**实际情况**：在数据源字典的成交量单位未完成核验之前，图轴应写"成交量（源单位）"或附带数据字典版本号，不做单位推断。写死"手"会在数据源实际返回"股"时引入 100 倍的系统性错误。

---

### 误区五：默认颜色也能交付

**错误描述**：认为 mplfinance 的默认绿涨红跌配色只是颜色偏好的差异，不影响判断。

**错误来源**：在没有接触过 A 股配色规范的场景下，学习者会认为"涨跌颜色只是一种约定，无关对错"。但实际上在 A 股语境中，配色方向直接决定涨跌的视觉解读。

**实际情况**：本课面向 A 股读图，必须用红涨绿跌配色。使用默认配色的图会系统性反转涨跌判断——所有绿色实体被解读为下跌、红色实体被解读为上涨，导致后续一切基于图的观察都建立在颠倒的方向上。交付前至少人工抽查一根涨 K 和一根跌 K，确认颜色正确。

> **核心结论：** 以上五个误区的共同根源是**将绘图的"可运行"等同于数据的"可使用"**。K 线图是暴露问题的窗口，不是验证数据正确的印章。

---

## 5. 动手任务

### 任务 1：标准 K 线图（产出物 #5）
画茅台（600519）近 60 个交易日 K 线图：
- 用 qfq 数据 + `to_mpf` 适配；
- A 股红涨绿跌配色（`cn_style`）；
- 含成交量副图；
- 保存到 `docs/screenshots/`。

**验收**：配色正确（涨红跌绿）、中文标题不乱码、有量能副图。

### 任务 2：用图找一个坑
故意拉一份**不复权**的长期数据（如茅台 2018 至今 `adjust=""`）画出来，截图那根除权跳空缺口；再换 qfq 画一遍，确认缺口消失。把两张图并排，写一句话说明区别。

### 任务 3：沉淀工具代码
把 `to_mpf`、`cn_style` 存进 `data/`（`mpf_adapter.py` / `mpf_style.py`），L4 和 SV01 都要复用。

本节只要求你提交练习产物，不要求在阅读讲义时改仓库实现。建议交付目录：

```text
artifacts/de01_l3/
├── columns-and-index.json
├── l3_kline_cn.png
├── l3_debug_view.png
├── l3_raw_vs_qfq.png
└── inspection-note.md
```

---

## 6. 本节验收

在提交交付物之前，先确认以下能力——这是自检，不是外部评分：

**自检问题：**

1. 你能否将一份小写列名的 OHLCV 表通过 `to_mpf()` 转换为 mplfinance 可接受的格式？
2. 你能否用 `cn_style()` 画出红涨绿跌的 A 股 K 线图，且中文标题正常显示？
3. 你能否在图上识别复权跳空、停牌断档和异常长影线，并对每种症状给出下一步诊断行动？
4. 你能否生成 raw/qfq 对照图并配套字段检查 JSON，证明两份输入是在相同条件下获取的？

若上述任何一项无法完成，回到对应小节：
- 问题 1 → §2.1 数据契约与 `to_mpf` 示例
- 问题 2 → §3.2 A 股配色
- 问题 3 → §3.3 三类数据病诊断流程
- 问题 4 → §3.4 raw-vs-qfq 脚本

**交付物清单：**

- [ ] `columns-and-index.json` 记录 raw/qfq 的相同 symbol、区间和 `pulled_at`，两者 index 类型均为 `DatetimeIndex`，且适配后恰好包含 `Open/High/Low/Close/Volume`。
- [ ] 三张 PNG 均存在且文件大小大于 10 KB；至少人工核对 1 个涨日为红、1 个跌日为绿。
- [ ] raw/qfq 对照使用相同 symbol 和日期区间，图注写明各自 `adjust` 值与拉取时间。
- [ ] `inspection-note.md` 指出至少 1 个具体日期或明确写"未发现异常"，并区分观察、推测、已验证事实。
- [ ] 所有成交量标签写明数据源口径；单位尚未核验时不写死"手"或"股"。

**常见疏漏：**

- 只记录最新价但遗漏买一/卖一价和挂单量 → 回到 L1/L2 补录盘口信息。
- 文件名与 `artifacts/` 目录结构不符 → 对照上方建议交付目录核对路径。
- 中文标题显示为方框 → 回到 §3.2，确认 `cn_style()` 中的 `font.family` 与本机操作系统匹配。
- 配色写反（绿涨红跌）→ 回到 §3.2，确认 `up="red", down="green"`。

---

## 7. 自测题

1. 为什么 `DatetimeIndex` 和五个标准列是绘图适配层的契约，而不是行情真实性证明？
2. `show_nontrading=False` 为什么可能掩盖停牌或缺数？打开它后仍需查什么证据？
3. raw 图出现大跳空、qfq 图没有，能直接断言是分红吗？你的核验顺序是什么？
4. 为什么成交量轴应记录源单位，而不能从列名 `Volume` 推断单位？

<details>
<summary>查看答案</summary>

**第 1 题答案：**
- **结论**：`DatetimeIndex` 和五个标准列是 mplfinance **绘制** K 线图的必要格式条件，不满足则代码报错——但它不验证列中的数值是否正确。
- **依据**：`to_mpf()` 只做列名映射和 index 类型转换，不检查价格量级、复权正确性、数据真伪。mplfinance 本身只要求数值非 NaN 即可绘制。
- **常见错误**：认为"代码跑通=数据没问题"——这是本节误区一的核心。图能画出来仅说明数据通过了格式检查，不等于通过了内容质检。

**第 2 题答案：**
- **结论**：`show_nontrading=False` 会让 mplfinance 跳过所有无数据的日期，将停牌日与普通周末同等处理——因此图上 K 线无缝衔接，停牌被视觉隐藏。
- **依据**：打开 `show_nontrading=True` 后，无数据日期在横轴上留出空白——但这空白仍需与交易日历及源记录交叉确认，因为周末、节假日、上游缺数也可能形成空白。
- **常见错误**：看到空白直接断言"停牌了"——这是本节误区二。空白是停牌的必要条件而非充分条件。

**第 3 题答案：**
- **结论**：不能直接断言是分红。跳空来自除权除息（分红、送股、配股等均会产生），需交叉核验。
- **依据/核验顺序**：①确认 raw 和 qfq 的 symbol、日期区间、拉取时刻完全相同（检查 `pulled_at`）；②在 qfq 图上确认跳空消失，说明跳空是除权口径差异而非数据错误；③查看除权日的公告信息（分红、送股、配股方案），确认除权事件的具体类型和比例。
- **常见错误**：所有跳空都归因为"分红"——忽略了送股、配股等也会造成除权除息。

**第 4 题答案：**
- **结论**：列名 `Volume` 只说明这一列存储的是成交量数据，不说明其单位。不同数据接口的返回单位可能是手、股或其他单位。
- **依据**：课程 references 中成交量单位目前为 `pending` 核验状态，在核验完成前，任何对单位的假设都是未验证的。写死"手"会在源数据实际返回"股"时引入 100 倍误差。
- **常见错误**：根据展示习惯假设单位——"我看过的行情软件都是手，所以这个也是手。"在数据工程中，习惯不能替代核验。

</details>

### 排查路径

1. 区分问题类型：是概念不理解，还是缺少输入数据？
2. 概念问题 → 回到"核心概念"对应 H3 重读 worked example 和诊断示例。
3. 数据拉取报错 → 回到 L1 检查 `fetcher.py` 和 akshare 版本兼容性；回到 L2 检查数据清洗步骤。
4. 字段标记为 `pending` → 在此步骤停止，不要用未核验假设（如成交量单位）强行推进。
5. 配色或中文乱码 → 回到 §3.2 检查字体设置和 `up/down` 颜色参数。
6. 超过 15 分钟无进展 → 记录具体问题和已尝试的步骤，先跳到下一节动手任务，后续针对性补回。

---

## 8. 后续连接

- **数据契约**：mplfinance 的数据契约——首字母大写 `Open/High/Low/Close/Volume` + DatetimeIndex——靠 `to_mpf` 固化适配。这套大写约定 SV01 的 backtesting 也用，`to_mpf` 的返回值可以直接复用于后续回测。
- **A 股配色**：A 股**必须红涨绿跌**，靠 `make_marketcolors(up="red", down="green")`。这不是偏好选择，是读图方向的正确性保证。中文标题要设字体防乱码。
- **K 线图是调试工具**：这一认识决定了你使用图的方式——先体检，再看行情。长期孤立跳空=复权问题、横轴跳跃=停牌或缺数、异常长影线=需交叉验证的异常值。
- **`show_nontrading`**：默认隐藏停牌，体检时打开它。打开后空白≠停牌，需交易日历交叉确认。

> **核心结论：** 本节的所有工具代码（`to_mpf`、`cn_style`）和质检流程（三类病症诊断）构成了数据工程中"可视化质检"的标准操作——这一能力在后续每一节拿到新数据时都会用到。先画图、再体检、最后分析，是这个顺序。

下一节 [[L4-均线成交量与数据管道收尾]]：在这张图上叠**均线**、聊**量价**，最后把整条数据管道封装成 SV01 能 `import` 的 `load_clean_data()`。

## 9. 来源 / 规则核验

- 本地事实入口：`../references/data-dictionary.md`、`../references/pit-and-adjustment.md`、`../references/api-validation-log.md`。
- `data.fetcher` 的列名、`is_real`、缓存和 fallback 行为必须以当前仓库代码与实跑输出为准，属于 `internal`，不是 mplfinance 或 AKShare 的官方保证。
- mplfinance 输入列、样式参数、`show_nontrading` 默认行为和当前版本兼容性，在 references 未记录新鲜核验证据前保持 `pending / 待联网核验`。
- A 股行情的成交量单位、复权语义和交易日缺口含义依赖具体数据源；未核验时只描述观察，不把推测写成规则事实。

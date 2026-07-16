---
course: DE02
status: active
updated: 2026-07-15
source_validated_at: pending
---

# Lesson 2：成分股历史治理与 Point-in-Time——「成分」是时间的函数

> 所属：[[DE02 数据资产治理]] ｜ 课时：约 5 学时
> 前置：[[L1-幸存者偏差与退市样本治理]]（理解"用今日名单测历史"为何有害）
> 边界：本课讲「自建 PIT 成分快照」；指数/成分的金融含义看 [[QF01]]；调 akshare 看 [[DE01]]
> 原稿记录环境：akshare 1.18.64 / pandas 3.0.3 / Python 3.14（本轮未复验，`source_validated_at: pending`）

---

## 0. 学完你必须能做到

- 把指数成分表示为 `membership(index_code, as_of)`，而不是无时间含义的静态名单。
- 生成带内生 `observed_at/version_id/source/checksum` 的成分 observation，禁止调用者给当前拉取伪造历史日期。
- 实现"只选 provenance-backed `observed_at <= as_of` 的最近 observation"的 PIT 查询，并对未来版本、synthetic fixture 与覆盖缺口 fail closed。
- 交付接口探测记录、快照、PIT 查询测试、覆盖报告和一份无前视说明。

---

## 1. 问题引入

### 1.1 一个会让 SD02 整门课白做的实例

假设你正在做截面多因子研究，股票池设定为"沪深300成分股"。你在 [[SD02]] 中写下以下代码来获取股票池：

**运行目的：** 获取当前沪深300成分股名单，作为多因子回测的股票池。
**输入：** 沪深300指数代码 `"000300"`。
**预期输出：** 一份包含 300 只成分股的品种代码列表。

```python
cons = ak.index_stock_cons(symbol="000300")   # 今天的 300 只
codes = cons["品种代码"].tolist()
# ……然后用这 300 只票，回测 2018-2025 的因子表现
```

**这一行，让你后面所有的因子检验都不可信。**

为什么？因为今天的沪深300，是经过了十几次调样后的"幸存名单"——这些年涨上来、市值变大的票被纳入了，跌下去的被剔除了。你用"**今天的赢家**"去测 2018 年的因子，相当于提前知道了谁会赢。

这里需要引入一个关键概念。假设你在 2020 年 1 月构建策略，但你用了 2020 年 12 月才公布的上证 50 成分股名单来选择股票——这相当于你在做决策时用到了未来的信息。这就是**成分股前视偏差（look-ahead/index membership bias）**，是幸存者偏差的近亲：你用未来才知道"谁是好公司"的信息，去评价过去的选股能力。

> 🏭 **供应链类比**：这就像你要评估"2018 年我的核心供应商交付表现如何"，却用了**2025 年的核心供应商名单**——可这份名单是你 2018 年之后才逐步优化出来的。当年表现差的早被你换掉了，根本不在名单里。你拿着优化后的名单回头看，当然觉得"我 2018 年眼光真好"。**名单是结果，不是当时的事实。**

**核心认知**：「沪深300成分」不是一个名单，是一个**关于时间的函数**：

```
成分(as_of=2018-06-30) ≠ 成分(as_of=2021-06-30) ≠ 成分(today)
```

DE02 的任务，就是把这个函数 `成分(as_of)` 真正建出来。

> **核心结论：** 成分股前视偏差是系统性偏差——它定向高估策略收益，因为被纳入指数本身就是股票表现优异的结果。在截面多因子回测中，这一偏差会让几乎所有因子看起来都比真实情况更有效。

---

## 2. 核心概念

延续 §1 的实例：你已经知道用今天的成分名单回测历史会引入前视偏差。接下来的问题是——这个偏差到底有多大？如何在数据层彻底堵住它？首先需要对"指数成分"这一概念本身进行重新建模。

### 2.1 指数成分是带时间的状态

对回测而言，PIT 治理不到位的后果是什么？如果回测中使用的成分股名单包含了当时还未纳入的股票，截面因子检验中的 Alpha 会被系统性高估——因为这些"提前入选"的股票在历史上确实表现更好（否则不会被纳入），但这种收益在真实交易中无法获取。换句话说，你测量的不是因子的预测能力，而是指数选股标准本身在历史上的表现。这就是为什么 PIT 治理不到位会直接导致回测收益虚高。

现在我们把这个偏差的来源拆开看。指数会发生纳入和剔除，但具体频率、月份、临时调整条件和生效规则依赖指数编制方案；当前 references 未验证时，不把"半年一次、6 月和 12 月"当作通用规则事实。本课只依赖一个更基础的事实：名单会随时间变化，因此查询必须带 `as_of`。

- **纳入**：市值/流动性上来的票，进入指数；
- **剔除**：市值萎缩、退市、被 ST 的票，移出指数。

所以任意时间点都需要一份**当时可知且已生效**的成分名单。候选接口究竟返回当前、某个发布日期还是历史流水，必须用 references 和实跑列值核验，不能从函数名推断。

> **核心结论：** 成分股名单不是静态集合，而是关于查询时间点的函数。任何声称"某指数成分"的查询，必须回答"截至何时"。

> **暂停检查：** 现在能否用一句话说清楚，为什么"用今天的沪深300名单回测 2018 年"会让因子检验结果不可信？若不能，回到 §1.1 重新读一遍实例。

### 2.2 候选接口能拿到什么（需核实 API）

在我们动手构建 PIT 快照之前，需要先探测 akshare 提供了哪些候选接口、各自返回什么字段。以下代码用于对比三个接口的列结构，帮助后续选择合适的数据源。

**运行目的：** 探测 akshare 中三个候选成分查询接口的列结构，确认各函数返回哪些字段（特别是日期相关字段）。
**输入：** 沪深300指数代码 `"000300"`。
**预期输出：** 三个接口各自的列名列表，用于后续判断哪个接口提供日期字段、哪个提供权重字段。

```python
import akshare as ak

# 方式 1：新浪源候选成分查询 —— 覆盖与列语义待核验
cons_sina = ak.index_stock_cons(symbol="000300")
print(cons_sina.columns.tolist())  # 需核实：通常 品种代码 / 品种名称 / 纳入日期

# 方式 2：中证指数候选成分查询 —— 覆盖与日期语义待核验
cons_csi = ak.index_stock_cons_csindex(symbol="000300")
print(cons_csi.columns.tolist())   # 需核实：通常含 日期/指数代码/成分券代码/成分券名称/交易所 等

# 方式 3：候选成分权重查询 —— 权重单位与日期语义待核验
weight = ak.index_stock_cons_weight_csindex(symbol="000300")
print(weight.columns.tolist())     # 需核实：上面各列 + 权重(%)
```

> ⚠️ **需核实 API + 关键局限**：函数存在、参数可用、返回日期语义、是否含已剔除证券、权重单位和历史覆盖是不同的验证问题。references 没有逐项证据时全部保持 pending。即使某列叫"日期"或"纳入日期"，也要确认它是数据发布日期、生效日还是样本日期，不能直接当 PIT 时间。

---

### 2.3 治理策略：拿不到完整历史，就从今天起累积快照

既然上游不给完整历史，治理的现实方案有两条，**优先级从高到低**：

#### 策略 A：快照累积（治本，从现在开始）

**每次拉取当前成分时，由程序在请求完成后生成 `observed_at`，并保存来源与 checksum。** 调用者不能传一个历史日期给当前接口、再把结果伪装成历史快照。积累多年真实 observation 后，才形成有覆盖边界的 PIT 版本史。

**运行目的：** 抓取当前沪深300成分股，生成带内生 observation 时间的快照——这是 PIT 版本史的唯一可信数据来源。
**输入：** 指数代码（如 `"000300"`），不接受调用者传入的历史日期。
**预期输出：** 本次抓取的成分股列表以 Parquet 文件落盘至 `SNAP_DIR`，同时生成含 checksum 的 sidecar 元数据 JSON。控制台打印 `已落盘 observation：{version_id}（{N} 只）`。

```python
# data/assets/index_membership.py（骨架）
from pathlib import Path
import hashlib
import json
import pandas as pd
import akshare as ak

SNAP_DIR = Path("data/assets/index_cons_snapshots")

def _checksum(df):
    payload = pd.util.hash_pandas_object(df, index=True).values.tobytes()
    return hashlib.sha256(payload).hexdigest()

def capture_current_constituents(index_code="000300"):
    """只抓当前结果；observation time 由程序生成，不接受历史日期。"""
    SNAP_DIR.mkdir(parents=True, exist_ok=True)
    cons = ak.index_stock_cons_csindex(symbol=index_code)   # 需核实 API/列名/覆盖
    observed_at = pd.Timestamp.now(tz="Asia/Shanghai")       # 请求完成后的本地观察时间
    version_id = observed_at.strftime("%Y%m%dT%H%M%S%f%z")
    cons = cons.rename(columns={"成分券代码": "code", "成分券名称": "name"})  # 列名需核实
    cons["index_code"] = index_code
    cons["observed_at"] = observed_at
    cons["version_id"] = version_id
    cons["source"] = "candidate:index_stock_cons_csindex"
    out = cons[["code", "name", "index_code", "observed_at", "version_id", "source"]]
    fp = SNAP_DIR / f"{index_code}_{version_id}.parquet"
    out.to_parquet(fp)
    meta = {"index_code": index_code, "observed_at": observed_at.isoformat(),
            "version_id": version_id, "source": out["source"].iat[0],
            "checksum": _checksum(out), "synthetic": False}
    fp.with_suffix(".meta.json").write_text(
        json.dumps(meta, ensure_ascii=False, indent=2), encoding="utf-8")
    print(f"已落盘 observation：{version_id}（{len(out)} 只）")
    return cons
```

这段代码的逻辑分为三个自然阶段：（1）调用上游接口获取当前成分；（2）生成 `observed_at` 和 `version_id`，将它们写入 DataFrame；（3）将 DataFrame 落盘为 Parquet 文件，同时生成含 checksum 的 sidecar 元数据。三个阶段中任一步骤失败都应让整个流程停止，不能用陈旧数据替代。

历史演练 fixture 必须放在独立目录（如 `tests/fixtures/synthetic_index_membership/`），sidecar 固定写 `"synthetic": true`，并使用 `fixture_effective_at` 字段。生产 `SNAP_DIR` 不接收 fixture，真实 PIT 查询也不得读取它；若要演练历史查询，使用单独的 `get_constituents_fixture()` 并在输出水印 `SYNTHETIC / 不得用于研究结论`。

> **核心结论：** 快照累积的治本逻辑是——无法获取历史，就从现在开始为未来制造历史。每次抓取的真实 observation 都是不可替代的治理资产，其价值随时间的推移而增长。

#### 策略 B：用"纳入日期"近似回溯（治标，有缺口）

如果 probe 与官方材料确认 `index_stock_cons` 的"纳入日期"语义，并确认结果只覆盖当前成分，才可以据此**近似**筛选"某历史日，当前这批成分中哪些已经在册"。它仍不能自动恢复已剔除证券，所以只能作为带缺口的近似并明确标注。

> 🏭 **供应链类比**：策略 A 是"从今天起，每次调整供应商名单都存档一份"，几年后你就有了完整的供应商变更史；策略 B 是"用现有供应商的'入伙日期'倒推过去"，但那些早被踢走的供应商无从还原。**能做 A 就做 A；只能做 B 时，把缺口写在标签上。**

> **核心结论：** 纳入日期近似只能还原当前在册证券的历史在籍时间，无法恢复已剔除证券——这是一个结构性缺口，不是数据量不足的问题。两种策略的差距不在于精度，而在于是否缺失了整类样本。

> **暂停检查：** 能否区分策略 A（快照累积）和策略 B（纳入日期近似）各自的适用范围与结构性缺口？若能区分，继续。若混淆，回看上面的供应链类比段落。

---

## 3. 具体例子

### 3.1 PIT 查询接口：`成分(as_of)`

有了 observation 库，就能实现 PIT observation 查询。在进入代码之前，先用一个具体场景走通 PIT 查询的三类典型结果。

**示例：** 假设你的快照库中有以下三张真实 observation（均为 `synthetic: false`）：

| observed_at | 说明 |
|---|---|
| 2021-04-15 | 第一次抓取的成分快照 |
| 2021-06-15 | 第二次抓取的成分快照 |
| 2021-07-15 | 第三次抓取的成分快照 |

现在你需要回测 2021 年 6 月的因子表现，需要知道 6 月各时点的成分构成。

**查询一：`as_of = 2021-06-01`**
→ PIT 引擎扫描快照，找到 `observed_at <= 2021-06-01` 的只有 2021-04-15 一张。
→ 返回 2021-04-15 快照，`staleness = 47 天`。
→ 注意：4 月到 6 月之间可能已经发生过调样，4 月的名单不一定等于 6 月的真实成分，但这已经是截至 6 月 1 日你能合法获取的最新数据。staleness 会提醒下游这一滞后。

**查询二：`as_of = 2021-06-20`**
→ `observed_at <= 2021-06-20` 的有 2021-04-15 和 2021-06-15 两张。
→ 选择最新的：2021-06-15，`staleness = 5 天`。

**查询三：`as_of = 2020-12-31`**
→ 没有任何 `observed_at <= 2020-12-31` 的快照。
→ PIT 引擎拒绝查询，抛出 `ValueError`："2020-12-31 之前没有 provenance-backed observation。→ 这是 PIT 缺口，结论必须标注'该时段成分不可考'。"
→ 以失败而非降级替代的方式响应，是 PIT 治理的铁律。

以下是实现上述逻辑的 PIT 查询函数。给定 `as_of`，返回 provenance 校验通过且 `observed_at <= as_of` 的最新版本。`observed_at` 来自 sidecar 与表内字段的双重校验，**绝不从文件名推断**。但"最新已观测名单"不自动等于 `as_of` 当日的真实有效名单；快照之后可能已调样。因此查询必须返回 staleness，超过预注册抓取间隔时 fail closed。

**运行目的：** 给定任意 as_of 日期，从快照库中查询该时点数据视角下最近且不晚于 as_of 的合法成分股 observation。
**输入：** 指数代码（如 `"000300"`）、查询截止日期 `as_of`、陈旧度容忍上限 `max_staleness_days`（默认 7 天）。
**预期输出：** 满足 provenance 校验且 `observed_at <= as_of` 的最新快照 DataFrame，附加 `version_id/observed_at/as_of/staleness` 属性。若无合法快照或快照超过陈旧度门槛，则抛出错误拒绝查询。

```python
# data/assets/index_membership.py（续）
def get_constituents_pit(index_code="000300", as_of=None,
                         max_staleness_days=7):
    """
    Point-in-Time 成分查询：返回 as_of 当天「能看到的最新」成分快照。
    铁律：只用 as_of 当天或之前的快照，绝不用未来的（否则就是成分股前视）。
    """
    as_of = pd.Timestamp(as_of or pd.Timestamp.now(tz="Asia/Shanghai"))
    if as_of.tzinfo is None:
        as_of = as_of.tz_localize("Asia/Shanghai")
    snaps = list(SNAP_DIR.glob(f"{index_code}_*.parquet"))
    if not snaps:
        raise FileNotFoundError(f"无 {index_code} observation，先跑 capture_current_constituents()")

    valid = []
    for path in snaps:
        meta_path = path.with_suffix(".meta.json")
        if not meta_path.exists():
            continue
        meta = json.loads(meta_path.read_text(encoding="utf-8"))
        if meta.get("synthetic") is not False or meta.get("index_code") != index_code:
            continue
        df = pd.read_parquet(path)
        required = {"observed_at", "version_id", "source"}
        if not required.issubset(df.columns) or _checksum(df) != meta.get("checksum"):
            continue
        if df["version_id"].nunique() != 1 or df["version_id"].iat[0] != meta["version_id"]:
            continue
        if df["source"].nunique() != 1 or df["source"].iat[0] != meta.get("source"):
            continue
        observed_at = pd.Timestamp(meta["observed_at"])
        if observed_at.tzinfo is None or not (pd.to_datetime(df["observed_at"]) == observed_at).all():
            continue
        if observed_at <= as_of:
            valid.append((observed_at, path, df, meta))
    if not valid:
        raise ValueError(
            f"{as_of} 之前没有 provenance-backed observation。\n"
            f"   → 这是 PIT 缺口，结论必须标注'该时段成分不可考'。")

    observed_at, chosen, df, meta = max(valid, key=lambda item: item[0])
    staleness = as_of - observed_at
    if staleness > pd.Timedelta(days=max_staleness_days):
        raise ValueError(
            f"最近 observation 已陈旧 {staleness}，超过 "
            f"{max_staleness_days} 日门槛；无法声称 as_of 成分可考。")
    df.attrs["version_id"] = meta["version_id"]
    df.attrs["observed_at"] = observed_at.isoformat()
    df.attrs["as_of"] = as_of.isoformat()
    df.attrs["staleness"] = str(staleness)
    print(f"as_of={as_of} → version={meta['version_id']} observed_at={observed_at}")
    return df
```

这个函数超过 30 行，但内部有两个清晰的逻辑阶段：（1）遍历快照目录，通过 sidecar/checksum/表内字段三重校验筛选合法 observation；（2）在合法 observation 中选择最新的，并进行陈旧度检查。两个阶段各自都有 fail-closed 机制——校验不通过的静默跳过，没有合法快照或快照过旧的则明确拒绝。

注意两个治理细节：

1. 只信任通过 sidecar、checksum、表内 version/observed_at 一致性校验的 observation；文件名没有证据权重。
2. `observed_at <= as_of` 堵住未来 observation；陈旧度门槛堵住过旧 observation。查询结果必须回传 `version_id/observed_at/as_of/staleness`。门槛是课程内部设定，应与真实抓取频率与指数调整机制一起预注册。

> 💀 **喂 Agent 时的危险**：如果你给 Agent 一个"返回今日成分"的工具去做历史回测，Agent 不会质疑——它会兴高采烈地用今日赢家名单测过去，跑出一堆"高显著性"因子，再给你编一套因果故事。**你必须在数据层（这个 `<= as_of` 过滤）就把前视堵死，而不是指望 Agent 自觉。Agent 越强，越会把前视污染包装得天衣无缝。**

> **核心结论：** PIT 查询的本质是回答"as_of 时刻能看到的世界是什么样"，它由两条铁律保证：绝不用未来数据（`observed_at <= as_of`），绝不用过旧数据（staleness 门槛）。

> **暂停检查：** 能否说出 `observed_at <= as_of` 这个条件防止的是哪一类错误？如果能用"前视"二字回答——继续。如果不能，回到 §1.1 重新理解成分股前视偏差。

---

### 3.2 覆盖报告：诚实面对 PIT 缺口

DE02 不教你假装解决了拿不到的数据。一份合格的成分股治理产出，必须**明确标注覆盖边界**。

**运行目的：** 扫描快照库目录，报告成分股 observation 的时间覆盖范围与缺口——让下游知道哪段时间的成分数据可信、哪段时间不可考。
**输入：** 快照目录 `SNAP_DIR`（从 `capture_current_constituents` 落盘的文件）。
**预期输出：** 控制台打印最早 observation 日期、快照总数和覆盖边界说明。若快照库为空，则打印警告并返回。

```python
def membership_coverage_report(index_code="000300"):
    """报告快照库的时间覆盖范围 —— 让下游知道哪段可信、哪段是缺口。"""
    snaps = sorted(SNAP_DIR.glob(f"{index_code}_*.parquet"))
    dates = []
    for p in snaps:
        meta_path = p.with_suffix(".meta.json")
        if meta_path.exists():
            meta = json.loads(meta_path.read_text(encoding="utf-8"))
            if meta.get("synthetic") is False:
                dates.append(pd.Timestamp(meta["observed_at"]))
    if not dates:
        print("⚠️ 快照库为空，PIT 完全不可用"); return
    print(f"{index_code} PIT 覆盖：{min(dates):%Y-%m-%d} 起，共 {len(dates)} 张快照")
    print(f"   → 早于 {min(dates):%Y-%m-%d} 的回测，成分不可考，结论需标注偏差")
```

> **核心结论：** 覆盖报告是 PIT 体系的"免责声明"——明确标注哪些时段不可考，比假装完整覆盖更有工程价值。在量化工程中，"我知道这段数据不可考"的诚实，远胜过"我以为它可信但其实是前视"的错觉。

---

### 3.3 输入 / 输出工件

下表汇总成分股治理链路中四个核心工件的输入、输出和可测试的断言。观察时注意关键维度：每个工件的输出是否包含可独立核验的 provenance 信息（而不仅仅依赖文件名或函数名推断），以及失败场景是否被显式处理而非静默降级。

| 工件 | 输入 | 输出 | 可测断言 |
|---|---|---|---|
| API probe | index code + 候选函数 | 列名、日期样例、版本、错误 | 所有日期字段都写语义状态 |
| observation | 当前查询结果 + 内生 observed_at | Parquet + sidecar | checksum/表内时间/version 与 sidecar 一致 |
| PIT query | index_code + as_of + staleness 门槛 | 最近且不晚于 as_of 的 observation | `observed_at <= as_of`；过旧则明确失败 |
| coverage report | 快照目录 | earliest/latest/count/gaps | 早于 earliest 的查询明确失败 |

从以上对照表可以看出：每个工件都必须产出可核验的出处证据——observation 有 checksum、PIT query 有 staleness、coverage report 有覆盖边界。任何缺乏 provenance 的输出在治理意义上等同于未交付，不应被下游研究流程消费。

---

## 4. 常见误区

**误区一：成分股变化很少，每年只调一两次，影响不大。**

错误来源：直觉上感觉指数调样频率低、每次替换的股票数量有限，因此认为用最新名单回测历史误差很小。

实际情况：调样的本质是"优胜劣汰"——被纳入的股票在被纳入前通常已经表现优异（市值增长），被剔除的股票在被剔除前通常已经表现不佳（市值萎缩或退市）。用今日的"优胜"名单去测历史，等于在股票筛选的第一步就引入了未来信息。更重要的是，这个偏差是**系统性**的——不是随机噪声，而是定向高估。即使只替换了 10% 的成分股，这 10% 恰恰是你策略可能超配或低配的那部分标的。

---

**误区二：用最新成分股名单回测历史就行了，反正调样频率低。**

错误来源：将"调样频率低"等同于"信息偏差小"。

实际情况：调样频率低恰恰意味着每次调样的信息量集中——纳入和剔除的股票往往代表了显著的市值变化方向。更关键的是，你无法控制研究周期内发生过几次调样。如果研究覆盖 5 年，可能经历了 10 次调样、涉及数十只股票的更替，累积偏差不可忽略。本课的核心主张是：这种偏差不是在"精度"层面的误差，而是在"是否有资格做截面比较"层面的系统性污染。

---

**误区三：文件名里的日期就是成分的生效日。**

错误来源：将文件的命名理解为数据内容语义的可靠标签。日常使用中，人们习惯用日期命名文件来表示数据对应的日期。

实际情况：文件名只能证明程序在何时将数据写入磁盘——它反映的是"落盘时间"，而非"数据内容的生效时间"。上游数据的生效语义（公告日、生效日、发布日期）需要通过对 API 返回值的列级核验来确认，不能从命名习惯推断。

---

**误区四："纳入日期"字段能还原完整的成分变更历史。**

错误来源：假设当前可查到的"纳入日期"覆盖了该指数自成立以来的全部历史成员。

实际情况：某些 API 的"纳入日期"字段仅对当前仍在指数中的成分有效——已剔除的证券可能完全不返回该字段，甚至不在查询结果中出现。这意味着你只能看到"幸存者的入职故事"，看不到"被淘汰者的离职记录"。这是一个结构性缺口，不是数据量不足的问题。

---

**误区五：快照库为空或没有覆盖到 as_of 时，返回最早的一张作为近似替代。**

错误来源：编程中的默认值习惯——没有数据就降级取最近似的替代方案。

实际情况：在 PIT 治理中，"没有数据"本身就是答案。用后来的快照填充历史缺口等于主动引入前视偏差——你给 as_of 时刻注入了它当时不可能获得的信息。正确的做法是拒绝查询并抛出错误，同时在覆盖报告中标注缺口。下游研究必须在结论中说明该时段成分不可考。

---

**误区六：让调用者给当前拉取函数传一个历史日期参数，就能获取历史成分。**

错误来源：将 API 的参数设计理解为功能保证，认为传入历史参数就会返回历史数据。

实际情况：当前拉取接口返回的是调用时刻的实时数据。传入历史日期参数可能被忽略、可能返回当前数据但标记为历史日期（伪造 provenance），也可能部分返回正确但部分缺失。正确的治理设计是：当前拉取不接受历史日期参数，`observed_at` 由程序在请求完成后内生生成，不可由调用者伪造。

---

**误区七：有一张旧快照就无限向后填充，认为后续每日的成分都等于这张快照。**

错误来源：假设成分股在两次抓取之间保持不变。

实际情况：这只能说是"最后一次观测到的状态"，不能说是"后续每日的真实成分"。指数可能在两次抓取之间发生调样——新股票纳入、旧股票剔除。超过 staleness 门槛的查询必须失败，不能将陈旧数据当作当前数据进行填充。

---

> 🏭 **供应链类比**：诚实的质检报告会写"本批次仅抽检了 80%，剩余 20% 因封箱未拆，结论仅对抽检部分负责"。**写清楚你没覆盖到哪，比假装 100% 覆盖更让人信任。** 量化里，"我知道这段数据不可考"远胜于"我以为它可信但其实是前视"。

> **暂停检查：** 逐一检查你的理解：对上面七个误区中的每一个，能否用自己的话解释"这个错误做法具体在哪里引入了前视污染"？每一条都能解释，继续。有一条含糊，回到对应条目重读。

---

## 5. 动手任务

以下四个任务承接 §3 中展示的 PIT 查询示例。建议先独立完成 §3.1 的示例步骤——跑通三次查询的完整流程并观察输出——再开始任务。

### 任务 1：核实成分接口（产出物 #2 前置）
实跑 `index_stock_cons`、`index_stock_cons_csindex`，**`print(df.columns)`** 确认真实列名，记下两者差异（谁带日期、谁带权重）。

### 任务 2：建成分快照库（产出物 #2）
用第 2 节 `capture_current_constituents` 抓两次沪深300候选当前结果；每次 observation 都由程序生成 `observed_at/version_id`。若内容相同可在汇总层去重，但不得回填历史日期。

### 任务 3：PIT 查询接口（产出物 #2 核心）
实现 `get_constituents_pit`，验证：① 查今天能返回最新快照；② 查一个早于所有快照的日期，会**正确抛出"PIT 缺口"错误而不是返回未来名单**。参考 §3.1 中的三条示例查询来设计你的测试用例。

### 任务 4：覆盖报告 + 概念卡片
跑 `membership_coverage_report` 输出覆盖边界。Obsidian 概念卡片两张：**Point-in-Time（PIT）**、**指数调样**。

明确交付：`api-probe.md`、至少 2 个真实 observation 版本及 sidecar、`pit-query-cases.csv`、`coverage-report.md`、`membership-contract.md`。合成历史 fixture 只能放独立 fixture 目录，sidecar 标 `synthetic: true`，不得进入真实 observation 查询。

---

## 6. 本节验收

**完成本节前，先确认以下能力：**

1. 能够解释为什么成分股名单必须建模为 `membership(as_of)`，以及不这样做会在回测中引入什么方向的偏差。
2. 能够独立运行 `capture_current_constituents`，生成带内生 `observed_at` 的 observation 快照及 sidecar。
3. 能够实现 PIT 查询接口，并用 §3.1 示例中的三种查询场景验证——特别是 `as_of` 早于所有快照时，查询必须正确拒绝而非降级返回。
4. 能够读懂覆盖报告，并根据报告判断哪些时段的回测结论不可信、需要标注偏差。

**若上述任何一项无法完成，回到对应小节：**
- 问题 1 → §1.1 和 §2.1
- 问题 2 → §2.3 策略 A 代码
- 问题 3 → §3.1 PIT 查询接口及三种查询示例
- 问题 4 → §3.2 覆盖报告

**交付物清单：**
- [ ] 每个真实 observation 包含 `code/index_code/observed_at/version_id/source`，且 sidecar 的时间、version、checksum 与表内一致。
- [ ] current-pull 函数不接受 `as_of/snapshot_date` 参数；两次调用各自使用请求完成时生成的 observation time。
- [ ] 至少验证 4 类查询：精确命中、两快照之间、早于最早、晚于最新；前两类使用正确历史快照，早于最早必须失败。
- [ ] 所有成功查询满足 provenance-backed `observed_at <= as_of`；损坏/缺 sidecar、checksum 不符和 synthetic observation 均被拒绝。
- [ ] 覆盖报告列出 earliest/latest/count、最大快照间隔和未覆盖区间，且下游说明不夸大覆盖。
- [ ] API 日期字段无法确认语义时标为 pending，不写成"生效日"。

**常见疏漏：**
- observation 缺少 `version_id` 或 `observed_at` → 重新运行 `capture_current_constituents`，确保函数内生这些字段。
- PIT 查询在覆盖缺口时返回了最早快照而非拒绝 → 回到 §3.1，检查 `valid` 列表为空时是否执行了 `raise ValueError` 分支。
- 将 API 日期字段直接标注为"生效日"而未核验 → 改为 pending 并在 `api-probe.md` 中记录待核验项。
- 合成 fixture 混入真实 observation 目录 → 移至独立 fixture 目录并确认 sidecar 标有 `"synthetic": true`。

---

## 7. 自测题

完成以下问题后再对照答案。建议先在纸上或笔记中写下你的回答，再展开答案核对——直接看答案会跳过检索练习中最重要的主动回忆环节。

**题 1.** 为什么成分股名单必须建模为 `membership(as_of)`？

<details>
<summary>查看答案</summary>

**答案：** 因为指数成分会随时间发生调入和调出，同一个指数在不同时间点的成分名单不同。如果不带时间参数，查询得到的名单无法确定其对应的时点，在回测中极易引入前视偏差。

**依据：** 指数存在定期的纳入和剔除机制，名单是时间的函数。用今天的成分名单回测历史，等于用了未来信息。

**常见错误：** 认为成分股名单基本不变，忽略了被剔除证券的存在——这会系统性高估回测收益。

</details>

**题 2.** 查询日位于两张快照之间时应该选哪一张？为什么不能选更近的未来快照？

<details>
<summary>查看答案</summary>

**答案：** 应该选 `observed_at` 不晚于查询日的最新一张。不能选更近的未来快照，因为那包含了查询日之后才可获取的信息，使用它等同于前视偏差。

**依据：** PIT 原则要求 `observed_at <= as_of`。未来快照的 `observed_at` 大于 `as_of`，不满足条件。

**常见错误：** 认为"越近越准"，选择在时间上更接近但方向错误的快照——这在数据可用性的判断上犯了方向性错误。

</details>

**题 3.** `observed_at`、查询 `as_of`、公告日和生效日有什么区别？

<details>
<summary>查看答案</summary>

**答案：**
- `observed_at`：程序完成抓取并落盘的时间戳，由系统内生生成，不可伪造。
- `as_of`：查询者指定的截止时间——"我想看在 as_of 当天能看到的数据"。
- 公告日：指数编制方公布调样决定的日期。
- 生效日：调样决定在市场中实际生效的日期。

**依据：** 四个时间点对应数据治理链路中不同的环节。`observed_at` 和 `as_of` 是治理层面的时间约束；公告日和生效日是业务层面的时间语义。混淆它们会导致对"数据是否可用"的判断错误。

**常见错误：** 将 API 返回的日期列直接当作生效日使用，未验证该列的实际语义。

</details>

**题 4.** 只有当前成分和"纳入日期"时，为什么仍可能缺少历史被剔除证券？

<details>
<summary>查看答案</summary>

**答案：** 因为某些 API 的"纳入日期"字段只对当前仍在指数中的成分有效——已剔除的证券可能完全不返回该字段，甚至不在查询结果中出现。这是结构性缺失，不是数据精度问题。

**依据：** 本课 §2.3 策略 B 中明确说明了"纳入日期"近似方法的这一核心缺陷。

**常见错误：** 假设 API 会自动覆盖完整的成分变更历史，忽略了"返回当前成分+各证券的纳入日期"的设计本质上是一个"幸存者视图"。

</details>

**题 5.** 你会用哪些指标描述 PIT 快照库的覆盖质量？

<details>
<summary>查看答案</summary>

**答案：** 至少包括：最早 observation 日期、最晚 observation 日期、快照总数、最大快照间隔（staleness 上限）、覆盖区间列表和明确的缺口区间标注。

**依据：** §3.2 的 `membership_coverage_report` 输出格式，以及 §6 验收清单中的覆盖要求。

**常见错误：** 只报告最早和最晚日期，忽略快照之间的间隔——如果唯一的两张快照分别是 2021-01 和 2024-01，中间三年实际上没有可用的 PIT 数据。

</details>

### 排查路径

1. 区分问题类型：是概念不理解，还是缺少输入数据？
2. 概念问题 → 回到"核心概念"对应 H3 重读 worked example（§3.1 的三种查询示例）。
3. 数据问题 → 回到 [[DE01]] 检查 akshare 接口调用。
4. 规则标记为 pending → 在此步骤停止，不要用未核验假设强行推进。
5. 超过 15 分钟无进展 → 记录具体问题，先跳到下一节动手任务，后续针对性补回。

---

## 8. 后续连接

- 「成分」不是名单，是**时间的函数** `成分(as_of)`——用今日名单测历史 = 成分股前视。
- 免费源主要给"当前成分"，**沪深300 完整历史调样流水很难拿全**（这是现实困境，别假装能拿到）。
- 治理方案：**优先快照累积（治本）**，退而用纳入日期近似（治标，有缺口）。
- PIT 查询的灵魂是 provenance-backed `observed_at <= as_of`；文件名和调用者自报历史日期都不能作为证据。
- 专业 = **诚实标注覆盖边界**，"我知道这段不可考"胜过"我以为可信"。

成分（横截面"谁在池子里"）和退市（纵向"谁活着"）都治理了。下一课 [[L3-复权口径治理与基准漂移]] 处理另一个会**静默骗人**的维度：同一只票，今天拉和上周拉，价格为什么不一样。

---

## 9. 来源 / 规则核验

- 本地核验入口：`../references/data-sources.md`、`../references/data-dictionary.md`、`../references/pit-and-adjustment.md`、`../references/announcement-timestamp.md`、`../references/api-validation-log.md`。
- `index_stock_cons`、`index_stock_cons_csindex`、`index_stock_cons_weight_csindex` 的参数、列、日期含义、权重单位和历史覆盖，未被 validation log 逐项证明时保持 `pending / 待联网核验`。
- 调样频率、公告日、生效日和临时调整规则属于指数编制事实，必须引用对应指数官方规则；本课示例不能代替该证据。
- observation sidecar/checksum 和 `observed_at <= as_of` 是本课的 `internal` 治理设计；它防止使用未来版本，但不能补造开始抓取之前的历史。
- 免费可访问不等于允许再分发或商用；指数成分数据的授权范围仍需单独确认。

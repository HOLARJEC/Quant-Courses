# Lab 01：拉 5 只股票，画 K 线+均线，存可复用数据集

> 所属：[[C4 数据获取与行情可视化]] ｜ 综合毕业作业 ｜ 预计 2-3 小时
> 前置：完成 [[../lessons/L1-akshare数据获取与OHLCV]] ~ [[../lessons/L4-均线成交量与数据管道收尾]]
> 实测环境：akshare 1.18.64 / mplfinance 0.12.10b0 / pandas 3.0.3 / Python 3.14

---

## 0. 这个 Lab 在考什么

DE01 的全部能力，一次跑通：取数 → 复权 → 清洗校验 → 可视化 → 存储 → 接口。这是进 SV01 的门票。做完你会得到一个**可复用的 5 股数据集** + 一份**数据质量自检报告**。

---

## 1. 任务要求

### 股票池（跨板块，故意制造多样性）

| 代码 | 名称 | 板块 | 选它的理由 |
|---|---|---|---|
| 600519 | 贵州茅台 | 沪市主板 | 高价 + 常年分红，复权效果明显 |
| 000001 | 平安银行 | 深市主板 | 低价大盘股，量能大 |
| 002594 | 比亚迪 | 深市中小板 | 有过送转，复权对照 |
| 300750 | 宁德时代 | 创业板 | ±20% 涨跌停，异常涨幅检验 |
| 000858 | 五粮液 | 深市主板 | 分红股，与茅台对照 |

> 可自选替换，但要求**至少覆盖沪市、深市、创业板**三个市场，体现代码规则差异（L1 第 4 节）。

### 必做项

1. **批量取数**：用 `data/pipeline.py` 的 `build_universe` 拉 5 只股票近 3 年数据，**底层用 hfq**（L2/L4）。
2. **复权对比**：任选 1 只分红股，画 qfq/hfq/不复权三连对比图（L2），存 PNG。
3. **数据校验**：对 5 只都跑 `validate_ohlcv()`（L2），记录每只的问题。
4. **交易日历对齐**：统计每只的停牌/缺口交易日数（L2）。
5. **可视化**：对 5 只各画一张 **A 股配色** K 线图 + MA5/20/60 + 成交量副图（L3/L4），存 `docs/screenshots/`。
6. **存储**：清洗后存 Parquet，确认 `load_clean_data(symbol)` 能读回（L4）。
7. **自检报告**：写一份 Markdown 报告（见下方模板）。

---

## 2. 参考运行脚本

```python
# labs/run_lab01.py —— 项目根目录运行
from data.pipeline import build_universe, load_clean_data
from data.mpf_adapter import to_mpf
from data.mpf_style import cn_style
import mplfinance as mpf

UNIVERSE = {
    "600519": "贵州茅台", "000001": "平安银行", "002594": "比亚迪",
    "300750": "宁德时代", "000858": "五粮液",
}
START, END = "20230101", "20251231"

# 1) 批量构建 + 校验
reports = build_universe(list(UNIVERSE), START, END, adjust="hfq")

# 2) 逐只画图
for code, name in UNIVERSE.items():
    df = load_clean_data(code)
    mpf.plot(
        to_mpf(df), type="candle", style=cn_style(),
        mav=(5, 20, 60), volume=True,
        title=f"{name} {code}",
        ylabel="价格(元)", ylabel_lower="成交量(手)",
        figsize=(14, 8),
        savefig=f"docs/screenshots/lab01_{code}.png",
    )

# 3) 打印汇总
for code, r in reports.items():
    flag = "OK" if r["clean"] else "WARN"
    print(f"[{flag}] {code} {UNIVERSE[code]}: {r['rows']} 行, {r['issues']}")
```

---

## 3. 自检报告模板（产出物 #8）

新建 `labs/lab01_report.md`，按表填写：

```markdown
# Lab01 数据质量自检报告

| 代码 | 名称 | 起始日期 | 结束日期 | 行数 | 复权方式 | 缺失值 | 停牌缺口天数 | 异常涨幅行数 | 是否通过校验 |
|------|------|----------|----------|------|----------|--------|--------------|--------------|--------------|
| 600519 | 贵州茅台 | ... | ... | ... | hfq | 0 | ... | ... | ✅ |
| ...    | ...    | ... | ... | ... | ... | ... | ... | ... | ... |

## 偏差声明（必填，考"陷阱意识"）
- **幸存者偏差**：本数据集基于当前在市列表，未含退市股，回测结论偏乐观。
- **前视偏差**：底层用 hfq（基准不漂移），收益计算用复权价；信号使用时已 shift(1) 滞后。
- **样本兜底确认**：本次取数终端未出现"已生成模拟数据"警告，数据为真实行情。

## 发现的问题与处理
（例：300750 有 N 个交易日单日涨幅 >11%，核实为创业板 ±20% 涨跌停，非数据错误，保留。）
```

---

## 4. 验收清单（对照 syllabus 第 9/10 节）

- [ ] 5 只股票数据已存为 Parquet，`load_clean_data()` 能逐只读回
- [ ] 至少 1 张复权三连对比图（PNG）
- [ ] 5 张 K 线图：**红涨绿跌**、含均线、含成交量副图，存于 `docs/screenshots/`
- [ ] `validate_ohlcv()` 对 5 只全部跑通并记录结果
- [ ] 自检报告含每只起止/行数/缺失/停牌情况 + **偏差声明**
- [ ] 至少 4 张 Obsidian 概念卡片（前复权 / 停牌 / 前视偏差 / 均线局限）

### 红线自查（出现即不通过）
- [ ] 没有用不复权价算长期收益
- [ ] 没有把样本兜底（GBM 模拟）数据当真实行情
- [ ] K 线图没有用反配色（红跌绿涨）

---

## 5. 加分项（选做）

- 给 `validate_ohlcv()` 加一项"复权基准漂移检测"：同一只股票隔几天各拉一次 qfq，对比历史段是否变化。
- 把 5 只股票合并成一个对齐到统一交易日历的**面板数据**（MultiIndex 或宽表），为 SV01 多股票回测预热。
- 写一段 `README`，说明 `data/` 下各模块（fetcher / validate / pipeline / mpf_adapter / mpf_style）的职责与调用关系。

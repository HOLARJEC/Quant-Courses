# Lab 01：样本内外对比实验

> 所属：[[C5 回测方法与绩效分析]] ｜ 对应：[[L4-过拟合与样本内外切分]] ｜ 产出物 #4
> 环境：`.venv` / backtesting.py 0.6.5 / pandas 3.0.3 / numpy 2.4.6 / Python 3.14
> 预计用时：1.5 - 2 小时

---

## 0. 这个 Lab 要你证明什么

一句话：**亲手做一次"样本内调参 → 样本外检验"，用你自己的数据画出过拟合现象。**

L4 告诉你"样本内最优几乎一定在样本外衰减"。这个 Lab 不是让你相信这句话，是让你**亲眼看到它发生在你自己的策略上**。你会在 2018-2022 这段历史里把双均线参数调到最优，然后把这组"最优参数"丢进它从没见过的 2023-2025，看它退化多少。退化越狠，越说明你在样本内抄的是答案、不是规律。

> **核心心智模型（L4 红线）**：样本内表现是**上限、不是预期**；样本外才是**体检报告**。这个 Lab 就是给你的策略做一次体检。

---

## 1. 实验设定

| 项 | 设定 |
|----|------|
| 标的 | 510300（沪深 300 ETF），用 DE01 的 `load_clean_data("510300")` |
| 策略 | 双均线金叉死叉（L2 的 `SmaCross`，参数 `n1` 短窗 / `n2` 长窗） |
| **样本内 IS** | 2018-01-01 ~ 2022-12-31（用来网格优化、挑最优参数） |
| **样本外 OOS** | 2023-01-01 ~ 2025-12-31（**优化时绝不能碰**，只在最后检验一次） |
| 优化目标 | `maximize="Sharpe Ratio"`（不用裸 Return，L5 红线） |
| 搜索空间 | `n1=range(5,30,2)`，`n2=range(20,80,5)`，约束 `n1<n2` |
| 成本 | `commission=0.0003`（这个 Lab 聚焦过拟合，成本留给 lab02 细究） |

> **切分铁律（L4）**：时间序列**只能按时间切**，绝不能随机打乱抽样。样本外那段数据在整个调参过程中是"未来"，碰一下就泄漏。

---

## 2. 操作步骤

### Step 1：样本内网格优化，记录最优参数

```python
# labs/lab01_is_oos.py  —— 第一部分：样本内优化
import pandas as pd
from backtesting import Backtest, Strategy
from backtesting.lib import crossover
from data.pipeline import load_clean_data
from backtest.adapter import to_backtesting


def SMA(values, n):
    return pd.Series(values).rolling(n).mean()


class SmaCross(Strategy):
    n1, n2 = 10, 30

    def init(self):
        self.sma1 = self.I(SMA, self.data.Close, self.n1)
        self.sma2 = self.I(SMA, self.data.Close, self.n2)

    def next(self):
        if crossover(self.sma1, self.sma2):
            self.buy()
        elif crossover(self.sma2, self.sma1):
            self.position.close()


full = to_backtesting(load_clean_data("510300"))
is_data  = full.loc["2018-01-01":"2022-12-31"]    # 样本内
oos_data = full.loc["2023-01-01":"2025-12-31"]    # 样本外（先放着，别动）

# --- 在样本内优化 ---
bt_is = Backtest(is_data, SmaCross, cash=500_000, commission=0.0003,
                 trade_on_close=False, exclusive_orders=True)
is_best, heatmap = bt_is.optimize(
    n1=range(5, 30, 2),
    n2=range(20, 80, 5),
    maximize="Sharpe Ratio",
    constraint=lambda p: p.n1 < p.n2,
    return_heatmap=True,
)
best_n1, best_n2 = is_best._strategy.n1, is_best._strategy.n2
print(f"样本内最优参数: n1={best_n1}, n2={best_n2}")
print(f"样本内 Sharpe={is_best['Sharpe Ratio']:.2f}  "
      f"Return={is_best['Return [%]']:.2f}%  "
      f"MaxDD={is_best['Max. Drawdown [%]']:.2f}%")
```

记下打印出来的 `best_n1`、`best_n2` 和样本内三项指标。

### Step 2：用最优参数跑样本外

```python
# labs/lab01_is_oos.py —— 第二部分：样本外检验（用样本内挑出的参数）
class SmaCrossFixed(SmaCross):
    n1, n2 = best_n1, best_n2          # 锁死样本内的最优参数

bt_oos = Backtest(oos_data, SmaCrossFixed, cash=500_000, commission=0.0003,
                  trade_on_close=False, exclusive_orders=True)
oos_stats = bt_oos.run()
print(f"样本外（同参数）Sharpe={oos_stats['Sharpe Ratio']:.2f}  "
      f"Return={oos_stats['Return [%]']:.2f}%  "
      f"MaxDD={oos_stats['Max. Drawdown [%]']:.2f}%")
```

> **关键**：样本外用的是**样本内挑出的那组固定参数**，绝不在样本外重新优化。重新优化 = 又抄一次答案，整个实验就废了。

### Step 3：做对比表

把 IS 和 OOS 的指标并排，算"退化率"：

```python
rows = [
    ("Sharpe Ratio",        is_best["Sharpe Ratio"],        oos_stats["Sharpe Ratio"]),
    ("Return [%]",          is_best["Return [%]"],          oos_stats["Return [%]"]),
    ("Max. Drawdown [%]",   is_best["Max. Drawdown [%]"],   oos_stats["Max. Drawdown [%]"]),
    ("# Trades",            is_best["# Trades"],            oos_stats["# Trades"]),
]
print(f"{'指标':<20}{'样本内 IS':>12}{'样本外 OOS':>12}{'退化':>12}")
for name, v_is, v_oos in rows:
    deg = (v_oos - v_is) / abs(v_is) * 100 if v_is else float("nan")
    print(f"{name:<20}{v_is:>12.2f}{v_oos:>12.2f}{deg:>11.1f}%")
```

### Step 4：画退化图

最直观的退化图：把"样本内最优参数"和"假如你在样本外重新优化能拿到的最优"两条资金曲线叠在一起，看落差。或者更简单——把 IS 段和 OOS 段的资金曲线接续画出来，在 2023-01-01 处画一条竖线，肉眼看曲线在分界线后是不是变平/向下。

```python
import matplotlib.pyplot as plt

eq_is  = is_best["_equity_curve"]["Equity"]
eq_oos = oos_stats["_equity_curve"]["Equity"]

fig, ax = plt.subplots(figsize=(11, 6))
ax.plot(eq_is.index,  eq_is.values,  label=f"样本内 IS (n1={best_n1},n2={best_n2})")
ax.plot(eq_oos.index, eq_oos.values, label="样本外 OOS (同参数)", color="TS01")
ax.axvline(pd.Timestamp("2023-01-01"), ls="--", color="gray", label="IS/OOS 分界")
ax.set_title("样本内外退化图：510300 双均线")
ax.set_xlabel("日期"); ax.set_ylabel("账户净值 (元)")
ax.legend(); ax.grid(alpha=0.3)
plt.tight_layout()
plt.savefig("analysis/lab01_is_oos_degradation.png", dpi=120)
```

> 进阶（可选）：在样本外也跑一次完整网格优化，把"样本外真正的最优 Sharpe"和"样本内最优参数在样本外的 Sharpe"做差——这个差就是**过拟合的代价**，是退化图最有说服力的版本。

---

## 3. 验收标准

逐条达成才算通过：

- [ ] 样本内（2018-2022）跑完网格优化，**明确记录了最优参数 `(n1, n2)`** 和样本内 Sharpe/Return/MaxDD
- [ ] 样本外（2023-2025）用的是**样本内挑出的固定参数**，且**没有在样本外重新优化**（这是最容易犯的致命错）
- [ ] 产出一张 **IS vs OOS 对比表**，至少含 Sharpe、Return、MaxDD、交易次数，并算出退化率
- [ ] 产出一张**退化图 PNG**（`analysis/lab01_is_oos_degradation.png`），IS/OOS 分界线清晰可见
- [ ] 用自己的话写一段**结论**：样本外退化了多少？这说明样本内的好看里有多少是过拟合？这组参数你敢不敢上实盘？
- [ ] 切分方式正确：按时间切、样本外全程未被优化触碰（口头能解释为什么不能随机切）

> **判定**：如果你的样本外 Sharpe 比样本内掉了一大截（很常见，掉一半甚至转负都正常）——**恭喜，你成功复现了过拟合**，这正是 Lab 想让你看到的。如果样本外几乎不退化，要么是策略真稳健（高原参数，对照 L5），要么检查是不是数据泄漏了（样本外被偷看了）。

---

## 4. 自检报告模板

把下面这段复制到你的实验笔记（或 Obsidian），填空提交：

```markdown
# Lab01 样本内外对比 — 自检报告

## 实验设定
- 标的：510300
- 样本内：2018-01-01 ~ 2022-12-31
- 样本外：2023-01-01 ~ 2025-12-31
- 优化目标：Sharpe Ratio   搜索空间：n1∈[5,30,2], n2∈[20,80,5], 约束 n1<n2

## 结果
| 指标 | 样本内 IS | 样本外 OOS | 退化率 |
|------|-----------|------------|--------|
| 最优参数 (n1,n2) | (__,__) | 同左(固定) | — |
| Sharpe | ___ | ___ | ___% |
| Return [%] | ___ | ___ | ___% |
| Max Drawdown [%] | ___ | ___ | ___% |
| 交易次数 | ___ | ___ | — |

退化图：analysis/lab01_is_oos_degradation.png

## 结论（自己的话，3-5 句）
1. 样本外相对样本内退化了 ____，主要体现在 ____ 指标上。
2. 这说明样本内的好看里，约有 ____ 是过拟合 / 运气成分。
3. 对照 L5 热力图，这组最优参数落在【高原 / 孤峰】，因此我【相信 / 不相信】它。
4. 结论：这组参数【敢 / 不敢】直接上实盘，理由是 ____。

## 我犯过/避开的坑（诚实填）
- [ ] 我确认样本外全程没有被优化触碰
- [ ] 我确认用的是按时间切分，不是随机切
- [ ] 我没有用裸 Return 做优化目标
```

> 提交即视为完成产出物 #4。下一站 `labs/lab02` 给这个策略加上真实交易成本，看它扣完成本还剩多少——那才是它能不能进 TR02 模拟盘的最后一关。

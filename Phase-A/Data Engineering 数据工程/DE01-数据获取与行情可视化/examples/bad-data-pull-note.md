---
course: DE01-数据获取与行情可视化
artifact: bad-data-pull-note
status: bad-example
source_validated_at: 待联网核验
---

# Bad Example: Data Pull Note

> 用途：展示一份看似完成、实际不合格的数据拉取说明。API、字段、版本、数据供应商和市场规则事实均不得在未核验时写成确定事实。

## 1. The Bad Note

```text
今天用 akshare 拉了 600519 的日线，时间是 2024 年。
数据有开高低收和成交量，保存成 csv 了。
用的是前复权，应该没问题。
后面直接给回测用。
```

## 2. Why It Is 不合格

| problem | why it fails |
|---|---|
| no `source` | 没写具体 API、上游数据供应商、接口参数、是否命中缓存或样本兜底。 |
| no `adjust` contract | 只写"前复权"，没有说明 `qfq` / `hfq` / raw、适用场景和漂移风险。 |
| no `pulled_at` | 未来重跑对不上时，无法判断是数据变了、接口变了还是代码变了。 |
| no `source_validated_at` | API、字段、版本、市场规则没有核验状态，读者会误以为都已确认。 |
| no `known_uncertainties` | 没有暴露成交量单位、复权算法、交易日历、停牌、退市样本、ToS 等风险。 |
| no PIT assumption | 没说明日线什么时候可见，回测可能把收盘后才知道的信息用于同日交易。 |
| no field validation | 没检查列名映射、OHLC 恒等关系、重复日期、缺失交易日、非正价格。 |
| no failure modes | 没说明如果代理失败、字段变动、缺少复权或数据源返回模拟数据会怎样。 |

## 3. Typical Hidden Failure Modes

- Missing adjustment: 用 raw 价算多年收益，把除权除息跳空误当成亏损或信号。
- Wrong adjustment: 用会漂移的 qfq 缓存做可重放研究，但未记录 `as_of` 或复权因子。
- PIT leak: 用未来才知道的复权因子、今日股票列表或同日收盘信号回测历史交易。
- Field mismatch: API 返回顺序是开、收、高、低，却按位置当成开、高、低、收。
- Unit error: `volume` 是手还是股、`pct_change` 是百分数还是小数没有核验。
- Calendar gap: 停牌日整行消失，被误认为连续交易。
- Fallback data: 网络失败后进入样本/模拟兜底，但报告仍写成真实行情。
- Vendor drift: API、字段、版本、数据供应商或市场规则发生变化，旧说明没有复审。

## 4. Minimum Fix

```yaml
dataset_id: de01_ohlcv_600519_daily_2024_qfq_example
source: akshare.stock_zh_a_hist candidate API
data_vendor: pending / 待联网核验
api_version: pending / 待联网核验
field_contract: pending / 待联网核验
market_rules: pending / 待联网核验
symbol: "600519"
date_range: "2024-01-01..2024-12-31"
frequency: daily
adjust: qfq
pulled_at: "2026-07-12T10:40:00+08:00"
source_validated_at: "待联网核验"
pit_assumption: "daily bar usable only after bar publication; same-bar trading is not allowed"
known_uncertainties:
  - API signature, returned columns, and package version pending / 待联网核验
  - volume, amount, pct_change, turnover units pending / 待联网核验
  - qfq algorithm and historical drift behavior pending / 待联网核验
  - trading calendar, suspension, limit rules, and delisting coverage pending / 待联网核验
failure_modes:
  - missing or wrong adjustment contaminates returns
  - qfq cache drift breaks replay
  - current universe creates survivor bias
  - field order changes corrupt OHLC mapping
  - fallback/sample data enters research if is_real is not checked
```

## 5. Review Verdict

This artifact is **不合格** until the minimum fix is present and the validation checks run. It may be used as a scratch note, but it must not be consumed by DE02, SV01, or any downstream Agent workflow.

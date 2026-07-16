---
course: DE02-数据资产治理
doc: review-checklist
status: active
source_validated_at: 待联网核验
---

# DE02 Review Checklist

> 用途：审查一份数据资产是否可以从"拉到了数据"升级为"可信资产"。所有 API、字段、版本、数据供应商和市场规则事实在未联网核验前必须保持 `pending / 待联网核验`。

## 1. Scope And Metadata

- [ ] 资产写明 `source`，包括本地入口、候选 API 和上游数据供应商；供应商事实待核验时标记 `pending / 待联网核验`。
- [ ] 资产写明 `adjust`，并区分 raw、qfq、hfq、raw + factor 和按 `as_of` 重算的视图。
- [ ] 资产写明 `pulled_at`、`generated_at`、`source_validated_at`、`as_of`、`code_version`、`checksum`。
- [ ] 资产写明 `known_uncertainties`，至少覆盖 API、字段、版本、数据供应商、市场规则、交易日历、复权算法和 PIT 覆盖。
- [ ] 资产说明上游输入、下游消费者和合格标准，不只写"保存了一个文件"。

## 2. Source Validation

- [ ] API 函数名、参数、返回字段、字段顺序、字段单位均未核验时标记为 `pending / 待联网核验`。
- [ ] akshare、东方财富或其他 vendor 的版本行为、ToS、限频、版权和商用/个人边界标记为 `pending / 待联网核验`。
- [ ] A 股交易日历、停复牌、涨跌停、除权除息、收盘价形成等市场规则标记为 `pending / 待联网核验`。
- [ ] 没有把 AI 生成的接口说明、字段说明或市场规则当作官方事实。
- [ ] `source_validated_at` 为空、过期或写成模糊日期时，不能判为完全合格。

## 3. Adjustment And Replay

- [ ] 长期资产优先保存 raw + factor，复权价作为可重算视图，而不是把 qfq 缓存当永久真值。
- [ ] 每个输出视图都记录 `adjust` 和 `as_of`。
- [ ] 使用 qfq 时明确说明基准漂移风险和重放限制。
- [ ] 回测收益序列没有混用 raw、qfq、hfq。
- [ ] 用 raw 价做执行复盘，用复权价做收益研究；两者不互相冒充。
- [ ] 同一 `symbol + date_range + adjust + as_of` 可重跑并得到一致 checksum；否则标记为不可重放。

## 4. PIT, Universe, And Bias

- [ ] 历史股票池不是当前在市列表的直接回填；如暂时做不到，必须写明幸存者偏差方向。
- [ ] 成分股、退市、停牌、财报或公告字段按 `as_of` 或可得时间过滤。
- [ ] 日线字段只在 bar 可观测后使用；同日收盘信号不得假装同日开盘可交易。
- [ ] 复权因子、成分历史、公告时间戳没有引入未来信息。
- [ ] PIT 覆盖缺口明确写入 `known_uncertainties`，并限制下游结论强度。

## 5. Validation Gate

- [ ] Schema 合格：列名按 canonical schema 映射，不按列位置猜测。
- [ ] 类型合格：日期索引、数值字段、布尔标记和元数据字段类型明确。
- [ ] 范围合格：OHLC 恒等关系、正价格、非负成交量/成交额通过。
- [ ] 完整性合格：交易日历对齐，缺口分类为停牌、源缺失或日历问题。
- [ ] 一致性合格：重拉对拍或跨源对拍完成；未完成时只能给 Conditional Pass。
- [ ] `is_real` 或等价真实性印记通过；样本、模拟、fallback 数据一票否决。
- [ ] 校验失败时拒收入库或隔离，不静默修正后继续下游研究。

## 6. Good / Bad Verdicts

| verdict | minimum condition |
|---|---|
| 合格 | source、adjust、pulled_at、source_validated_at、known_uncertainties、PIT、checksum、schema/range/completeness checks all present; pending facts clearly marked. |
| Conditional Pass | 可用于课堂练习；但 API/vendor/market-rule/PIT facts 仍待联网核验，不能作为正式研究证据。 |
| 不合格 | 缺少 source/adjust/pulled_at/source_validated_at 任一项；或缺少复权/PIT假设；或校验失败仍进入下游。 |

## 7. Red-Line Failure Modes

- [ ] Missing adjustment: 不知道 raw/qfq/hfq，却计算长期收益或回测。
- [ ] Missing PIT assumption: 不知道字段何时可得，却把未来信息用于历史决策。
- [ ] Missing `source_validated_at`: 未核验事实被写成确定规则。
- [ ] Missing `known_uncertainties`: 审查者看不到数据风险。
- [ ] Missing `pulled_at`: 数据漂移后无法复盘。
- [ ] Current universe backfill: 用今天还活着的股票代表历史全市场。
- [ ] qfq permanent cache: 会漂移的前复权价被当作可重放资产。
- [ ] Fallback data admitted: 模拟或样本数据进入资产库或 Agent 输入。

## 8. Reviewer Output Template

```yaml
review_verdict: 合格 / Conditional Pass / 不合格
source: ""
adjust: ""
pulled_at: ""
source_validated_at: "待联网核验"
known_uncertainties:
  - ""
blocking_findings:
  - ""
required_fixes:
  - ""
allowed_downstream_use:
  - ""
blocked_downstream_use:
  - ""
```

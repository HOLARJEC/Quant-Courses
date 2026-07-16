---
course: SV03
artifact: walk-forward-report-example
status: example
source_validated_at: pending / 待联网核验
---

# Walk-Forward 稳健性报告样例

> 本文件是报告结构样例。所有策略、证券、A 股规则、交易费用、公告字段、日期、工具行为、论文/方法来源和市场事实均为 `pending / 待联网核验`。数字为教学占位，不代表真实市场结论。

## 0. 结论

```text
strategy_name: ashare_event_reaction_demo
validation_design: rolling walk-forward, 3y train, 1m gap, 6m test
verdict: Conditional Pass
reason: 多数折成本后为正，但 1 个失效折和参数漂移要求限制仓位与复审。
allowed_next_step: 允许进入 SD04 低风险规则原型；不得直接进入模拟盘。
source_validated_at: pending / 待联网核验
```

## 1. 验证设计

| item | example |
|---|---|
| research_question | 事件后短窗反应是否能在滚动验证中保留成本后 edge |
| data_policy | PIT 字段、公告时间、复权、停牌、成分股历史均待联网核验 |
| window_scheme | rolling |
| train_length | 36 months |
| gap | 1 month，具体长度待核验 |
| test_length | 6 months |
| refit_frequency | 每折验证前重估 |
| parameter_grid | hold_days in [2, 5, 10]；threshold in [low, mid, high] |
| cost_policy | 费用、滑点、冲击、涨跌停无法成交均 pending / 待联网核验 |

## 2. 折表

| fold | train | gap | test | selected_param | leakage_note |
|---:|---|---|---|---|---|
| 1 | 2018-01..2020-12 | 2021-01 | 2021-02..2021-07 | hold=5, threshold=mid | 成分股和公告 as-of 待核验 |
| 2 | 2018-07..2021-06 | 2021-07 | 2021-08..2022-01 | hold=5, threshold=mid | 标签重叠 purge 待核验 |
| 3 | 2019-01..2021-12 | 2022-01 | 2022-02..2022-07 | hold=10, threshold=mid | 成本假设待核验 |
| 4 | 2019-07..2022-06 | 2022-07 | 2022-08..2023-01 | hold=2, threshold=high | 失效折需复核 |
| 5 | 2020-01..2022-12 | 2023-01 | 2023-02..2023-07 | hold=5, threshold=mid | 恢复但仍需限制 |

日期为教学占位，不代表真实交易日历或市场阶段。

## 3. 逐折结果

| fold | gross_return | cost_after_return | max_drawdown | turnover | hit_rate | SV02 摘录 |
|---:|---:|---:|---:|---:|---:|---|
| 1 | 4.2% | 2.8% | -3.1% | 1.8x | 56% | pass_pending |
| 2 | 3.6% | 2.0% | -4.0% | 1.6x | 54% | pass_pending |
| 3 | 0.9% | -0.4% | -5.8% | 1.9x | 51% | weak_pending |
| 4 | -2.1% | -3.5% | -8.9% | 2.4x | 44% | fail_pending |
| 5 | 2.7% | 1.1% | -4.2% | 1.7x | 53% | weak_pending |

解读：

- 成本前 4/5 折为正，成本后 3/5 折为正。
- fold 4 的亏损和回撤足以影响上线判断，不能被平均数掩盖。
- SV02 摘录只是占位；真实 p 值、效应量、多重检验和样本量必须待联网核验。

## 4. 参数稳定性

| parameter | fold values | interpretation |
|---|---|---|
| hold_days | 5, 5, 10, 2, 5 | hold=5 更常见，但 fold 3/4 漂移需要解释 |
| threshold | mid, mid, mid, high, mid | 大多稳定，fold 4 高阈值可能是追噪声 |
| near_best_range | pending | 需要参数高原图，工具和计算待核验 |

判断：存在部分高原迹象，但 fold 4 的尖锐漂移不能忽略。若进入 SD04，只允许用事前固定参数或明确重估规则，不允许每折事后挑最优。

## 5. 反方解释

1. 事件字段或可获知日可能错位，导致前视或延迟处理错误。
2. 成本、滑点、冲击和无法成交约束可能吞掉成本后 edge。
3. fold 4 可能说明 edge 对某类市场状态失效，而不是临时噪声。
4. 多次试窗口、试参数、试样本边界可能放大了偶然性。
5. 样本证券、行业分类、成分股历史和退市处理均未核验。

## 6. 裁决

`Conditional Pass`

限制：

- 只能进入 SD04 低风险规则原型，不得直接进入模拟盘。
- 入场、退出、停牌、涨跌停、费用和成交约束需交给 TCA01/执行课复核。
- 若连续 2 个新 walk-forward 验证窗成本后为负，停止推进并回到假设层。
- 若参数从 hold=5 漂移到极端值，必须记录为新研究版本，不能静默改规则。
- IC01 评审时必须带上 fold 4 失效解释和反方 memo。

## 7. 待联网核验

- A 股交易日历、停牌、涨跌停、复权、成分股、退市、交易费用和成交约束。
- 事件公告字段、公告时间戳、可获知日、证券样本和行业分类。
- walk-forward、purged/embargo、滚动统计、SV02 检验和工具 API 细节。
- 任何论文、教材、库文档和外部方法来源。

---
course: SV03
doc: review-checklist
status: draft
source_validated_at: pending / 待联网核验
---

# SV03 Walk-Forward 与稳健性 Review Checklist

> 用途：判断一个已通过初步回测的 edge 是否具备进入 SD/IC 后续课程的稳健性证据。所有外部市场、证券、规则、费用、字段、工具和方法来源事实全部保持 `pending / 待联网核验`。

## 0. 输入材料

- [ ] SV01 回测报告和一次样本内/外结果。
- [ ] SV02 显著性和多重检验摘录。
- [ ] fold-design-table：训练窗、gap、验证窗、重估点。
- [ ] leakage-diagnosis-memo：随机切分、标签重叠、全样本预处理和后验选择复核。
- [ ] walk-forward-report：逐折收益、回撤、换手、成本后收益和参数。
- [ ] 参数稳定性图或表：最佳参数、近似最优区间、漂移说明。
- [ ] 成本和执行待核验清单。
- [ ] 待联网核验事实清单。

## 1. 折设计

- [ ] 每折训练窗早于验证窗，没有使用验证期或未来数据选参。
- [ ] rolling / anchored / expanding 的选择理由写清。
- [ ] train length、gap length、test length 和 refit frequency 是事前规则。
- [ ] gap、purge、embargo 的需要与持有期、标签、公告滞后或调仓延迟相匹配。
- [ ] 真实交易日历、停牌、复权、成分股和费用口径均标记待联网核验。

## 2. 泄漏防线

- [ ] 未使用随机 K-fold 或已说明为什么该设计没有未来信息泄漏。
- [ ] 标签重叠已检查；需要 purge 时没有让重叠标签进入训练。
- [ ] 全样本标准化、行业分位、特征筛选、缺失处理和 winsorize 没有偷看验证期。
- [ ] 样本池不是未来才知道的幸存者名单。
- [ ] 看结果后修改窗口、参数、样本边界或成本口径的次数已记录并交给 SV02。

## 3. 折级结果

- [ ] 报告逐折结果，而不是只报告拼接总收益。
- [ ] 至少包含 gross return、cost-after return、max drawdown、turnover、hit rate 和样本数。
- [ ] 最差折、连续亏损折和成本后失败折被单独解释。
- [ ] 多数折通过不掩盖少数折灾难亏损。
- [ ] SV02 摘录包含样本量、效应量、p 值或同等统计判据，以及多重检验 caveat。

## 4. 参数与非平稳

- [ ] 最佳参数按折报告，且验证前冻结。
- [ ] 参数高原和参数孤峰被区分；单点最优没有被包装成稳健。
- [ ] 参数漂移有解释：市场状态变化、样本不足、成本变化、信号失效或过拟合。
- [ ] 若策略只在某类状态有效，状态识别和禁用规则必须事前可执行。
- [ ] 结构变化、滚动统计或断点诊断只作为提示，不作为未经核验的因果证明。

## 5. 裁决

### Pass

- [ ] 无 PIT、前视、随机切分或标签重叠红线。
- [ ] 多数折成本后为正，且最差折在组合风险承受范围内。
- [ ] 参数位于稳定高原或有事前重估规则。
- [ ] SV02 摘录和多重检验 caveat 不否决结论。
- [ ] 能给后续课程明确重估周期、监控指标和停止条件。

### Conditional Pass

- [ ] 无硬泄漏红线，但存在可补证的不确定性。
- [ ] 稳定性依赖样本段、市场状态、成本假设、参数范围或数据口径。
- [ ] 只允许进入低风险原型或进一步研究，不允许直接模拟盘/实盘。
- [ ] 限制条件、复审周期和补证任务写清。

### Reject

任一项为真，应判 `Reject`：

- [ ] 训练或选参使用了验证期/未来信息。
- [ ] 标签重叠、全样本预处理或幸存者偏差无法修复。
- [ ] 收益集中在单一后验窗口、单一参数孤峰或少数特殊阶段。
- [ ] 成本后收益消失，或最差折亏损超出可承受范围。
- [ ] SV02 多重检验或效应量复核后不成立。

## 6. 复核记录模板

```text
strategy_name:
research_version:
window_scheme:
fold_count:
positive_fold_rate_gross:
positive_fold_rate_cost_after:
worst_fold:
parameter_stability:
SV02_summary:
leakage_red_flags: [ none / list ]
main_counterargument:
final_verdict: [ Pass / Conditional Pass / Reject ]
allowed_next_step:
review_or_stop_trigger:
pending_source_validation:
```

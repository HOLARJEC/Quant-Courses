---
course: ML01
artifact: notebooks-roadmap
status: draft
source_validated_at: pending / 待联网核验
---

# ML01 Notebooks Roadmap

> 本目录当前只放 notebook README 路线图，不创建可执行 `.ipynb` 文件。后续真正建 notebook 前，必须先核验数据字段、交易日历、复权、PIT、模型包版本、评估指标和软件 API。当前全部为 `pending / 待联网核验`。

## 目标

把 ML01 的三节 lesson 落成一组可复算 notebook，但先明确输入、输出、风险边界和验收标准，避免直接产出不可审计的模型实验。

## 计划 Notebook

| 文件名 | 对应 lesson | 目标 | 输入 | 输出 |
|---|---|---|---|---|
| `01-model-contract-fixture.ipynb` | L1 | 用 5 行 toy data 展示样本、特征、标签、预测窗 | toy table | `model_contract` 字段表 |
| `02-leakage-detection.ipynb` | L2 | 对比全样本标准化、随机 K-fold 和时序切分 | toy feature table | 泄漏红线报告 |
| `03-time-split-evaluation.ipynb` | L2/L3 | 比较 baseline 与模型在 time split 下的表现 | `X, y, available_at` | 指标表、baseline 对照 |
| `04-calibration-and-drift.ipynb` | L3 | 检查概率校准、预测分布和特征覆盖率 | 模型输出 + 后验结果 | 校准/漂移监控表 |
| `05-model-risk-report.ipynb` | L3 | 生成 `ml/model_risk_report.md` 所需表格 | 前四个 notebook 输出 | Go/Observe/Downgrade/Stop 建议 |

## 数据契约

最小输入字段：

```text
sample_id,as_of_date,symbol,universe_flag,feature_timestamp,label_start,label_end,
feature_name,feature_value,target_name,target_value,split_id
```

字段核验状态：

| 字段类别 | 需要核验的事实 | 当前状态 |
|---|---|---|
| 行情 | 价格、成交量、复权、停牌、交易日历 | pending / 待联网核验 |
| 成分 | 历史成分、退市、ST/停牌过滤 | pending / 待联网核验 |
| 财务/公告 | 披露日、可得日、字段定义、修订 | pending / 待联网核验 |
| 模型 | 包版本、默认参数、随机种子、评分函数 | pending / 待联网核验 |
| 评估 | AUC、IC、校准、分组收益、成本后收益口径 | pending / 待联网核验 |
| 成本 | TCA01 成本字段、费用、滑点、容量 | pending / 待联网核验 |

## 计算验收

每个 notebook 必须通过这些人工验收：

1. 训练窗口外的信息不能进入 preprocessing、特征筛选、调参或模型拟合。
2. 每个特征都有 `available_at` 或等价字段。
3. 标签窗口重叠时必须说明 purge/embargo 处理。
4. 任何模型指标必须和 baseline、换手、成本后收益一起报告。
5. 输出结论必须包含上线、观察、降级、停用条件。

## 反例：不合格 Notebook 结论

```text
模型 AUC 高于 0.5，可以进入模拟盘。
```

失败原因：

- 没有证明数据契约无泄漏。
- 没有和 baseline、成本后收益比较。
- 没有校准、漂移、换手和 TCA 约束。
- 没有外部包、数据源和模型事实的 pending / 待联网核验记录。

## 后续创建顺序

1. 先用 `examples/leakage-example.md` 人工确认泄漏红线。
2. 再创建 `01-model-contract-fixture.ipynb`，只处理 toy data。
3. 泄漏 fixture 通过后，再做 time split evaluation。
4. 模型评估稳定后，再生成模型风险报告表格。

## 不做范围

- 本轮不创建 `.ipynb`。
- 本轮不接入真实数据源或券商 API。
- 本轮不训练大模型、深度学习模型或强化学习模型。
- 本轮不把示例阈值写成真实上线阈值。

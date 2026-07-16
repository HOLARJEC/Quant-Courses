---
course: ML01
doc: references-readme
source_validated_at: pending / 待联网核验
---

# ML01 References

> 范围：金融机器学习的问题定义、泄漏防线、时序验证、模型评估、概率校准、漂移监控和模型风险。当前未联网核验，所有外部书籍、论文、工具、API、数据和模型事实均为 `pending / 待联网核验`。

## 1. 服务对象

- ML01 syllabus 和三节 lesson。
- `examples/leakage-example.md` 的泄漏审查。
- `examples/model-evaluation-report-example.md` 的评估报告。
- `review-checklist.md` 的上线前模型风险审查。
- IC01/CAP01 对模型类策略的证据包审查。

## 2. 必备文件

| 文件 | 状态 | 用途 |
|---|---|---|
| `required-reading.md` | exists | 金融 ML 验证纪律、模型评估和风险管理阅读路径 |
| `tool-docs.md` | exists | scikit-learn、pandas、statsmodels 或替代工具的待核验文档入口 |
| `data-dictionary.md` | exists | 最小 ML 数据契约、字段含义、可得时间和核验状态 |

## 3. 待核验主题

- purging、embargo、walk-forward 和随机 K-fold 的适用边界。
- 模型评估指标、概率校准、特征重要性和解释工具的 API 行为。
- 财报、成分股、行情、复权、停牌、退市和公告时间戳的数据源字段。
- 模型监控阈值、漂移检测口径、上线/降级/停用规则。

## 4. 使用规则

- 任何外部工具、包版本、论文结论、书籍章节、市场数据字段和模型事实，在未联网核验前只能写 `pending / 待联网核验`。
- 引用 reference 后，作业必须说明它影响哪个交付物：`ml/model_contract.md`、`ml/leakage_checklist.md` 或 `ml/model_risk_report.md`。
- 若真实数据源字段、披露时间或包 API 与课程示例不同，以核验后的正式记录为准。

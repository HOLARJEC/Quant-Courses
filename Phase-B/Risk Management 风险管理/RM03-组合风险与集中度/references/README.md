---
course: RM03
doc: references
status: draft
source_validated_at: pending / 待联网核验
---

# RM03 References

> R1/R2 口径：本目录先建立来源骨架，不声称外部事实已核验。后续联网核验前，所有外部资料、数据字段、行业分类、因子定义和交易制度均为 `pending / 待联网核验`。

## 1. 必需核验类别

| 类别 | 为什么需要 | 关联 lesson | source_validated_at |
|---|---|---|---|
| 组合理论教材或讲义 | 组合波动率、协方差、相关性、分散化公式 | L1 | pending / 待联网核验 |
| 行业分类口径 | 行业集中度和标签一致性 | L2 | pending / 待联网核验 |
| A 股行情和复权字段 | 收益率、波动率和相关性矩阵 | L1/L3 | pending / 待联网核验 |
| 因子定义和风格分类 | 风格暴露、主题暴露和 crowding 诊断 | L4 | pending / 待联网核验 |
| 指数成分和主题样本 | 主题/行业/风格组合样例 | L2/L4 | pending / 待联网核验 |
| VaR 和风险限额资料 | VaR 前置指标和限额语言 | L5 | pending / 待联网核验 |
| 交易规则和停复牌/涨跌停处理 | 压力下组合风险和可执行性边界 | L3/L5 | pending / 待联网核验 |

## 2. Reference 条目模板

```text
title:
source_type: official / docs / book / paper / article / internal
url_or_citation:
why_read:
related_lessons:
required_scope:
after_reading:
enters_assessment:
source_validated_at: pending / 待联网核验
known_uncertainties:
```

## 3. 本课引用规则

- 没有核验日期的外部事实，不得写成已验证事实。
- 教学构造数字可以使用，但必须说明不代表真实市场参数。
- 真实证券名称可以作为学习者后续替换对象，但课程样例不构成推荐。
- 行业、主题、风格和因子标签必须保留口径不确定性。
- 若后续补 notebook 或数据文件，必须同时补数据字典和核验记录。

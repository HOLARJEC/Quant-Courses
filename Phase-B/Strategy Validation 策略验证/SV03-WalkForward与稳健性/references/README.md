# SV03 References

source_validated_at: pending / 待联网核验

> 范围：walk-forward、时序交叉验证、稳健性、结构突变、参数漂移。当前为 draft 课程配套 reference 骨架，尚未联网核验。

## 1. 服务对象

- SV03 syllabus、lessons、example report 和 review checklist。
- SV01 样本内外切分的进阶验证。
- SV02 显著性判据在多折结果中的调用。
- SD02/SD03/TR03 上线前稳健性证据。

## 2. 必备文件

| 文件 | 状态 | 用途 |
|---|---|---|
| `tool-docs.md` | exists | walk-forward、purged/embargo CV、滚动统计实现口径 |
| `bias-and-overfit.md` | exists | 时序验证中的泄漏、过拟合、参数漂移风险 |
| `statistics-reading.md` | exists | 非平稳、结构突变、稳健性阅读路径 |
| `problem-set.md` | exists | walk-forward 与稳健性练习 |

## 3. 使用规则

- Lesson 可以引用本目录的主题，但不得声称任何外部事实已验证。
- 报告中的真实 A 股规则、费用、字段、证券、日期、工具 API 和论文来源必须写 `pending / 待联网核验`。
- 如果后续联网核验，需要补 `url_or_citation`、核验日期、适用边界和不确定性。

## 4. 待核验主题

- purged/embargo cross-validation 的定义和适用边界。
- walk-forward 窗口设计和重估频率。
- 结构突变诊断方法的入门范围。
- 多折结果如何与 SV02 多重检验口径相容。
- pandas / sklearn / statsmodels / 回测框架的具体 API、默认参数和边界行为。
- A 股交易日历、停牌、涨跌停、成分股、复权、费用、公告可获知日和数据源字段。

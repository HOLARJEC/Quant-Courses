---
course: RM04
doc: references
status: draft
source_validated_at: pending / 待联网核验
---

# RM04 References 骨架

> 本轮不联网核验。以下条目只定义后续应核验的来源类型和问题，不声明任何外部事实已验证。

## 1. 必须核验的来源类型

| 主题 | source_type | why_read | related_lessons | source_validated_at |
|---|---|---|---|---|
| A 股交易制度、涨跌停、停复牌、T+1 | official | 判断压力情景里的规则延迟是否成立 | L1, L3 | pending / 待联网核验 |
| 历史行情和指数/行业冲击 | data/docs | 构造历史情景和尾部样本 | L1, L2, L3 | pending / 待联网核验 |
| VaR / ES 基础定义 | book/paper/docs | 避免把分位数写成最大损失 | L2 | pending / 待联网核验 |
| 极端事件和肥尾风险材料 | book/paper | 建立尾部直觉和反向压力测试 | L2, L3 | pending / 待联网核验 |
| 成交日志和 TCA 证据 | internal | 校准退出成本和压力下成交失败 | L3 | pending / 待联网核验 |

## 2. 后续阅读后必须能回答

- VaR 和 ES 的定义在选定资料中如何表述？
- 所用历史情景的日期、标的范围、跌幅、停牌/涨跌停事实是否可复核？
- 所用行情数据是否前复权/后复权/不复权，是否含幸存者偏差？
- 压力情景里的规则假设是否适用于对应市场、板块和时期？
- 哪些压力参数来自内部训练假设，哪些来自真实成交或行情证据？

## 3. 进入评审的来源字段

```text
title:
source_type:
url_or_citation:
why_read:
related_lessons:
required_scope:
after_reading:
enters_assessment:
source_validated_at: pending / 待联网核验
known_uncertainties:
```

# References 标准

> 用途：给 R2 建 reference 骨架。R2 先统一目录和字段，不先追求填满所有外部资料。

## 1. 每门课推荐结构

```text
<course>/references/
  README.md
  required-reading.md
  optional-reading.md
  official-sources.md
  paper-notes.md
  data-dictionary.md
```

不是每门课都必须立刻拥有全部文件。优先按风险补：

- 交易规则、券商 API、数据源、费用、监管：必须有 `official-sources.md`。
- 数据工程、回测、模型、TCA：必须有 `data-dictionary.md` 或 `tool-docs.md`。
- 数学、统计、模型：必须有 `required-reading.md` 和 `problem-set.md`。
- 策略方法：优先进入 `courses/references/trading-methods/`。

## 2. Reference 条目字段

每条 reference 至少说明：

| 字段 | 含义 |
|---|---|
| title | 资料名 |
| source_type | official / docs / book / paper / article / internal |
| url_or_citation | 链接或引用 |
| why_read | 为什么读 |
| related_lessons | 对应 lesson |
| required_scope | 读哪几章/哪几节 |
| after_reading | 读完必须能回答什么 |
| enters_assessment | 是否进入验收 |
| source_validated_at | 核验日期 |
| known_uncertainties | 不确定或易过期点 |

## 3. R2 优先级

P0：统一骨架。

- 本文件。
- 每门课 `references/README.md` 模板。
- 全局 `courses/references/trading-methods/README.md`。

P1：高风险地基。

- QF02：交易规则和官方来源。
- DE01/DE02：API、字段、复权、PIT、数据字典。
- EX01：券商 API、订单状态、拒单码、程序化交易规则。
- SV01/SV02/SV04：回测、统计检验、事件研究、工具文档。
- RM01/RM02：风险数学、仓位、止损、破产风险。

P2：alpha 主线。

- QM02-lite/QM03-lite：公告、年报、行业来源、卖方资料 caveat。
- AI01：信息源、假设来源、prompt/version 追踪。
- RG01/RG02：实验登记和 AI 归因口径。

P3：Phase B draft 样板。

- ML01：模型风险、sklearn、泄漏、漂移。
- TCA01：交易成本、滑点、冲击、费用。
- IC01：策略评审、证据包、反方质询。
- CAP01：策略档案包、复审、退役。

P4：Phase B/C placeholder 骨架。

- QF04、MQ01、MQ02、TR04。
- DE03/DE04、SD04/SD05、MQ03。

## 4. 后续联网核验清单

R1 未联网。R2/R3 需要核验：

- 交易所交易规则、交易时间、涨跌停、停复牌、新股、程序化交易规则。
- 印花税、过户费、经手费、证管费、券商佣金和最低佣金。
- AKShare/Tushare/JoinQuant/baostock/yfinance 字段、单位、复权和接口变更。
- backtesting.py、scipy、statsmodels、scikit-learn 官方文档。
- QMT/miniQMT/xtquant 或实际券商 API 文档。
- 数据源 ToS、爬虫限制、版权、商用/个人边界。


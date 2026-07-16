---
course: CAP01
doc: research-evidence
type: example
source_validated_at: pending / 待联网核验
---

# Research Evidence

> 本文件示范 CAP01 档案中的研究证据页。所有外部/公司/市场事实、公告规则、行业分类、交易日历、证券代码、数据字段和示例数字均为 `pending / 待联网核验`。

## 1. 研究假设

| 字段 | 内容 |
|---|---|
| hypothesis_id | H-EVT-REV-001 |
| hypothesis | 公告后短期价格冲击可能在 T+2 至 T+10 出现部分反转；该现象是否存在、是否可交易均待验证 |
| falsifiable_test | 若成本后样本外收益不显著，或 TCA 显示滑点吞噬 edge，则策略不得升级 |
| source_status | pending / 待联网核验 |

## 2. 上游证据索引

| 证据 | 课程来源 | 支持的结论 | 状态 |
|---|---|---|---|
| RG01 假设报告 | `RG01/examples/good-hypothesis-report.md` | 假设已从故事翻译成可证伪命题 | 教学样例，外部事实 pending |
| SV04 事件研究报告 | `SV04/examples/full-event-study-report-example.md` | 事件窗、估计窗、AR/CAR 和显著性检查应如何写 | 教学样例，事件清单 pending |
| SV02 显著性报告 | `SV02/examples/significance-check-report-example.md` | 显著性、bootstrap、多重检验和 power analysis 的审查入口 | 教学样例，公式/包行为 pending |
| IC01 证据包 | `IC01/examples/evidence-pack-outline.md` | 上会证据包的组织方式 | 教学样例，来源 pending |

## 3. 支持证据摘要

| 维度 | 当前样例结论 | 不确定性 |
|---|---|---|
| 经济直觉 | 事件后短期冲击可能包含流动性和情绪成分 | 需区分公告信息含量、市场 beta、行业暴露和流动性变化 |
| 可证伪性 | 入场、窗口、基准、成本后判据均可写成规则 | 事件定义、公告可得时间和交易日顺延规则 pending |
| 反方解释 | 可能只是小样本、风格暴露、行业轮动或数据挖掘 | 需由 SV02/SV04 和 IC01 反方质询复查 |
| 可执行性 | 只允许进入小资金模拟盘，不允许直接实盘 | 费用、滑点、券商字段和交易制度 pending |

## 4. Good / Bad 区分

合格写法：

- 写清假设、方向、窗口、成本后判据和证据文件路径。
- 把公告来源、交易日历、标的代码、行业分类、费用和 API 字段全部标记为 `pending / 待联网核验`。
- 明确说明哪些规则来自证据，哪些只是保守风险约束。

不合格写法：

- 只写“公告后会反弹，回测不错”。
- 把示例日期、样本数量、收益、费用或滑点写成已验证事实。
- 没有反方解释，也没有失败时的否决条件。

## 5. 当前研究结论

EVT-REV-001 可以进入 **Conditional Go / 模拟盘条件通过** 的原因是证据链结构完整，不是因为真实市场事实已经被确认。任何升级到 Go 的决定都必须先完成联网核验、数据复算、TCA 复审和 IC01 再评审。

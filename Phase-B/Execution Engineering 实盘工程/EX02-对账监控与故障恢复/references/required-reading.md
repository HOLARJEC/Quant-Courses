# 必读与推荐阅读

> `source_validated_at: pending` — 所有外部材料待联网核验。
> 本文件列出本课学习所需的阅读材料，按必读/选读/查阅/官方文档分类。

## 必读

| 材料 | 章节 | 为什么读 | 对应 lesson | 读完回答 |
|------|------|----------|-------------|----------|
| [[EX01 L2-订单状态机设计]] | 全文，重点：事件账本、状态派生、数量守恒 | 对账脚本读取的成交记录来自事件账本；恢复流程中的账本重建和状态派生直接复用 EX01 的设计——不理解事件账本就无法理解对账和恢复的数据基础 | L1 / L3 | ① 事件账本中的事件类型有哪些？② 数量守恒规则是什么？③ 如何在账本中追加黑洞事件？ |
| [[EX01 L3-撤改单与失败重试与幂等]] | 全文，重点：幂等性设计、去重键 | 恢复场景中"重发"的灾难性后果的核心原因是缺乏幂等保证——不理解幂等就不知道为什么盲目重发是危险的 | L3 | ① 什么是幂等提交？② client_order_id 在幂等设计中起什么作用？③ 为什么有了幂等键仍不能安全重发？ |
| Google SRE Book | Chapter 6: Monitoring Distributed Systems | 监控指标体系设计的方法论基础——四金信号（延迟/流量/错误/饱和度）、白盒监控 vs 黑盒监控、告警阈值的设定原则 | L2 | ① 什么是四金信号？② 为什么白盒监控比黑盒监控更适合内部系统？③ 告警阈值应该怎么设定？ |
| Google SRE Book | Chapter 14: Managing Incidents | 故障响应流程的设计原则——事件指挥官角色、分级上报、事后复盘（Postmortem）方法论 | L2 / L3 / L4 | ① 什么是 Blameless Postmortem？② 事件指挥官的职责是什么？③ 分级上报的决策依据是什么？ |

## 选读

| 材料 | 章节 | 用途 |
|------|------|------|
| Google SRE Book | Chapter 4: Service Level Objectives | 理解 SLI/SLO/SLA 的定义和关系——用于设计监控指标的正常区间和告警阈值，把"系统是否健康"从主观感觉变成可量化的 SLO |
| Google SRE Book | Chapter 11: Being On-Call | 理解 on-call 工程师的职责和最佳实践——帮助设计告警分级和通知渠道，避免告警疲劳 |
| Martin Fowler - Patterns of Enterprise Application Architecture | Chapter: Data Source Architectural Patterns（特别是 Data Mapper、Unit of Work 模式） | 对账脚本本质上是对两个独立数据源的逐条比对——理解数据源架构模式有助于设计可维护的比对逻辑 |
| Release It! (Michael Nygard) | Chapter 5: Stability Patterns（Circuit Breaker、Bulkhead、Timeout） | 故障恢复的设计模式参考——断路器和舱壁模式在交易系统中处理券商侧异常时的应用 |
| Designing Data-Intensive Applications (Martin Kleppmann) | Chapter 8: The Trouble with Distributed Systems（特别是关于时钟/时序/部分故障的讨论） | 理解分布式系统中的部分故障模型——对账本质上是在处理分布式一致性问题，券商和你的程序是两个独立节点 |
| ITIL 4 Foundation | Incident Management 章节 | 故障分级和响应流程的行业标准框架——为 EX02 L2 告警分级提供方法论参考 |

## 查阅型

| 材料 | 用途 |
|------|------|
| ISO 20022 证券结算对账报文标准 | 行业标准的对账消息格式——虽不直接对接 SWIFT，但可参考其字段设计和比对逻辑作为对账脚本设计的方法论输入 |
| CFTC Regulation 1.31（电子记录保存要求） | 美国监管框架下电子交易记录的保存和可审计性要求——用于确认恢复日志模板是否满足合规基线 |
| MiFID II RTS 6（交易系统弹性要求） | 欧盟监管框架下自动化交易系统的弹性和恢复要求——用于校验恢复 playbook 的完整性和合规性 |
| 目标券商 API 文档——对账/查询/回报接口 | 对账脚本和恢复 playbook 的实际数据接口——具体字段和 API 待联网核验（见 official-sources.md） |
| 券商对账单样本 | 三方对账的券商侧数据格式——具体格式和字段待联网核验（见 official-sources.md） |
| AWS Well-Architected Framework - Reliability Pillar | 云环境下的可靠性设计最佳实践——虽不直接使用 AWS，但故障隔离/自动恢复/健康检查的设计模式可复用到交易系统 |

## 官方文档

| 文档 | 用途 | 核验状态 |
|------|------|----------|
| 目标券商交易 API 文档（含查询接口/回报接口/资金接口） | 对账脚本的数据源——持仓/成交/资金三条线的字段定义和接口规范 | pending |
| 目标券商费用表（佣金/印花税/过户费等） | 资金对账中费用差异的归因基准 | pending |
| 目标券商融资融券协议（利息计算规则） | 融资账户资金对账的计息规则 | pending |
| 目标券商 SLA / 服务等级协议 | 券商侧异常恢复的等待时间和升级判断的规则基础 | pending |
| 目标券商出入金规则说明 | 资金对账中出入金未达账项的时效性基准 | pending |
| Google SRE Book (在线阅读版) | 监控设计方法论和故障响应流程的权威参考 | pending |
| ITIL 4 Foundation 官方资料 | 事件管理和故障分级的行业标准框架 | pending |

---

> **阅读建议：** 先完成必读（EX01 两节 + SRE Book 两章），再根据进度选择性阅读选读材料。查阅型和官方文档在需要具体字段或规则时按需查阅，不必通读。
>
> **与 EX01 的关系：** EX01 的订单状态机设计（L2）和撤改单幂等（L3）是 EX02 的数据基础。如果对 EX01 的内容不熟悉，建议在开始 EX02 之前回读 EX01 的两个必读章节。

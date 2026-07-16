---
course: CAP01
doc: review-and-retirement
type: example
source_validated_at: pending / 待联网核验
---

# Review and Retirement

> 本文件示范 CAP01 档案中的版本复审和退役页。所有日期、交易笔数、收益、费用、券商、交易规则、数据源和示例阈值均为教学构造或 `pending / 待联网核验`。

## 1. 当前版本

| 字段 | 内容 |
|---|---|
| current_version | v0.3-teaching |
| current_status | Conditional Go / 模拟盘条件通过 |
| last_decision | 允许课堂模拟盘继续收集 20 笔交易证据 |
| last_decision_source | IC01 证据包样例；真实评审记录 pending |
| source_validated_at | pending / 待联网核验 |

## 2. 版本记录

| 版本 | 变更 | 原因 | 影响 | 复审状态 |
|---|---|---|---|---|
| v0.1 | 初始研究假设 | RG01 假设进入验证 | 只能研究，不能交易 | pending |
| v0.2 | 加入成本后回测摘要 | SV01/SV02/SV04 要求成本和显著性 | 可提交 IC01 讨论 | pending |
| v0.3-teaching | 加入风控、TCA 和退役触发 | CAP01 要求完整档案包 | 可做模拟盘课堂演练 | pending |

## 3. 复审计划

| 触发条件 | 动作 |
|---|---|
| 累计 20 笔模拟交易 | 汇总 TR02 周报、TCA01 报告和风险触发记录，回到 IC01 复审 |
| 到达 2026-09-30 | 即使交易不足 20 笔，也必须复审；日期为教学占位，待联网核验 |
| 任一关键外部来源完成核验 | 更新 `source_validated_at`，记录来源、版本和影响 |
| 任一关键外部来源无法核验 | 降级或暂停，不得继续升级 |

## 4. 暂停 / 降级 / 退役条件

| 状态 | 触发条件 | 处理 |
|---|---|---|
| Paused | 连续 10 笔成本后亏损，或实际滑点超过假设 2 倍 | 暂停新开仓，保留已有仓位处置计划 |
| Downgraded | 数据源、费用或券商字段无法稳定复现 | 回到 Research 或 Review，缩小使用范围 |
| Retired | 样本外复审显示 edge 消失，且无法由成本或执行解释 | 停止交易，保留档案和失败原因 |
| Retired | 核心数据源无法合法或稳定获取 | 停止维护，不删除历史记录 |

## 5. 复审会议记录模板

```text
review_date: pending / 待联网核验
reviewer:
strategy_version:
evidence_reviewed:
decision: Go / Conditional Go / Paused / Downgraded / Retired
required_changes:
next_review_trigger:
source_validated_at: pending / 待联网核验
```

## 6. 不合格复审信号

- 只写“继续观察”，没有下一次复审日期或交易笔数。
- 触发暂停条件后仍新增交易。
- 修改入场、退出、仓位、成本或风控规则但不升版本、不写原因。
- 把未联网核验的交易规则、费用、券商字段或数据源写成已验证。

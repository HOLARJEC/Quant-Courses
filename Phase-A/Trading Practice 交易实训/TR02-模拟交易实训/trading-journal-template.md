---
course: TR02
type: template
mode: paper_or_offline_shadow
source_validated_at: pending
---

# TR02 模拟交易日志 · {{date}}

> 只追加事件，不覆盖原计划。全部 ID 使用虚拟/模拟环境；不得记录真实账户凭据。

## 计划

| plan_id | version | created_at | frozen_at | 标的 | 触发 | 失效 | RM02规则版本 | 风险预算 | 计划数量 |
|---|---:|---|---|---|---|---|---|---:|---:|

## 模拟订单身份

| order_id | plan_id | client_order_id | submitted_at | 类型 | 方向 | order_qty | 限价 |
|---|---|---|---|---|---|---:|---:|

## 订单状态事件（只追加）

| event_id | order_id | platform_event_at | observed_at | from_state | to_state | event_qty | cumulative_filled_qty | remaining_qty | available_to_sell | 平台原文/拒绝码 | 证据 |
|---|---|---|---|---|---|---:|---:|---:|---:|---|---|

状态只能由追加事件派生。乱序、重复或未知事件保留原文；更正另加 correction，不覆盖旧事件。

## 模拟成交

| fill_id | order_id | event_id | filled_at | 数量 | 成交价 | 模拟费用 | 证据 |
|---|---|---|---|---:|---:|---:|---|

## 模拟持仓对账

| snapshot_at | 标的 | 成交净额重建数量 | 平台/影子快照数量 | 差异 | 解释 |
|---|---|---:|---:|---:|---|

## 止损处置

| plan_id | trigger_observed_at | trigger_price | exit_order_id | 提交状态 | exit_fill_id | 成交状态 | 未完成风险 |
|---|---|---:|---|---|---|---|---|

> 触发、提交、成交是三件事。只有成交事件改变持仓；止损价不保证成交价。

## 情绪事件

| emotion_event_id | 时间 | 阶段 | 强度1-5 | 冲动/身体反应 | 采取动作 | 关联ID |
|---|---|---|---:|---|---|---|

## 过程与结果

| plan_id | 是否按冻结计划 | 过程对/错 | 模拟结果好/坏/未完成 | 偏差 | 下一动作 |
|---|---|---|---|---|---|

赚钱的违纪仍记“过程错”；守纪亏损不自动证明策略有效。

## 纠错记录

| correction_id | created_at | 被纠正记录 | 原值 | 新值 | 原因 |
|---|---|---|---|---|---|

## 当日结论

- 计划先于订单：__ / __
- 订单/成交/持仓对账差异：__
- 止损触发：__；已提交：__；已成交完成：__
- 计划外动作：__
- 结论：继续模拟 / 暂停修复 / 数据不足

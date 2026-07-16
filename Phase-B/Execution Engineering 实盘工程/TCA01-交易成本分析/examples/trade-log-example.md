---
course: TCA01
example: trade-log-example
status: draft
source_validated_at: pending / 待联网核验
---

# TCA 成交日志样例

> 示例用途：给 `execution/tca_trade_log.csv` 一个 Markdown 可读版。实际作业可导出为 CSV。所有标的、价格、费用、券商字段、交易所规则、行情数据、滑点口径、软件包版本均为教学构造或 pending / 待联网核验。

## 字段说明

| 字段 | 含义 | 核验状态 |
|---|---|---|
| trade_id | 交易编号 | 内部字段 |
| date | 成交日期 | 交易日历 pending / 待联网核验 |
| symbol | 标的代码 | 交易所代码规则 pending / 待联网核验 |
| side | buy / sell | 内部字段 |
| decision_price | 决策时价格，arrival price | 行情数据源 pending / 待联网核验 |
| order_price | 委托价格 | 券商委托字段 pending / 待联网核验 |
| fill_price | 实际成交均价 | 券商成交回报字段 pending / 待联网核验 |
| quantity | 成交数量 | 券商成交回报字段 pending / 待联网核验 |
| fill_rate | 成交数量 / 委托数量 | 券商订单状态字段 pending / 待联网核验 |
| explicit_fee | 佣金、税费等显性费用 | 费用规则 pending / 待联网核验 |
| slippage_bp | 方向调整后的滑点成本 | 公式待本课口径复核 |
| note | 归因备注 | 人工判断 |

## 方向正确的滑点公式

```text
买入 slippage_bp = (fill_price - decision_price) / decision_price * 10000
卖出 slippage_bp = (decision_price - fill_price) / decision_price * 10000
```

正数代表成本，负数代表成交优于 decision price。不要把买入和卖出的公式混用。

## 样例成交日志

| trade_id | date | symbol | side | decision_price | order_price | fill_price | order_qty | fill_qty | fill_rate | explicit_fee | slippage_bp | note |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| TCA-W1-001 | 2026-07-01 | 示例A | buy | 10.00 | 10.05 | 10.06 | 10000 | 10000 | 100% | pending | 60.0 | 追价买入，成交完整但价格差 |
| TCA-W1-002 | 2026-07-02 | 示例A | sell | 10.40 | 10.35 | 10.34 | 10000 | 10000 | 100% | pending | 57.7 | 卖出低于 arrival price |
| TCA-W1-003 | 2026-07-03 | 示例B | buy | 20.00 | 20.00 | 19.98 | 5000 | 3000 | 60% | pending | -10.0 | 成交价好，但未成交部分需算机会成本 |
| TCA-W1-004 | 2026-07-04 | 示例C | sell | 8.00 | 7.96 | 7.90 | 20000 | 20000 | 100% | pending | 125.0 | 小盘卖出冲击明显 |
| TCA-W1-005 | 2026-07-05 | 示例D | buy | 15.00 | 15.02 | 15.01 | 8000 | 8000 | 100% | pending | 6.7 | 成本可接受 |

## 不合格日志片段

| date | symbol | price | result |
|---|---|---:|---|
| 2026-07-01 | 示例A | 10.06 | 买到了 |
| 2026-07-02 | 示例A | 10.34 | 卖掉了 |

## 为什么这个弱日志失败

- 没有 `side`，无法判断买入和卖出滑点方向。
- 没有 `decision_price`，无法计算 arrival slippage。
- 没有 `order_qty` 与 `fill_qty`，无法识别未成交机会成本。
- 没有显性费用字段，无法区分费用和隐性成本。
- 没有券商、交易所、数据源、滑点口径 pending / 待联网核验标记，后续审计无法知道哪些事实尚未确认。

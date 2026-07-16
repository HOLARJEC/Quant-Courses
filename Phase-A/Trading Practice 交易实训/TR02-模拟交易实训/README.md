---
course: TR02
title: 模拟交易实训
status: active
source_validated_at: pending
---

# TR02 · 模拟交易实训

> 课程边界：只在模拟盘或离线影子账本训练“计划 -> 订单 -> 成交 -> 持仓 -> 日志 -> 复盘”。本课不连接真实账户，不授予或暗示真实下单资格。

## 学习路径

1. [M1 模拟盘与订单状态全流程](./lessons/M1-模拟盘开通与下单全流程.md)：演练未成交、部分成交、成交、撤销/拒绝。
2. [M2 入场计划、仓位预算与止损处置](./lessons/M2-入场决策与仓位止损计算.md)：按 [[RM02]] 冻结风险计划，理解止损不保证成交。
3. [M3 五类日志](./lessons/M3-交易日志与情绪记录方法.md)：分开记录计划、订单、成交、持仓和情绪。
4. [M4 过程复盘](./lessons/M4-每日与每周复盘方法.md)：先评价纪律，再描述模拟结果。

四个模块并行循环，不是“一次读完即通过”的线性讲义。

## 配套工件

| 文件 | 用途 |
|---|---|
| [trading-journal-template.md](./trading-journal-template.md) | 五类事件与每日对账模板 |
| [weekly-review-template.md](./weekly-review-template.md) | 周度过程复盘模板 |
| [go-no-go-checklist.md](./go-no-go-checklist.md) | 继续模拟 / 暂停修复 / 数据不足判定 |
| [examples/trading-journal-week-example.md](./examples/trading-journal-week-example.md) | 旧示例；使用前按新版字段复核 |
| [examples/good-weekly-review.md](./examples/good-weekly-review.md) | 周报参考；规则与平台事实仍为 pending |
| [examples/bad-weekly-review.md](./examples/bad-weekly-review.md) | 常见反例 |

## 通过口径

课程通过只表示学习者能稳定生成可审计的模拟工件：

- 计划先于订单，原计划不被事后覆盖。
- 订单、成交和持仓可对账。
- 止损触发、订单提交和成交完成分别统计。
- 仓位与账户热度引用 [[RM02]] 当前版本。
- 盈利的违纪仍判过程失败。
- 平台功能、费用、T+1、涨跌停、停牌与撮合均在核验前保持 `pending`。

真实资金决策需要独立的合规、券商权限、适当性与个人风险评估，不属于本课程的交付或结论。

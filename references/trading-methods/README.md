# Trading Methods References

> 全局策略方法谱系。这里登记“方法是什么、适用条件、A 股落地约束、如何验证”，不替代具体课程 lesson。

## 1. 标准字段

每个方法卡至少包含：

- 核心假设。
- 原始出处或典型资料。
- 适用市场。
- A 股落地约束。
- 典型参数。
- 失效场景。
- 常见误用。
- 对应课程。
- 需要交给 SV01/SV02/SV03/SV05 做的验证。
- `source_validated_at`。

## 2. 首批方法卡队列

| 方法 | 状态 | 对应课程 | 备注 |
|---|---|---|---|
| trend-following | skeleton | SD01, SD04 | 趋势跟随总入口；见 `trend-following.md` |
| turtle-trading | skeleton | SD01 | 海龟规则与仓位管理；见 `turtle-trading.md` |
| mean-reversion | skeleton | SD01, SD05 | 均值回归与相对价值；见 `mean-reversion.md` |
| grid-trading | skeleton | TR02, RM02 | 高风险方法，重点写误用和边界；见 `grid-trading.md` |
| pairs-trading | skeleton | SD05, SV02 | 协整/配对/价差；见 `pairs-trading.md` |
| market-making | skeleton | QF04, TR04 | 面试/微观结构，不默认实盘；见 `market-making.md` |
| chan-theory | skeleton | SD01 | 可作为方法认知，不进入主线验证前不主攻；见 `chan-theory.md` |

## 3. 近期使用规则

- Phase A 只允许把方法当作观察和训练素材，不允许跳过 DE/SV/RM 直接实盘。
- 每种方法必须先过数据、回测、显著性、成本和风控检查。
- 未有 good/bad example 前，不把方法卡标为 active。

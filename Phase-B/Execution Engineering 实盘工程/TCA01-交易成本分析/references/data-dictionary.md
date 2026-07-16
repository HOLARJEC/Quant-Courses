---
course: TCA01
title: 数据字典
type: references
status: draft
source_validated_at: pending / 待联网核验
---

# 数据字典

> `source_validated_at: pending` — 所有字段单位、口径和可得时间待联网核验。

## 字段列表

### 一、交易成本字段
| 字段名（英文） | 中文 | 含义 | 单位 | 可得时间 | 核验状态 |
|---------------|------|------|------|----------|----------|
| commission | 佣金 | 券商收取的交易佣金 | bp 或 元 | T+0（成交后即时可从回报获取） | pending |
| stamp_tax | 印花税 | 卖出时单边征收的印花税（A 股卖出 50bp） | bp 或 元 | T+0 | pending |
| transfer_fee | 过户费 | 股份过户登记费用 | bp 或 元 | T+0 | pending |
| exchange_fee | 交易所规费 | 交易所收取的交易规费 | bp 或 元 | T+0 | pending |
| spread_cost_half | 半价差 | 买入时 mid→ask 的价差成本；卖出时 mid→bid 的价差成本 | bp | T+0（依赖成交时刻的盘口快照） | pending |
| slippage_total | 总滑点 | 决策价到成交均价的偏离，含 spread 与冲击 | bp | T+0 | pending |
| market_impact | 市场冲击成本 | 订单本身推动价格变动的部分，= slippage - half_spread | bp | T+0 | pending |
| delay_cost | 延迟成本 | 决策时刻到首笔成交之间的价格变动 | bp | T+0 | pending |
| opportunity_cost | 机会成本 | 限价单未成交导致的未实现收益 | bp | 事后（需对照未成交信号后续行情） | pending |

### 二、执行质量字段
| 字段名（英文） | 中文 | 含义 | 单位 | 可得时间 | 核验状态 |
|---------------|------|------|------|----------|----------|
| arrival_cost | 实现价差 | 成交均价相对决策时刻中间价的偏离 | bp | T+0 | pending |
| vwap_slippage | VWAP 滑点 | 成交均价相对同期市场 VWAP 的偏离 | bp | T+0（依赖当日累计 VWAP 数据） | pending |
| implementation_shortfall | 实现缺口 | 理想收益（决策价到终期价格的差额）与实际收益（成交价到终期价格的差额）之差 | bp | T+N（依赖终期价格的选择） | pending |
| fill_rate | 成交率 | 指令成交量 / 申报成交量 | % | T+0 | pending |
| avg_fill_price | 加权成交均价 | 成交金额 / 成交数量 | 元 | T+0 | pending |
| decision_price | 决策价 | 策略发出交易信号时的市场中间价（arrival mid） | 元 | T+0 | pending |
| benchmark_price | 基准价 | 用于计算 slippage 的参考价格（VWAP/arrival/close 等） | 元 | 取决于基准类型 | pending |

### 三、盘口深度字段
| 字段名（英文） | 中文 | 含义 | 单位 | 可得时间 | 核验状态 |
|---------------|------|------|------|----------|----------|
| bid_price_l1 | 买一价 | 最优买价 | 元 | T+0（快照） | pending |
| ask_price_l1 | 卖一价 | 最优卖价 | 元 | T+0（快照） | pending |
| bid_volume_l1 | 买一量 | 最优买价挂单量 | 股 | T+0（快照） | pending |
| ask_volume_l1 | 卖一量 | 最优卖价挂单量 | 股 | T+0（快照） | pending |
| bid_price_l2~l5 | 买二至买五价 | 深层买盘挂单价 | 元 | T+0（快照） | pending |
| ask_price_l2~l5 | 卖二至卖五价 | 深层卖盘挂单价 | 元 | T+0（快照） | pending |
| bid_volume_l2~l5 | 买二至买五量 | 深层买盘挂单量 | 股 | T+0（快照） | pending |
| ask_volume_l2~l5 | 卖二至卖五量 | 深层卖盘挂单量 | 股 | T+0（快照） | pending |
| spread_bp | 买卖价差 | (ask_l1 - bid_l1) / mid × 10000 | bp | T+0（快照） | pending |
| mid_price | 中间价 | (ask_l1 + bid_l1) / 2 | 元 | T+0（快照） | pending |

### 四、交易标识字段
| 字段名（英文） | 中文 | 含义 | 单位 | 可得时间 | 核验状态 |
|---------------|------|------|------|----------|----------|
| order_id | 订单编号 | 策略或 OMS 生成的唯一订单标识 | — | T+0 | pending |
| symbol | 标的代码 | 交易标的市场代码 | — | T+0 | pending |
| side | 买卖方向 | B/S（buy/sell） | — | T+0 | pending |
| order_type | 订单类型 | limit/market 等 | — | T+0 | pending |
| trade_time | 成交时间 | 单笔成交的交易所时间戳 | 时间 | T+0 | pending |
| decision_time | 决策时间 | 策略发出信号的时间戳 | 时间 | T+0（策略内部） | pending |

## 常见口径差异

1. **VWAP 的时间窗口：** 部分系统提供的是执行时段的区间 VWAP，部分提供的是当日累计 VWAP，部分只提供收盘后计算的日 VWAP。三者数值不同，计算 VWAP slippage 时必须明确标注所使用的 VWAP 口径。
2. **arrival cost 的基准价格：** 有的系统用信号触发时刻的 mid，有的用 arrival 时刻的 ask/bid，有的用首笔成交时刻的 mid。口径不统一会导致跨策略/跨报告的比较失效。
3. **佣金是否含规费：** 部分券商报价中的"佣金"已含交易所规费，部分不含。引用时必须确认是否含规费。
4. **半 spread 的计算：** 基准 mid 的计算方式（(ask+bid)/2 vs 最新成交价 vs 加权 mid）影响半 spread 的 bp 数值。
5. **机会成本的终期价格：** 有人用 N 分钟后的 mid，有人用 N 分钟后的 VWAP，有人用收盘价。不同终期价格的选择会改变机会成本的估计。

## 已知数据陷阱

1. **盘口快照的时间偏离：** 策略决策时刻与盘口快照时刻之间存在延迟（通常为毫秒到秒级）。高频策略中，这一时间差可能导致 spread 和深度字段与决策时刻的实际盘口不一致。
2. **A 股涨跌停期间的盘口：** 涨跌停时 bid/ask 缺失一侧，mid 和 spread 计算失效，需特殊处理。
3. **集合竞价时段的盘口：** 连续竞价和集合竞价时段的盘口结构不同，混用会引入口径错误。
4. **复权价与原始价：** TCA 计算应统一使用一种价格类型（前复权/后复权/不复权），混用会导致成本计算失真。
5. **VWAP 数据覆盖：** 部分数据源仅在收盘后提供 VWAP，若用于 T+0 的 TCA 判断，需用实时估算值替代并标注 pending。

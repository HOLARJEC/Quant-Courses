# EX01 References

source_validated_at: pending / 待联网核验

> 范围：券商 API、订单状态、拒单码、程序化交易边界、实盘安全检查。R2 阶段只建立骨架，尚未联网核验。

## 1. 服务对象

- EX01 lessons。
- `实盘下单安全检查清单.md`。
- TCA01、EX02/EX03。
- RM02 和 TR03 灰度上线。

## 2. 必备文件

| 文件 | 状态 | 用途 |
|---|---|---|
| `official-sources.md` | planned | 交易所/监管/券商通知入口 |
| `broker-api-notes.md` | planned | QMT/miniQMT/xtquant 或实际券商 API 差异 |
| `reject-code-dictionary.md` | planned | 拒单码、订单状态、成交回报字段 |
| `fees-and-taxes.md` | planned | 佣金、印花税、过户费、经手费等 |

## 3. 待核验主题

- 下单、撤单、查询、回调函数签名。
- 订单状态枚举和状态迁移。
- client_order_id / 委托号 / 备注字段支持情况。
- 程序化交易报备、限速、异常行为边界。

## 4. 安全边界

未核验前，EX01 任何 API 说明只作学习草案，不可作为真钱执行依据。

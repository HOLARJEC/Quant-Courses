---
course: TR04
artifact: market-making-round-sample
status: draft
source_validated_at: 待联网核验
---

# Market Making Round Sample

> 本样例为 internal 教学构造，不代表任何公司、交易所或 prop shop 的真实面试规则。真实题源、计分方式和版权边界均为 pending / 待联网核验。

## 1. Round Record

| 字段 | 示例 |
|---|---|
| game_id | TR04-MMG-SAMPLE-001 |
| product | 两个骰子点数和合约 |
| information_set | 未掷出；合约 payoff 等于点数和 |
| fair_value | 7 |
| bid | 6 |
| ask | 8 |
| spread_reason | 结果不确定、对手有选择权、当前无库存 |
| inventory_before | 0 |
| trade | bought 1 |
| inventory_after | long 1 |
| new_information | 面试官补充：其中一个骰子是 6 |
| updated_fair_value | 9.5 |
| updated_quote | 8.2 bid / 10.2 ask |
| pnl_mark | 训练用 mark-to-fair：买入价 6，更新 fair value 9.5，未实现 +3.5 |
| source_validated_at | 待联网核验 |

## 2. Candidate Explanation

```text
初始 fair value 是两个骰子的期望和 7，所以我围绕 7 报 6 / 8。
成交后我 long 1，下一轮需要注意不要继续无约束增加 long。
新信息是其中一个骰子为 6，另一个骰子的期望为 3.5，所以 updated fair value 是 9.5。
我会围绕 9.5 重新报价，但考虑已有 long，bid 不会太激进，示例报 8.2 / 10.2。
```

## 3. Review Notes

合格点：

- 先给 fair value，再给 quote。
- 成交后记录库存。
- 新信息改变 fair value，而不是只改变语气。
- 报价偏斜能服务库存控制。

常见误区：

- 把 2 到 12 的点数和当成等概率。
- 成交后忘记 inventory_after。
- 有新信息后仍围绕旧 fair value 报价。
- 把该样例说成真实公司题源；真实来源仍是 pending / 待联网核验。

## 4. Acceptance Criteria

- 单轮记录字段完整。
- fair value、bid、ask、spread reason 和 inventory skew 能互相解释。
- 复盘能指出至少 1 个做对点和 1 个下次改进点。
- 保留 `source_validated_at: 待联网核验`，不声称真实面试来源已验证。

---
title: 订单状态图与事件回放矩阵（合格交付物示例）
course: EX01
type: example-good
simulated: true
created: 2026-07-16
---

# 订单状态图与事件回放矩阵

> 本交付物展示订单状态机的完整设计：状态图覆盖全部 9 个教学状态及 UNKNOWN/RECONCILING 分支，事件回放矩阵覆盖 7 个剧本（含 2 个异常升级剧本），每条已受理剧本均通过数量守恒检验，拒单剧本遵守独立不变量。所有数据均为虚构，未连接真实券商接口。

---

## 1. 状态转换图

```
                    ┌─────────────┐
                    │ PENDING_NEW │ ◄── submit()
                    └──────┬──────┘
                           │ ACK(accepted_qty=Q)
                    ┌──────▼──────┐
               ┌───►│     NEW     │
               │    └──────┬──────┘
               │           │ FILL(qty < Q)
               │    ┌──────▼──────────┐
               │    │ PARTIALLY_FILLED│◄──────── FILL(qty < Q, 累计 < Q)
               │    └──┬──────────┬───┘
               │       │ FILL(qty │ cancel_request()
               │       │  = Q)   │
               │       │          ▼
               │       │   ┌──────────────┐
               │       │   │PENDING_CANCEL│◄── cancel_request()
               │       │   └──┬───────────┘
               │       │      │ CANCEL_ACK │  FILL(累计 < Q)
               │       │      │ (cxl_qty)  │  ◄── 撤成竞态
               │       │      ▼            │
               │       │  ┌───────────────┐│
               │       │  │   CANCELLED   ││
               │  ┌────▼──┴──┐           ││
               │  │  FILLED  │           ││
               │  └──────────┘           ││
               │                         ││
               │       ┌─────────────────┘│
               │       │  CANCEL_ACK      │
               │       │  (remaining_qty) │
               │       ▼                  │
               │  ┌─────────────────────┐ │
               │  │ PARTIALLY_CANCELLED │ │
               │  └─────────────────────┘ │
               │                          │
               │  ┌──────────────┐        │
               └──┤   REJECTED   │        │
                  └──────────────┘        │
                                          │
               ┌──────────────────────────┘
               │  数量冲突 或 证据不足
               ▼
         ┌───────────┐
         │  UNKNOWN  │ ◄── 冻结新动作，查询/对账，人工升级
         └───────────┘
```

**状态分类：**

| 类型 | 状态 | 说明 |
|------|------|------|
| 中间态 | `PENDING_NEW`、`NEW`、`PARTIALLY_FILLED`、`PENDING_CANCEL` | 可继续接收事件并转移 |
| 终态 | `FILLED`、`CANCELLED`、`PARTIALLY_CANCELLED`、`REJECTED` | 不可回退到中间态；迟到事件核对数量但不复活 |
| 异常态 | `UNKNOWN` | 当前证据不足以安全推进；冻结所有新动作 |

**转移条件：**

- `PENDING_NEW → NEW`：收到 ACK，券商确认受理，`accepted_order_qty` 确定
- `PENDING_NEW → REJECTED`：收到 REJECT 回报，订单从未被受理
- `NEW → PARTIALLY_FILLED`：收到 FILL 事件，累计成交量 < `accepted_order_qty`
- `NEW → FILLED`：收到 FILL 事件，累计成交量 = `accepted_order_qty`
- `NEW → PENDING_CANCEL`：发出撤单请求
- `PARTIALLY_FILLED → FILLED`：收到 FILL 事件，累计成交量 = `accepted_order_qty`
- `PARTIALLY_FILLED → PENDING_CANCEL`：发出撤单请求
- `PENDING_CANCEL → CANCELLED`：收到 CANCEL_ACK，`filled_qty` = 0
- `PENDING_CANCEL → PARTIALLY_CANCELLED`：收到 CANCEL_ACK，`filled_qty` > 0
- `PENDING_CANCEL → PENDING_CANCEL`：撤成竞态——收到 FILL 事件但撤单尚未确认，更新 `filled_qty`，状态不变
- 任意已受理状态 → `UNKNOWN`：数量守恒被打破，或查询无法确定实情
- 任意中间态 → `REJECTED`：后续回报表明订单从未入池（如被风控熔断拦截）

---

## 2. 事件回放矩阵

> 以下所有剧本均使用虚构订单：
> - **client_order_id**：`CO-20260716-0001`
> - **broker_order_id**：`BO-20260716-08888`
> - **标的**：600519.SH（贵州茅台）
> - **方向**：BUY
> - **委托价**：1,550.00
> - **委托量**：100 股

### 剧本 1：正常全部成交

| 时刻 | 事件 | 状态变化 | `filled_qty` | `open_qty` | `cancelled_qty` | 守恒验证 |
|------|------|----------|-------------|-----------|----------------|----------|
| T+0 | submit() 发出 | → PENDING_NEW | 0 | — | 0 | — |
| T+1s | ACK，accepted_qty=100 | → NEW | 0 | 100 | 0 | 0+0+100=100 ✓ |
| T+3s | FILL 60 | → PARTIALLY_FILLED | 60 | 40 | 0 | 60+0+40=100 ✓ |
| T+5s | FILL 40 | → FILLED | 100 | 0 | 0 | 100+0+0=100 ✓ |

**最终结果：** FILLED，订单全部成交，结束。

---

### 剧本 2：撤单成功（未成交即撤销）

| 时刻 | 事件 | 状态变化 | `filled_qty` | `open_qty` | `cancelled_qty` | 守恒验证 |
|------|------|----------|-------------|-----------|----------------|----------|
| T+0 | submit() 发出 | → PENDING_NEW | 0 | — | 0 | — |
| T+1s | ACK，accepted_qty=100 | → NEW | 0 | 100 | 0 | 0+0+100=100 ✓ |
| T+2s | cancel_request() 发出 | → PENDING_CANCEL | 0 | 100 | 0 | 0+0+100=100 ✓ |
| T+3s | CANCEL_ACK 100 | → CANCELLED | 0 | 0 | 100 | 0+100+0=100 ✓ |

**最终结果：** CANCELLED，订单全额撤销，结束。

---

### 剧本 3：撤单竞态（撤单途中成交同时到达）

| 时刻 | 事件 | 状态变化 | `filled_qty` | `open_qty` | `cancelled_qty` | 守恒验证 |
|------|------|----------|-------------|-----------|----------------|----------|
| T+0 | submit() 发出 | → PENDING_NEW | 0 | — | 0 | — |
| T+1s | ACK，accepted_qty=100 | → NEW | 0 | 100 | 0 | 0+0+100=100 ✓ |
| T+2s | cancel_request() 发出 | → PENDING_CANCEL | 0 | 100 | 0 | 0+0+100=100 ✓ |
| T+2.1s | FILL 30（竞态！） | **仍为** PENDING_CANCEL | 30 | 70 | 0 | 30+0+70=100 ✓ |
| T+3s | CANCEL_ACK 70 | → PARTIALLY_CANCELLED | 30 | 0 | 70 | 30+70+0=100 ✓ |

**要点：** 触发撤单后、撤单确认到达前，是撤成竞态窗口。此窗口内收到的成交回报不能忽略——必须更新 `filled_qty`，等待撤单确认来决定最终剩余量的分配。

**最终结果：** PARTIALLY_CANCELLED，30 股成交，70 股撤销。

---

### 剧本 4：网络超时 → 查询无结果 → 标记 UNKNOWN

| 时刻 | 事件 | 状态变化 | `filled_qty` | `open_qty` | `cancelled_qty` | 动作 |
|------|------|----------|-------------|-----------|----------------|------|
| T+0 | submit() 发出 | → PENDING_NEW | 0 | — | 0 | — |
| T+0.5s | 连接超时，ACK 未收到 | 仍为 PENDING_NEW | 0 | — | 0 | **不重发！** |
| T+3s | query_order(BO 尚未分配) | 无结果返回 | 0 | — | 0 | — |
| T+5s | 再次 query_order，仍无结果 | → **UNKNOWN** | 0 | — | 0 | 冻结新动作，告警人工 |

**要点：** 在 PENDING_NEW 阶段超时，我们不知道订单是否已被券商接收。`query-before-retry` 原则：**先查询，后决策**。两次查询仍无结果 → 不能假设"未报入"就直接重发——因为可能已经报入但延迟确认。此时进入 UNKNOWN，由人工向券商核实后决定：撤销重报 / 该单已无效。

**最终结果：** UNKNOWN，等待人工裁决。

---

### 剧本 5：部分成交后撤单

| 时刻 | 事件 | 状态变化 | `filled_qty` | `open_qty` | `cancelled_qty` | 守恒验证 |
|------|------|----------|-------------|-----------|----------------|----------|
| T+0 | submit() 发出 | → PENDING_NEW | 0 | — | 0 | — |
| T+1s | ACK，accepted_qty=100 | → NEW | 0 | 100 | 0 | 0+0+100=100 ✓ |
| T+4s | FILL 40 | → PARTIALLY_FILLED | 40 | 60 | 0 | 40+0+60=100 ✓ |
| T+5s | cancel_request() 发出 | → PENDING_CANCEL | 40 | 60 | 0 | 40+0+60=100 ✓ |
| T+6s | CANCEL_ACK 60 | → PARTIALLY_CANCELLED | 40 | 0 | 60 | 40+60+0=100 ✓ |

**最终结果：** PARTIALLY_CANCELLED，40 股成交，60 股撤销。

---

### 剧本 6：拒单（股数不整百）

> 下单 55 股（不是 100 的整数倍），在预检通过的情况下（预检模块未上线时），到达券商后被拒绝。

| 时刻 | 事件 | 状态变化 | `rejected_qty` | `accepted_qty` | `filled_qty` | `cancelled_qty` | 独立不变量验证 |
|------|------|----------|---------------|---------------|-------------|----------------|---------------|
| T+0 | submit(55) 发出 | → PENDING_NEW | — | — | 0 | 0 | — |
| T+1s | REJECT，reason="股数不足整手" | → REJECTED | 55 | 0 | 0 | 0 | accepted=0, filled=0, open=0, rejected=55 ✓ |

**要点：** 拒单从未被通道受理（`accepted_order_qty = 0`），因此不适用受理后守恒公式（`filled + cancelled + open = accepted`）。必须使用独立不变量：`accepted = 0, filled = 0, open = 0, rejected = order_qty`。**不能将拒单数量填入 `cancelled_qty`**——撤销的前提是曾被受理，拒绝的含义是从未受理。

**最终结果：** REJECTED。

---

### 剧本 7：数量冲突触发 UNKNOWN（迟到事件打破守恒）

| 时刻 | 事件 | 状态变化 | `filled_qty` | `open_qty` | `cancelled_qty` | 守恒验证 |
|------|------|----------|-------------|-----------|----------------|----------|
| T+0 | submit() | → PENDING_NEW | 0 | — | 0 | — |
| T+1s | ACK，accepted_qty=100 | → NEW | 0 | 100 | 0 | 0+0+100=100 ✓ |
| T+5s | FILL 100 | → **FILLED** | 100 | 0 | 0 | 100+0+0=100 ✓ |
| T+30s | 迟到 FILL 120（累计量 > 已知量！） | **冲突！** | — | — | — | 100+0+0+?≠100 ✗ |

**关键判定：** 订单已在 T+5s 标记为 FILLED（终态），但在 T+30s 收到迟到回报声称累计成交量 120。这打破了数量守恒（120 > 100）。

正确处置：
1. **不静默丢弃**这条迟到事件——它可能代表之前 100 的成交被修正。
2. 不因为"终态"就关闭处理。
3. **立即进入 UNKNOWN/RECONCILING**，冻结该订单关联的全部新操作。
4. 向券商发起查询（`query_order` 或查成交明细），获取权威数据。
5. 等待人工确认后再决定是修正 `filled_qty` 为新值还是保留原值并告警券商侧数据不一致。

**最终结果：** UNKNOWN，查询对账，人工确认后修正或升级为数据异常事件。

---

## 3. 数量守恒检验汇总

对全部已受理剧本逐笔检验：

| 剧本 | 终态 | `filled_qty` | `cancelled_qty` | `open_qty` | `accepted_order_qty` | 守恒 |
|------|------|-------------|----------------|-----------|---------------------|------|
| 1 正常全成 | FILLED | 100 | 0 | 0 | 100 | 100+0+0=100 ✓ |
| 2 全额撤单 | CANCELLED | 0 | 100 | 0 | 100 | 0+100+0=100 ✓ |
| 3 撤单竞态 | PARTIALLY_CANCELLED | 30 | 70 | 0 | 100 | 30+70+0=100 ✓ |
| 5 部成后撤 | PARTIALLY_CANCELLED | 40 | 60 | 0 | 100 | 40+60+0=100 ✓ |

拒单剧本使用独立不变量，不与受理后公式混淆。

---

## 4. 为什么这是合格交付物

1. **状态覆盖完整：** 状态图包含全部 9 个课程教学状态 + UNKNOWN/RECONCILING 分支，清晰区分中间态、终态与异常态。
2. **转移条件明确：** 每一条箭头都标注了特定的触发事件和转移条件，非法跳转（如从终态回退到中间态）在设计上被禁止。
3. **事件回放矩阵充分：** 7 个剧本覆盖正常成交、撤单成功、撤单竞态（本课最关键场景）、网络超时进入 UNKNOWN、拒单独立不变量、部分成交后撤单、迟到事件触发数量冲突——远超验收要求的 6 个剧本，且包含 2 个异常升级剧本（剧本 4 和 7）。
4. **数量守恒全覆盖：** 每个已受理剧本每一步都可验证 `filled + cancelled + open = accepted`；拒单剧本遵守独立不变量且 `cancelled_qty = 0`。
5. **异常处置完整：** 剧本 4（超时查询无结果）和剧本 7（数量冲突）均明确触发"冻结新动作 + 查询/对账 + 人工升级"，未以忽略结束。
6. **虚构数据规范：** 所有订单 ID、价格、时间戳均为虚构，未连接真实券商接口；frontmatter 标注 `simulated: true`。

---

*本交付物满足 EX01 L2 §6 验收全部标准：状态图 ≥ 8 个状态含 UNKNOWN 分支、回放矩阵 ≥ 6 个剧本、已受理剧本均通过数量守恒、至少 2 个异常剧本明确触发查询对账。*

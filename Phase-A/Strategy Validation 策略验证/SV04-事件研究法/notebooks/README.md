---
course: SV04
artifact: notebooks-roadmap
status: roadmap
source_validated_at: pending
---

# SV04 Notebook Roadmap

> 这里不创建 `.ipynb` 文件。本 README 只定义未来事件研究 notebook 的路线。所有事件日期、公告数据、证券代码、交易日历、包行为、公式和外部论文事实均为 `pending / 待联网核验`。

## 目标

未来 notebook 应复现一份 SV04-lite 完整事件研究报告：从事件可获知日对齐开始，计算 AR/CAR，并把横截面 CAR 交给 SV02 做显著性裁决。

## 建议文件

| 顺序 | Notebook 名称 | 目的 | 对应产物 |
|---:|---|---|---|
| 1 | `01-event-definition-and-windows.ipynb` | 固定事件定义、对齐可获知日、生成估计窗/事件窗 | 防前视自查记录 |
| 2 | `02-normal-return-model.ipynb` | 用均值调整和市场模型估正常收益 | 正常收益模型检查表 |
| 3 | `03-ar-car-and-average-curve.ipynb` | 计算单事件 AR/CAR 和平均 CAR 曲线 | 平均 CAR 曲线 |
| 4 | `04-significance-and-verdict.ipynb` | 调用 SV02 判横截面 CAR 显著性 | 事件 edge 裁决 |
| 5 | `05-full-event-study-report.ipynb` | 汇总报告、checklist 和 RG01 登记字段 | 完整事件研究报告 |

## 输入契约

- 事件清单：`event_id`、`symbol`、`announcement_datetime`、`tradable_event_date`、事件类型、触发条件。
- 行情数据：个股和基准的日收益，交易日历对齐。
- 剔除记录：停牌、估计窗不足、事件重叠、beta 异常、缺失行情。

## 验收标准

- `t=0` 必须是可获知日，不是发生日、报告期或生效日。
- 估计窗和事件窗不得重叠，gap 必须写明理由。
- AR/CAR 必须按事件相对日 `tau` 聚合，不按日历日混合。
- 显著性检验对象必须是横截面 `{CAR_i}`。
- 试过多个窗口或事件定义时，必须把 M 送入 SV02 多重检验。
- 结尾必须输出“显著 / 否决 / 检验不了”三选一。

## 解释边界

SV04-lite notebook 只覆盖短窗 AR/CAR 最小闭环。BHAR、多因子模型、标准化 CAR、非参数事件研究检验和横截面 CAR 回归留给 Phase B；相关方法事实待联网核验。

# 数据字典

> `source_validated_at: pending` — 所有字段单位、口径和可得时间待联网核验。

## 字段列表
| 字段名（英文） | 中文 | 含义 | 单位 | 可得时间 | 核验状态 |
|---------------|------|------|------|----------|----------|
| **事件日历字段** |||||
| event_id | 事件唯一标识 | 分配给每个事件样本的唯一 ID | — | 研究构造 | pending |
| event_type | 事件类型 | 公告/调样/财报/监管/解禁等分类标签 | — | 数据库逐条标注 | pending |
| security_code | 证券代码 | 事件对应的股票代码 | — | 数据库逐条标注 | pending |
| announcement_date | 公告日 | 信息对外披露的日期 | YYYY-MM-DD | 数据库时间戳字段 | pending |
| announcement_time | 公告时间 | 公告发布的日内时间（如盘前/盘中/盘后） | HH:MM 或时段标签 | 数据库时间戳字段 | pending |
| obtainable_date | 可获知日 | 市场参与者可以获取该信息的日期（通常等于公告日） | YYYY-MM-DD | 由公告日+时间戳推导 | pending |
| t0_tradable_date | 可交易日（t=0） | 可获知且市场开放、能实际下单的日期 | YYYY-MM-DD | 由可获知日+交易日历顺延推导 | pending |
| report_period_end_date | 报告期结束日 | 业务实际发生的截止日（如年报对应的 12-31） | YYYY-MM-DD | 数据库逐条标注 | pending |
| effective_date | 生效日 | 事件生效的日期（如调样生效日、分红除权日） | YYYY-MM-DD | 数据库逐条标注 | pending |
| **事件属性字段** |||||
| trigger_condition | 触发条件 | 数值阈值、文本标签或名单规则 | 视事件类型而定 | 研究定义 | pending |
| exclusion_flag | 排除标记 | 更正公告、重复事件、停牌、样本不足等排除标记 | 0/1 | 研究构造 | pending |
| repeat_interval_days | 重复事件窗口 | 同一公司相邻两次同类公告的最短间隔 | 交易日 | 研究定义 | pending |
| trading_halt_days | 停牌天数 | 事件窗口内停牌导致的缺失交易日数 | 天 | 交易日历查询 | pending |
| **行情字段** |||||
| trade_date | 交易日 | 市场开市的交易日期 | YYYY-MM-DD | 行情数据 | pending |
| daily_return_pct | 日收益率 | 股票日度收益率 | % | 行情数据（复权方式待核验） | pending |
| daily_return_continuous | 日收益率（连续复利） | R = ln(P_t / P_{t-1}) 或 ln(1 + R_pct) | 连续复利 | 行情数据（复权方式待核验） | pending |
| close_price | 收盘价 | 当日收盘价 | 货币单位 | 行情数据 | pending |
| prev_close_price | 前收盘价 | 前一日收盘价 | 货币单位 | 行情数据 | pending |
| adj_factor | 复权因子 | 分红、送股、配股后的价格调整因子 | 倍数 | 行情数据 | pending |
| market_index_return_pct | 市场指数收益率 | 基准指数（如上证综指、沪深 300 等）的日度收益率 | % | 行情数据 | pending |
| market_index_code | 基准指数代码 | 市场模型的 R_m 来源指数代码 | — | 研究定义 | pending |
| industry_return_pct | 行业指数收益率 | 行业分类对应的行业指数日度收益率 | % | 行情数据 | pending |
| industry_code | 行业分类代码 | 行业或板块分类标识（如申万一级/GICS） | — | 行业分类数据 | pending |
| volume | 成交量 | 日成交量 | 股 | 行情数据 | pending |
| turnover_rate_pct | 换手率 | 日换手率 | % | 行情数据或自行计算 | pending |
| limit_up_down_flag | 涨跌停标记 | 当日是否涨停或跌停 | 0/1/涨/跌 | 行情数据 | pending |
| trading_halt_flag | 停牌标记 | 当日是否停牌 | 0/1 | 交易日历 | pending |
| **市场模型参数字段** |||||
| estimation_window_start | 估计窗起点 | 估计窗口的起始交易日（相对于 t=0 的偏移） | 交易日 | 研究定义 | pending |
| estimation_window_end | 估计窗终点 | 估计窗口的结束交易日（相对于 t=0 的偏移） | 交易日 | 研究定义 | pending |
| alpha_hat | α̂ | 市场模型的截距项估计值 | 日度 | OLS 回归输出 | pending |
| beta_hat | β̂ | 市场模型的斜率（股票对市场的敏感度） | 无单位 | OLS 回归输出 | pending |
| alpha_se | α̂ 标准误 | 截距项的标准误 | 日度 | OLS 回归输出 | pending |
| beta_se | β̂ 标准误 | 斜率的标准误 | 无单位 | OLS 回归输出 | pending |
| r_squared | R² | 市场模型拟合优度 | [0,1] | OLS 回归输出 | pending |
| estimation_obs_count | 估计窗有效观测数 | 估计窗口内含有效日收益数据的天数 | 天 | 数据质量检查 | pending |
| **事件窗口字段** |||||
| event_window_start | 事件窗起点 | 事件窗口的起始交易日（相对于 t=0 的偏移） | 交易日 | 研究定义 | pending |
| event_window_end | 事件窗终点 | 事件窗口的结束交易日（相对于 t=0 的偏移） | 交易日 | 研究定义 | pending |
| gap_window_start | gap 起点 | gap 区间的起始交易日（相对于 t=0 的偏移） | 交易日 | 研究定义 | pending |
| gap_window_end | gap 终点 | gap 区间的结束交易日（相对于 t=0 的偏移） | 交易日 | 研究定义 | pending |
| **AR/CAR 计算字段** |||||
| relative_day | 相对事件日 | 交易日相对于 t=0 的天数偏移（0 = 事件日） | 整数 | 计算构造 | pending |
| actual_return | 实际收益 R_i,t | 股票在相对日 t 的实际收益 | % | 行情数据 | pending |
| normal_return_ma | 正常收益（均值调整） | E[R_i] = 估计窗内 R_i 的均值 | % | 计算输出 | pending |
| normal_return_mm | 正常收益（市场模型） | E[R_i] = α̂ + β̂ × R_m,t | % | 计算输出 | pending |
| normal_return_ff | 正常收益（因子控制） | E[R_i] = α̂ + β̂_m × R_m + β̂_s × SMB + β̂_h × HML | % | 计算输出 | pending |
| ar_ma | AR（均值调整） | R_i,t − normal_return_ma | % | 计算输出 | pending |
| ar_mm | AR（市场模型） | R_i,t − normal_return_mm | % | 计算输出 | pending |
| ar_ff | AR（因子控制） | R_i,t − normal_return_ff | % | 计算输出 | pending |
| car_ma | CAR（均值调整） | 事件窗内 ar_ma 的累积值 | % | 计算输出 | pending |
| car_mm | CAR（市场模型） | 事件窗内 ar_mm 的累积值 | % | 计算输出 | pending |
| car_ff | CAR（因子控制） | 事件窗内 ar_ff 的累积值 | % | 计算输出 | pending |
| ar_std_dev | AR 标准差 | 估计窗内 AR 的日度标准差 | % | 计算输出 | pending |
| **截面汇总字段** |||||
| avg_ar | 平均 AR | 横截面内所有事件的 AR 均值（每日） | % | 计算输出 | pending |
| avg_car | 平均 CAR | 横截面内所有事件的 CAR 均值 | % | 计算输出 | pending |
| median_car | 中位数 CAR | 横截面内所有事件的 CAR 中位数 | % | 计算输出 | pending |
| car_positive_ratio | 正 CAR 占比 | CAR > 0 的事件占样本总额的比例 | [0,1] | 计算输出 | pending |
| car_std_error | CAR 标准误 | 横截面 CAR 的标准误 | % | 计算输出 | pending |
| t_statistic | t 统计量 | CAR 均值 / CAR 标准误，用于检验 CAR 是否显著非零 | 无单位 | 计算输出 | pending |
| p_value | p 值 | CAR 显著性的 p 值 | [0,1] | 计算输出 | pending |
| sample_count | 有效样本数 | 参与横截面汇总的事件数量 | 个 | 数据质量检查 | pending |
| **泄漏检测字段** |||||
| car_pre_event | 事件前 CAR | event_window_start 到 t=-1 的 CAR | % | 计算输出 | pending |
| t_leak | 泄漏 t 统计量 | car_pre_event / (ar_std_dev × √T)，用于泄漏显著性检验 | 无单位 | 计算输出 | pending |
| volume_ratio | 事件前成交量比率 | 事件前区间日均成交量 / 估计窗日均成交量 | 倍数 | 计算输出 | pending |

## 常见口径差异
| 概念 | 数据源 A | 数据源 B | 影响 |
|------|---------|---------|------|
| 日收益率计算 | 简单收益率 R = (P_t − P_{t-1}) / P_{t-1} | 连续复利 R = ln(P_t / P_{t-1}) | 简单收益率的 CAR 不可直接相加跨日——连续复利的 CAR 可通过直接累加 AR 计算 |
| 复权方式 | 前复权（调整历史价格） | 后复权（调整当前价格） | 前复权改变历史价格路径，影响估计窗参数估计的历史可复现性；后复权保持历史价格不变 |
| 公告时间戳 | 只有公告日（YYYY-MM-DD），无日内时间 | 公告日 + 公告时间（含盘前/盘中/盘后标记） | 无日内时间时，t=0 无法正确顺延盘后公告至下一交易日——导致 PIT 偏差 |
| 基准指数 | 上证综指 | 沪深 300 / 中证 500 | β 估计值不同，正常收益基准不同，CAR 不同——需按股票所属板块匹配基准 |
| 停牌处理 | 停牌日收益缺失（跳过） | 停牌日收益填 0 | 填 0 会稀释 CAR 并降低波动率估计；跳过的样本在 CAR 累加时天数不连续 |
| 涨跌停 | 不剔除涨跌停日 | 剔除涨跌停事件/日 | 涨跌停日收益无法反映真实供需，保留会导致 CAR 和统计量均有偏 |

## 已知数据陷阱
1. **t=0 对齐错一天**：盘后公告未顺延至次一交易日，导致事件窗包含了公告发布当日已结束的交易。修正前 CAR 计算会混入事件公布前（当日盘中）的波动，污染"事件后反应"的含义。排查方法：逐条核对 announcement_time 字段。
2. **估计窗被同类事件污染**：同一公司在估计窗 [-120,-21] 内另有同类公告（例如两次并购公告仅间隔 40 个交易日），后一次事件的估计窗参数已包含了前一次事件的效应。排查方法：对每个事件样本，检查同一 security_code 在估计窗内是否有同 event_type 的其他事件，若有则标记为 overlap 或扩大排除窗口。
3. **重复计数同一公告的多个版本**：更正公告、补充公告、不同市场同步公告被误计为多个独立事件。排查方法：事件定义阶段设置 repeat_interval_days，同一事件于短期间内出现多条记录时仅保留第一条。
4. **停牌导致事件窗内交易日不足**：事件窗内停牌天数过多，导致 CAR 基于极少的交易日计算——波动率估计不可靠。排查方法：事件定义阶段设置最小交易日阈值（如事件窗至少需要 3 个有效交易日），不满足则排除该样本。
5. **复权因子断裂（除权除息）**：未使用正确的复权因子调整价格，导致收益在除权除息日出现虚假跳空。排查方法：核对 adj_factor 是否随时间连续，除权除息日前后价格是否为可比口径。
6. **事件前"沉默期"的成交量异常**：事件日前成交量显著放大（如 volume_ratio > 2），可能是信息已在部分渠道扩散的信号——但不一定是内幕信息，也可能是公开研报或媒体预期。排查方法：不直接判定为泄漏，而是标记该样本，检查事件日前是否有公开的研报、媒体报道或行业动态。
7. **PIT 陷进：样本筛选条件使用了公告后信息**：例如筛选"净利润同比上修超过 50%"的事件——这个筛选条件依赖于公告内容本身，无法在事件日前获知。如果在事件定义中混入了此类条件，等于仅在事后知道了哪些事件是"惊喜"——属于前视偏差。排查方法：事件定义的 trigger_condition 只能使用事前可获知的信息（如"发布了业绩预告"），不能使用公告的具体数据内容作为筛选阈值。

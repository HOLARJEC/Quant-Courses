# 必读与推荐阅读

## 必读

| 材料 | 章节 | 为什么读 | 对应 lesson | 读完回答 |
|------|------|----------|-------------|----------|
| Curtis Faith《Way of the Turtle》（海龟交易法则） | 规则系统、仓位管理、止损部分 | 完整理解海龟策略的入场/退出/ATR仓位/加仓金字塔规则系统，理解"风控不是可选插件而是策略本体" | L3 | 海龟策略的利润主要来源是入场信号还是仓位管理？为什么原版海龟同样要求做空？ |
| J. Welles Wilder Jr.《New Concepts in Technical Trading Systems》 | RSI 章节、ATR/True Range 章节 | 理解 RSI 的原始定义（含 Wilder Smoothing 与简单均线的差异）、ATR 的原始计算方式与设计意图 | L2（RSI）、L3（ATR） | RSI 的原始计算方式与 pandas 默认 std 有什么关键差异？Wilder 对超买/超卖的原始阈值建议是什么？ |
| John Bollinger《Bollinger on Bollinger Bands》 | 核心定义章节、回归与突破的区分、squeeze 部分 | 布林带原作者对指标设计逻辑、参数选取依据、回归与突破两种解读的区分、以及 squeeze 的实际边界说明 | L4 | 布林带原作者的参数建议（N/k）是什么？他对"中轨±2σ = 95%概率区间"这个说法持什么态度？ |
| Ernest Chan《Quantitative Trading》 | 均值回归 vs 趋势跟随的量化视角、过拟合警示章节 | 建立两类策略底层假设差异的量化直觉，理解参数搜索中的过拟合陷阱 | L1–L5 贯穿 | 均值回归和趋势跟随在统计假设上的根本分歧是什么？Chan 如何描述过拟合的新手陷阱？ |

## 选读

| 材料 | 章节 | 用途 |
|------|------|------|
| Perry Kaufman《Trading Systems and Methods》 | 趋势跟随系统、均值回归系统、测试方法章节 | 百科全书式参考，提供双均线、通道突破、RSI、布林带等策略的数学定义与变体全景，适合遇到具体实现分歧时查阅 |
| Michael Covel《Trend Following》/《The Complete TurtleTrader》 | 海龟实验历史背景、趋势跟随哲学 | 补充 L3 海龟策略的历史语境，理解海龟实验在趋势跟随领域的地位与争议 |
| Robert Carver《Systematic Trading》 | 组合构建、风险预算、回测流程章节 | 与本课的回测纪律、风险预算和横向对比方法高度相关，适合作为 L5 的补充框架 |
| Andrew Lo & Craig MacKinlay《A Non-Random Walk Down Wall Street》 | 动量与反转效应的统计检验章节 | 为 L1/L2 的趋势跟随/均值回归假设提供学术视角的统计证据与局限 |
| Fama & French (1993) "Common Risk Factors in the Returns on Stocks and Bonds" | 全文 | 多因子模型的学术原点，为 L6 的截面多因子直觉和后续 SD02 提供理论基础 | pending |
| Jegadeesh & Titman (1993) "Returns to Buying Winners and Selling Losers" | 全文 | 动量因子的原始学术文献，为 L1 趋势跟随和 L6 动量因子提供学术来源 | pending |

## 查阅型

| 材料 | 用途 |
|------|------|
| 原始海龟交易规则文档（The Original Turtle Trading Rules） | L3 规则核验：对照 Curtis Faith 书籍之外的原始规则文本，确认参数和状态机逻辑 |
| Wilder 原始 ATR 定义（《New Concepts》对应章节） | L3 中 ATR 的 Wilder Smoothing 与课程中使用的简单均线/SMA 实现的对照参考 |
| Richard Donchian 原始通道定义 | L3 中唐奇安通道的历史定义来源，确认不含当日数据的原始设计意图 |
| 中证指数公司 / A 股交易所官方费率、整手规则、涨跌停与停复牌规则 | L1–L5 成本建模与不可成交状态核验（路由 QF02/EX01） |
| backtesting.py 官方文档 — 撮合、佣金、`trade_on_close`、止损执行语义 | L1–L5 回测框架的订单执行语义核验 |
| TA-Lib / MyTT 中 RSI、ATR、BBANDS 的实现文档 | L2/L3/L4 指标计算对照，确认平滑方式、ddof 口径与课程实现的一致性 |

## 官方文档

| 文档 | 用途 | 核验状态 |
|------|------|----------|
| backtesting.py 当前版本 API 文档 | 验证 Strategy/Backtest/optimize/crossover 接口语义、撮合模型与成本模型 | pending |
| pandas `.rolling().std()` ddof 参数默认行为 | 验证布林带滚动标准差的自由度口径与原始定义的一致性 | pending |
| A 股上交所/深交所交易规则（T+1、涨跌停、整手、停复牌） | 核验 L1–L5 中不可成交状态建模的法律依据 | pending |
| 聚宽 (JoinQuant) 回测引擎文档 | L5 交叉验证：对比本地 backtesting.py 与聚宽的撮合/成本差异 | pending |
| TA-Lib 官方文档 — RSI/ATR/BBANDS 函数签名 | 核验课程自写指标与行业标准库实现的一致性 | pending |

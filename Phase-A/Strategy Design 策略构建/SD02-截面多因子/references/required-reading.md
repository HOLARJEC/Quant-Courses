# 必读与推荐阅读

## 必读

| 材料 | 章节 | 为什么读 | 对应 lesson | 读完回答 |
|------|------|----------|-------------|----------|
| Fama E F, French K R. Common risk factors in the returns on stocks and bonds[J]. Journal of Financial Economics, 1993. | 全文 | 截面多因子模型的奠基文献，提出三因子模型（市场、市值 SMB、价值 HML），是理解所有截面因子研究的原点 | L1, L3 | 三因子模型的 SMB 和 HML 分别对应什么经济逻辑？为什么用市值和账面市值比这两个变量？ |
| Fama E F, French K R. International tests of a five-factor asset pricing model[J]. Journal of Financial Economics, 2017. | 简介与因子定义部分 | 五因子模型（市场、市值、价值、盈利 RMW、投资 CMA）是当前学术界的基准因子模型，SD02 的中性化残差评估必须理解这些已知风险因子 | L3, L4 | 盈利因子 RMW 和投资因子 CMA 各自是怎么构造的？为什么在原有三因子上新加这两个？ |
| Jegadeesh N, Titman S. Returns to buying winners and selling losers: Implications for stock market efficiency[J]. Journal of Finance, 1993. | 全文 | 动量因子的原始出处，SD02 L5 使用的动量因子（过去 N 日收益）直接来源于此 | L1, L5 | 论文中动量策略的持有期和形成期是如何定义的？动量收益在长期是否存在反转？ |
| Carhart M M. On persistence in mutual fund performance[J]. Journal of Finance, 1997. | 四因子模型部分 | 将动量因子（WML）加入 Fama-French 三因子，形成四因子模型，是截面研究中处理动量暴露的必读文献 | L3, L4 | 为什么 Carhart 认为基金业绩持续性主要来自动量因子暴露，而非选股能力？ |

## 选读

| 材料 | 章节 | 用途 |
|------|------|------|
| Cochrane J H. Presidential address: Discount rates[J]. Journal of Finance, 2011. | 全文 | 从"截面收益可预测性"角度理解因子研究的深层经济学含义——截面因子收益差异到底是风险补偿还是错误定价 |
| Green J, Hand J R M, Zhang X F. The characteristics that provide independent information about average US monthly stock returns[J]. Review of Financial Studies, 2017. | 因子列表与独立性检验 | 系统梳理了 94 个公司特征类因子，帮助理解"因子动物园"问题的范围和因子相关性对合成的影响 |
| Asness C S, Frazzini A, Pedersen L H. Quality minus junk[J]. Review of Accounting Studies, 2019. | 质量因子定义 | 质量因子的综合性框架——盈利、增长、安全、分红四大维度合成质量得分，是理解"多因子合成"的经典案例 |
| Novy-Marx R. The other side of value: The gross profitability premium[J]. Journal of Financial Economics, 2013. | 全文 | 毛利/资产比因子（盈利因子的一种），展示盈利因子原始构造和实证逻辑 |
| Ang A, Hodrick R J, Xing Y, Zhang X. The cross-section of volatility and expected returns[J]. Journal of Finance, 2006. | 全文 | 异质波动率与截面收益的关系，是低波动/异质波动因子的核心文献 |
| Hou K, Xue C, Zhang L. Digesting anomalies: An investment approach[J]. Review of Financial Studies, 2015. | q-factor 定义 | 从投资经济学角度提出的 q-factor 模型（市场、市值、投资、盈利），是 Fama-French 五因子的竞争模型 |
| Daniel K, Titman S. Evidence on the characteristics of cross sectional variation in stock returns[J]. Journal of Finance, 1997. | 特征 vs 协方差部分 | 特征模型与风险因子模型的经典争辩：截面收益差异到底来自公司特征还是来自协方差风险 |
| Fama E F, French K R. Dissecting anomalies[J]. Journal of Finance, 2008. | 因子组合方法 | Fama-French 如何用交叉分组构造因子收益——因子的构造方法论直接对应 SD02 的分组单调性评估 |

## 查阅型

| 材料 | 用途 |
|------|------|
| Bali T G, Engle R F, Murray S. Empirical Asset Pricing: The Cross Section of Stock Returns[M]. Wiley, 2016. | 截面实证资产定价的系统性教材，覆盖因子构造、IC/ICIR 计算、Fama-MacBeth 回归等各环节，可在需要查具体方法时翻阅 |
| McLean R D, Pontiff J. Does academic research destroy stock return predictability?[J]. Journal of Finance, 2016. | 因子发表后衰减效应——量化评估"因子被发表后收益下降多少"，帮助判断因子的 OOS 可持续性 |
| Harvey C R, Liu Y, Zhu H. … and the cross-section of expected returns[J]. Review of Financial Studies, 2016. | 多重检验校正的经典文献，对应 SD02 L4 中因子多次尝试需要做的多重性校正，SV02 会深入展开 |
| Fama E F, MacBeth J D. Risk, return, and equilibrium: Empirical tests[J]. Journal of Political Economy, 1973. | Fama-MacBeth 两阶段截面回归的原始出处，是截面因子定价检验的基本方法 |
| 刘洋溢, 廖妮, 曾力. 因子投资：方法与实践[M]. 电子工业出版社, 2022. | 中文因子投资实践教材，内容覆盖 A 股因子构造、IC/IR 评估、多因子合成，与中国市场实操场景对齐 |

## 官方文档

| 文档 | 用途 | 核验状态 |
|------|------|----------|
| pandas 官方文档 `DataFrame.rank(method='average')` 及相关 | Rank IC 计算、因子分位数排序与去极值/标准化的工程实现 | pending |
| statsmodels 官方文档 `OLS` / `WLS` 及 `patsy` formula | L3 行业市值中性化的回归取残差实现 | pending |
| `backtesting.py` 官方文档与源码 | SD02 所用的回测框架，组合交易执行、成本模型、订单状态管理 | pending |

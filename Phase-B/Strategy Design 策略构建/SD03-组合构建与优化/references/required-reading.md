# 必读与推荐阅读

> 以下阅读材料的章节、页码和 URL 均为 `pending / 待联网核验`，请自行检索最新版本。

## 必读

| 材料 | 章节 | 为什么读 | 对应 lesson | 读完回答 |
|------|------|----------|-------------|----------|
| Markowitz, H. (1952). "Portfolio Selection." *The Journal of Finance* | 全文 | 均值-方差模型原文，理解组合优化的数学起源——为什么组合风险不是各资产风险的简单加权 | L2, L4 | 用自己的话解释协方差矩阵的"对角线项"和"非对角线项"分别代表什么风险来源 |
| Grinold, R. & Kahn, R. (2000). *Active Portfolio Management* | 第4章（期望收益预测）、第6章（组合构建） | 主动管理中从 alpha 到权重的标准框架：如何将信号强度映射为仓位，以及约束如何修改最优解 | L1, L3 | 书中如何描述"信息系数 IC 与最优主动仓位"之间的关系 |
| Roncalli, T. (2013). *Introduction to Risk Parity and Budgeting* | 第1–3章（风险预算的定义、风险贡献分解、风险平价组合构建） | 风险预算的经典表述：MRC/RC/PRC 的推导、风险平价组合的构造、与均值-方差的对比 | L2 | RC 之和等于组合方差的数学证明中，哪一步最容易被误解 |
| Scherer, B. (2015). *Portfolio Construction and Risk Budgeting* (第5版) | 第2章（组合优化基础）、第3章（协方差矩阵估计） | 实践导向的组合优化教材：约束编码、协方差估计的样本误差、收缩估计的必要性 | L2, L4 | 样本协方差矩阵在什么条件下可能失去半正定性，后果是什么 |
| Michaud, R. & Michaud, R. (2008). *Efficient Asset Management* | 第3章（均值-方差优化的局限）、第6章（重抽样效率前沿） | 均值-方差优化器的输入敏感性：为什么微小输入误差会导致权重剧烈变化（误差放大问题） | L4 | 什么是"误差最大化"现象，它与角点解的关系是什么 |

## 选读

| 材料 | 章节 | 用途 |
|------|------|------|
| Ledoit, O. & Wolf, M. (2004). "A well-conditioned estimator for large-dimensional covariance matrices." *Journal of Multivariate Analysis* | 全文 | 协方差矩阵收缩估计的经典方法——当资产数量接近或超过样本长度时，样本协方差矩阵不可用时的补救方案 |
| DeMiguel, V., Garlappi, L. & Uppal, R. (2009). "Optimal Versus Naive Diversification: How Inefficient is the 1/N Portfolio Strategy?" *Review of Financial Studies* | 第1–3节 | 实证比较等权组合与各类优化组合的样本外表现——为什么简单方法常胜复杂方法 |
| Maillard, S., Roncalli, T. & Teiletche, J. (2010). "The Properties of Equally Weighted Risk Contribution Portfolios." *Journal of Portfolio Management* | 全文 | 风险平价（等风险贡献）组合的数学性质和实证表现 |
| Qian, E. (2005). "Risk Parity and Diversification." *PanAgora Research Paper* | 全文 | 风险平价的早期实践文献——如何将组合风险分解到各资产并进行预算分配 |
| Best, M. & Grauer, R. (1991). "On the Sensitivity of Mean-Variance-Efficient Portfolios to Changes in Asset Means." *Review of Financial Studies* | 全文 | 均值-方差前沿对预期收益估计误差的极端敏感性——优化器为什么会被"精确的噪音"误导 |
| Grinold, R. (2006). "A Dynamic Model of Portfolio Management." *Journal of Investment Management* | 第2–3节 | 换手成本的系统建模——如何将交易成本写入目标函数或约束，以及换手惩罚系数如何影响最优权重路径 |
| Brandt, M. et al. (2009). "Parametric Portfolio Policies: Exploiting Characteristics in the Cross-Section of Equity Returns." *Review of Financial Studies* | 全文 | 将股票特征直接参数化为组合权重函数——一种绕过传统优化器的替代方案 |

## 查阅型

| 材料 | 用途 |
|------|------|
| Fabozzi, F., Kolm, P., Pachamanova, D. & Focardi, S. (2007). *Robust Portfolio Optimization and Management* | 鲁棒优化的技术与应用——如何处理输入不确定性（贝叶斯方法、不确定性集、最差情况优化） |
| Meucci, A. (2005). *Risk and Asset Allocation* | 协方差矩阵估计、风险分解和多资产配置的数学工具箱 |
| Connor, G. & Korajczyk, R. (2010). *Portfolio Risk Analysis* | 因子模型用于协方差矩阵简化和风险分解 |
| Engle, R. (2002). "Dynamic Conditional Correlation: A Simple Class of Multivariate GARCH Models." *Journal of Business & Economic Statistics* | 时变协方差矩阵估计——当相关性随时间变化时的处理方案 |
| Almgren, R. & Chriss, N. (2001). "Optimal Execution of Portfolio Transactions." *Journal of Risk* | 最优执行与交易成本模型——如何把交易成本纳入组合优化框架 |
| Kritzman, M., Page, S. & Turkington, D. (2010). "In Defense of Optimization: The Fallacy of 1/N." *Financial Analysts Journal* | 对等权优越论的质疑——在什么条件下优化方法确实优于简单规则 |

## 官方文档

| 文档 | 用途 | 核验状态 |
|------|------|----------|
| A股交易所交易规则（上交所/深交所/北交所，最新版） | 停复牌规则、涨跌停限制、T+1 制度、最小交易单位等可执行约束 | pending |
| 行业分类体系文档（申万/中信/恒生，最新版） | 行业分类的标准、修订历史和成分归属规则 | pending |
| 指数编制方案（中证指数有限公司等，最新版） | 成分股调整规则、权重上限、行业约束——用于组合对标的跟踪和约束设计 | pending |
| 券商/数据源费用与流动性数据文档 | 交易费率、印花税、日成交量和换手率口径定义 | pending |
| cvxopt / cvxpy / scipy.optimize 官方文档 | Python 凸优化库的用法——约束编码、求解器选择和诊断输出 | pending |
| PyPortfolioOpt / Riskfolio-Lib 官方文档 | 开源组合优化库的 API 和示例 | pending |

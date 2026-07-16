# 必读与推荐阅读

## 必读

| 材料 | 章节 | 为什么读 | 对应 lesson | 读完回答 |
|------|------|----------|-------------|----------|
| Penman, "Financial Statement Analysis and Security Valuation" | 第 7–10 章（权责发生制会计与盈利质量） | 建立利润表、资产负债表、现金流量表联读的理论基础，理解权责发生制下利润与现金流背离的根本原因 | L1 | 净利润增长在什么条件下不反映盈利质量改善？列举至少三种情景 |
| Schilit & Perler, "Financial Shenanigans" | Part 2 Earnings Manipulation（收入确认操纵、费用资本化等章节） | 识别收入确认时点前移、费用递延、渠道压货等常见的盈利质量陷阱，为三表联读提供反面案例库 | L1 | 从 A 公司教学案例中判断是否存在书中描述的某种操纵模式，说明依据和不确定项 |
| Sloan, R. "Do Stock Prices Fully Reflect Information in Accruals and Cash Flows about Future Earnings?" (The Accounting Review, 1996) | 全文 | 理解应计利润异常与未来收益的关系——盈利质量的经典实证研究，是三表联读框架的学术基础 | L1, L4 | 应计利润的持续性低于现金流，这个结论如何转化为事件研究假设中的方向变量？ |
| Fridson & Alvarez, "Financial Statement Analysis: A Practitioner's Guide" | 第 3 章（收入质量）、第 6 章（现金流分析） | 实务导向的收入质量分析框架——增长来源、回款质量、存货信号、毛利率拆解 | L2 | 收入质量分析的核心维度有哪些？每个维度对应报表中的哪个科目？ |
| 课程 [[DE03]] 基本面与财务数据 | 财务字段、披露日、PIT 和重述处理 | 确保财报分析的字段定义与回测中的字段可得性对齐——区分账面数值与可交易信号 | L1 | 你在 L1 中使用的财务数据字段，在回测时实际可用的时间点是什么？ |
| 课程 [[SV04]] 事件研究法 | 事件日、样本范围、方向、窗口、反方解释 | 把 L1–L3 产出的阅读判断转化为有统计依据的事件研究假设包 | L4 | 事件研究假设的五个要素是什么？你的假设是否全部满足？ |
| 公司定期报告原文、业绩说明材料、公告原文 | 全文（选择 1 家标的，至少 3 期） | 获取财报原始信息——所有分析的前提是阅读原始披露，而非财经媒体的摘要 | L1–L4（全程伴随） | 每期报告阅读后，在 `qm/financial_statement_reading_note.md` 中填写三表联读模板 |

## 选读

| 材料 | 章节 | 用途 |
|------|------|------|
| Healy & Wahlen, "A Review of the Earnings Management Literature and Its Implications for Standard Setting" (Accounting Horizons, 1999) | 全文 | 盈余管理文献综述——系统了解管理层调节账面利润的动机和手段，补充三表联读的理论深度 |
| Beneish, M. "The Detection of Earnings Manipulation" (Financial Analysts Journal, 1999) | 全文 | M-Score 模型——将三表联读的定性判断转化为定量指标，为 L4 假设构建提供量化参考 |
| Dechow, Ge & Schrand, "Understanding Earnings Quality: A Review of the Proxies, Their Determinants and Their Consequences" (JAE, 2010) | 全文 | 盈利质量代理变量的全面回顾——从学术角度理解收入质量各维度的测量方法及其局限性 |
| Lev & Thiagarajan, "Fundamental Information Analysis" (JAR, 1993) | 全文 | 基本面信号的系统性识别方法——将三表联读中的科目变化映射为可量化的基本面信号 |
| Li, F. "The Information Content of Forward-Looking Statements in Corporate Filings—A Naive Bayesian Machine Learning Approach" (JAR, 2010) | 全文 | 管理层措辞的量化分析方法——为 L3 的措辞分析框架提供 NLP 视角的补充 |
| 课程 [[DE04]] 事件日历与公告 | 公告时间戳、事件日历、盘前盘后口径 | 将 L3 的措辞变化与精确的事件时间对齐，判断措辞变化相对于价格变化的时序关系 |
| 课程 [[SV02]] 统计检验直觉 | 假设检验、p 值、样本量 | 确保 L4 产出的事件研究假设在统计方法上合理 |

## 查阅型

| 材料 | 用途 |
|------|------|
| 企业会计准则（CAS）/ IFRS / US GAAP 原文（版本待核验） | 核验收入确认规则、费用匹配原则、资产减值测试标准等会计政策的具体条文——区分"教学解读"与"规则原文" |
| 交易所披露规则文件（上交所/深交所/港交所/SEC，版本待核验） | 核验定期报告、业绩预告、业绩快报的披露时限和格式要求——确认信息披露的时间窗口 |
| 数据源字段手册（Wind/Bloomberg/FactSet，版本待核验） | 核验财务字段的名称、定义、计算口径和可得时点——确保分析变量在数据层面可落地 |
| Penman, "Accounting for Value" | 查阅型——权责发生制会计与估值框架的深度参考，用于补充 L1 三表联读的理论基础 |
| Lundholm & Sloan, "Equity Valuation and Analysis" | 查阅型——从估值角度理解财报分析的输出如何转化为定价判断 |

## 官方文档

| 文档 | 用途 | 核验状态 |
|------|------|----------|
| 上交所股票上市规则——定期报告披露章节（最新版） | 确认 A 股上市公司定期报告的披露时限和内容格式要求 | pending |
| 深交所股票上市规则——定期报告披露章节（最新版） | 同上，深市公司 | pending |
| 港交所上市规则 Appendix D2（定期报告内容要求） | 确认港股上市公司财报披露的内容和结构 | pending |
| SEC Regulation S-X（财务报告内容与格式） | 确认美股上市公司财报披露要求 | pending |
| IFRS 15 Revenue from Contracts with Customers | 核验收入确认的五步法模型——L2 收入质量分析的规则基础 | pending |
| ASC 606 Revenue Recognition | 与 IFRS 15 对标的美国会计准则收入确认规则 | pending |
| 中国企业会计准则第 14 号——收入（2017 修订版） | 与中国 IFRS 15 等效的国内准则——核验 A 股收入确认规则 | pending |

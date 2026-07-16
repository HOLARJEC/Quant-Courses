# 必读与推荐阅读

## 必读

| 材料 | 章节 | 为什么读 | 对应 lesson | 读完回答 |
|------|------|----------|-------------|----------|
| Anthropic Claude API 官方文档 | Messages API、System Prompts、Tool Use、Structured Outputs | 本课 Claude API 接入的核心依赖，所有 API 签名以官方文档为准 | L04 · 接入 Claude API 与每日简报 | 1. messages 接口的核心参数有哪些？2. 如何让 Claude 输出结构化 JSON？3. 速率限制和数据保留策略是什么？ |
| akshare 官方文档 | 宏观数据接口（PMI/CPI/社融）、运价数据接口（BDI）、北向资金接口 | 抓取层中宏观与运价数据的主要来源，需核实具体接口名 | L03 · 信息源矩阵与抓取技术 | 1. 支持哪些宏观指标？2. 数据更新频率与延迟？3. 接口是否需要 API key？ |
| [[SV01]] 回测方法与绩效分析 | 回测框架、绩效指标定义、统计显著性判定口径 | 本课假设验证管道直接复用 SV01 的回测方法论和绩效指标——这是区别于"AI 讲故事"的核心 | L05 · 假设验证管道 | 1. 回测引擎的输入格式是什么？2. 绩效指标（Sharpe/MaxDD/IC）的计算口径？3. p-value 和 IC 的判定阈值？ |
| [[QF01]] 金融市场基础 | 市场有效性（EMH）、Price In、预期差、Alpha 的定义 | 必须先懂 Price In，才知道 Agent 该去找什么（市场还没反应过来的信息含义） | L01 · 设计哲学（前置） | 1. 什么叫"Price In"？2. 预期差的定义？3. Alpha 和 Beta 的区别？ |

## 选读

| 材料 | 章节 | 用途 |
|------|------|------|
| LangChain 官方文档与 Cookbook | Agents、Chains、Memory、Callbacks | 了解 Agent 编排的主流框架实践，作为设计多 Agent 架构的参考——但不照搬，本课强调 Agent 角色的领域边界而非通用链式调用 |
| AutoGPT / BabyAGI 项目论文与技术报告 | 架构设计、任务分解、自主循环 | 理解自主 Agent 的设计模式（目标分解 → 任务执行 → 结果评估 → 迭代），对比本课"Agent 只做假设生成不做决策"的差异化定位 |
| ReAct: Synergizing Reasoning and Acting in Language Models (Yao et al., 2023) | 全文 | 了解 Reasoning + Acting 的经典 paradigm，理解为什么 Agent 需要"思考→行动→观察"循环而非一步输出 |
| Tree of Thoughts: Deliberate Problem Solving with Large Language Models (Yao et al., 2023) | 全文 | 理解 LLM 多步推理的搜索策略，与本课的 Risk Sentinel 对抗性审查机制对比 |
| Reflexion: Language Agents with Verbal Reinforcement Learning (Shinn et al., 2023) | 全文 | 理解 Agent 如何从反馈中自我修正——与本课"假设被统计检验否决后反馈给 Agent 修正逻辑"形成对照 |
| Generative Agents: Interactive Simulacra of Human Behavior (Park et al., 2023) | 全文 | 多 Agent 协作与记忆机制的经典论文——可对比本课 5 个 Agent 角色的设计思路 |
| 事件研究法（Event Study）入门文献 | MacKinlay (1997) "Event Studies in Economics and Finance" 或等价的综述文章 | L05 假设验证管道的统计方法论基础——理解事件窗、估计窗、异常收益（AR/CAR）的计算和检验 |
| Reddit API (PRAW) 官方文档 | Authentication、Subreddit Search、Submission/Comments | L03 信息源抓取——Reddit 社媒数据（r/algotrading、r/wallstreetbets）的获取方式，需核实当前 API 政策和合规要求 |
| X/Twitter API 官方文档（v2） | Search Tweets、Filtered Stream、Rate Limits | L03 信息源抓取——X KOL 数据的获取方式，API 政策多变，需核实当前可用方式与合规要求 |
| scipy.stats 官方文档 | ttest_ind、ttest_1samp、pearsonr、spearmanr | L05 统计检验——t 检验、相关性检验、p-value 计算的具体 API 用法 |
| 多 Agent / Prompt Engineering 公开最佳实践 | Anthropic Prompt Engineering Guide、OpenAI Prompt Engineering Guide | L02 多 Agent 角色设计——作为 prompt 框架设计的思路参考，不照搬通用模板 |

## 查阅型

| 材料 | 用途 |
|------|------|
| [[RG01]] 假设登记系统操作规范 | 登记 prompt 版本、数据版本、命题状态——本课证据链和假设队列的管理规范 |
| [[RG02]] AI 辅助效果评估规范 | 评估 AI 辅助是否比无 AI 流程产生了可测量增益——决定流程是否继续投工程资源 |
| [[SV02]] 匹配推断与统计命题验证 | 连续策略的统计验证框架——L05 假设检验的补充方法论 |
| [[SV04]] 离散事件验证框架 | 公告/财报等离散事件的完整窗口和依赖推断硬门——L05 中离散事件命题的路由目标 |
| [[SD01]] 策略实验课 | 验证通过的信号如何作为因子/择时条件接入策略框架——L06 的信号出口 |
| [[TR02]] 模拟交易实训 | 信号在模拟盘接受实盘环境检验——L06 的灰度流程 |
| 巨潮资讯网（cninfo.com.cn） | 公告/财报的一手来源——L03 信息源矩阵中的 A 股公告源 |
| 雪球（xueqiu.com） | A 股社区情绪数据来源——L03 信息源矩阵中的情绪源 |
| Nitter / RSS 替代方案 | X/Twitter 数据获取的替代途径——L03 信息源抓取，当官方 API 不可用时的备选方案 |
| 上海航运交易所官网（SSE） | BDI/SCFI 等运价指数的一手来源——L03 信息源矩阵中的运价数据源 |

## 官方文档

| 文档 | 用途 | 核验状态 |
|------|------|----------|
| Anthropic Claude API Reference (docs.anthropic.com) | L04 Claude API 接入——messages、system prompt、tool use、structured outputs 的权威参考，所有代码 API 以官方文档为准 | pending |
| akshare 文档 (akshare.akfamily.xyz) | L03 宏观数据（PMI/CPI/社融）、运价数据（BDI）、北向资金接口——具体接口名需核实 | pending |
| Reddit API / PRAW 文档 | L03 Reddit 社媒数据获取——API 政策与合规要求需核实 | pending |
| X/Twitter API v2 文档 | L03 X KOL 数据获取——API 政策多变，当前可用方式需核实 | pending |
| LangChain 官方文档 (python.langchain.com) | L02 Agent 编排框架参考——版本和 API 签名需核实 | pending |
| scipy.stats 文档 (docs.scipy.org) | L05 统计检验——t 检验、相关性、p-value 计算的 API 参考 | pending |

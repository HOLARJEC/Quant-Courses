# 必读与推荐阅读

## 必读

| 材料 | 章节 | 为什么读 | 对应 lesson | 读完回答 |
|------|------|----------|-------------|----------|
| [[RG01]] L2 假设台账设计 | 全文，重点：台账九字段定义、状态机五态流转 | AI02 所有映射操作以 RG01 的九字段和状态机为唯一规范依据，不另造字段和流程 | L1, L4 | Agent 假设和人工假设共用同一套台账时，九个字段中哪些字段的填写规则完全一致、哪些需要额外规则？ |
| [[RG01]] L3 实验登记与参数版本 | 全文，重点：实验登记表格式、M 计数规则、参数版本约定 | Provenance 记录的存放位置（关联实验登记号）、M 计数对去重后独立假设数的影响 | L2, L3 | 如果去重后的 Agent 独立假设数 N < 去重前的原始产出数 M，SV02 的多重检验校正应该用 N 还是 M？为什么？ |
| [[AI01]] 多 Agent 角色设计 | Agent 输出格式、角色职责、prompt 结构章节 | 理解你要接入的输入长什么样——Agent 的身份定义、输出 schema、推理链结构直接影响映射和去重策略 | L1, L2, L3 | 你的 Agent 系统当前一次调用产出几条假设？每条假设的论据链在输出中是否结构可见，还是隐含在自然语言叙述中？ |
| Agent 结构化输出规范与 JSON Schema | JSON Schema 核心规范（type/description/enum/required）；结构化输出设计原则 | Agent 假设文本如果从一开始就按结构化 schema 输出（方向/标的/时间窗口/触发条件/论据链分字段），L1 的映射工作量和信息丢失风险可大幅降低——这是比映射更根本的解决方案 | L1 | 如果你的 Agent prompt 要求它按结构化 JSON 输出假设，台账的"假设原文"字段应该存 Agent 的原始 JSON 还是渲染后的自然语言？ |
| 语义去重方法综述 | 文本相似度方法层级：编辑距离（Levenshtein）、n-gram 重叠（Jaccard）、embedding 相似度（cosine similarity）、MinHash/LSH | L2 去重的第二层（语义层）需要选择具体的技术手段来判断"论据链是否重叠"——embedding 相似度适合捕捉语义接近但措辞不同的重复，MinHash 适合大规模批量去重 | L2 | 为什么 L2 的语义去重不能只用单一阈值（如 cosine > 0.8 自动合并），而必须结合论据链的结构化比对？ |

## 选读

| 材料 | 章节 | 用途 |
|------|------|------|
| [[SV02]] 显著性判定清单 | 全文 | 台账"证据裁决"字段的判定来源——Agent 假设与人工假设共用同一套判定标准，接入后验证走统一管道 |
| Data Provenance 与数据血缘追踪 | 数据溯源的四维度框架（What/When/Who/How）、W3C PROV 模型概览 | 为 L3 的 provenance 四维度设计提供方法论参考——信息源快照、Agent 模型版本、prompt 版本、生成时间戳的追溯粒度决策 |
| 状态机设计模式（State Machine Pattern） | 状态迁移规则、防护条件（Guard）、复合状态与子状态 | L4 讨论 Agent 假设在 RG01 五态状态机中是否需要额外流转规则时的理论基础——如"Agent 假设进入验证中前必须人工复核"就是一个 Guard 条件 |
| 大规模文本去重系统设计 | 两阶段去重架构（精确匹配 + 近似匹配）、SimHash 用于网页去重的实践（Google 早期方案） | L2 两层过滤去重架构的工程参考——字段相等层类比精确匹配，语义相似层类比近似匹配 |
| SHA-256 与内容寻址 | SHA-256 算法原理、Git 内容寻址模型 | Prompt 模板 hash、信息源数据 hash 的计算工具——L3 provenance 的"数据 hash"维度依赖内容寻址保证不可篡改性 |
| Git 版本管理 | `git log`、`git diff`、`git tag` 用于 prompt 模板的版本追踪 | Prompt 模板作为代码管理——L3 的 prompt 版本追溯可复用 Git 的版本号/commit hash 作为版本标识 |

## 查阅型

| 材料 | 用途 |
|------|------|
| 自然语言处理中的语义文本相似度（STS）评测基准与工具集 | 选型时查阅——判断不同语义相似度计算方法（编辑距离/词向量/句向量/大模型 embedding）在 Agent 假设去重场景下的精度和效率差异 |
| 异常检测方法（统计过程控制、IQR 规则、Z-score） | 当 L2 的异常模式监控（产出量突增/方向集中）需要量化阈值时查阅——定义"突增"的统计标准 |
| 多 Agent 编排与任务协调框架 | L2 跨 Agent 去重和 L4 人机假设共用状态机深化的参考——如何在不同 Agent 角色间共享假设登记信息以避免重复 |

## 官方文档

| 文档 | 用途 | 核验状态 |
|------|------|----------|
| JSON Schema 规范（json-schema.org） | L1 映射规范的输入侧优化——定义 Agent 的结构化输出格式（direction/symbol/time_window/trigger_conditions/evidence_chain 字段的类型和约束） | pending |
| OpenAI / Anthropic Structured Outputs 文档 | Agent 生成假设时强制按 JSON Schema 输出，从源头避免自然语言→结构化字段的映射损耗 | pending |
| Git 官方文档（git-scm.com） | Prompt 模板版本管理、信息源快照 hash 计算——L3 provenance 的工程落地工具 | pending |
| scikit-learn / sentence-transformers 文档 | 语义去重第二层（embedding 相似度）的实现工具——生成文本 embedding 并计算 cosine similarity | pending |
| W3C PROV 数据溯源模型规范 | L3 provenance 四维度设计的标准化参考——将 Agent 假设的产生过程建模为 PROV 的 Entity/Activity/Agent 三元组 | pending |
| RG01 台账模板与状态机定义（本课程体系内部） | AI02 所有映射、去重、状态流转以此为准——来自本课程体系的内部规范，非外部链接 | pending |

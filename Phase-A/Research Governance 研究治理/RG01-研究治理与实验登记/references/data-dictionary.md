# 数据字典

> `source_validated_at: pending` — 所有字段单位、口径和可得时间待联网核验。

## 一、假设台账字段（Hypothesis Ledger）

| 字段名（英文） | 中文 | 含义 | 单位/类型 | 可得时间 | 核验状态 |
|---------------|------|------|-----------|----------|----------|
| hypothesis_id | 假设编号 | 唯一标识每条假设，格式 H-XXXX，编号不复用 | 字符串 | 提出假设时 | pending |
| version | 版本号 | 同一假设的修订版本，格式 v1/v2/...，不可覆盖旧版本 | 字符串 | 修改假设时 | pending |
| supersedes | 取代链 | 指向被当前版本取代的旧版本编号，实现不可覆盖的迭代 | 字符串（H-XXXX/vX） | 创建新版本时 | pending |
| raw_hypothesis | 假设原文 | 脑子里最原始的表述，原汁原味不修饰 | 文本 | 提出假设时 | pending |
| source | 来源 | 假设的来源渠道：自己观察/书籍论文/研报/Agent/数据发现 | 枚举 | 提出假设时 | pending |
| family_id | 检验族ID | 预注册的检验族标识，用于确定哪些尝试共享同一次发现机会 | 字符串 | 登记实验前 | pending |
| parent_family_id | 上层检验族ID | 当跨假设择优时，标识上层的选择族，用于计算真实M | 字符串 | 登记实验前 | pending |
| h0 | 原假设H0 | 可回测命题中的原假设，通常是"效应=0"的可证伪陈述 | 数学命题 | 进入验证中前 | pending |
| h1 | 备择假设H1 | 可回测命题中的备择假设，注明单/双尾及事前方向理由 | 数学命题 | 进入验证中前 | pending |
| test_object | 检验对象 | 被检验的具体收益序列/指标，如"触发日次日超额收益序列" | 字符串 | 进入验证中前 | pending |
| criterion | 判据 | 判定标准，固定为 SV02《显著性判定清单》五关 | 枚举（SV02五关） | 进入验证中前 | pending |
| linked_experiments | 关联实验 | 指向实验登记表中与该假设关联的 EXP 编号列表 | 字符串数组 | 每次回测后 | pending |
| attempt_count_m | 尝试数M | 按预注册family可检验尝试的完整计数，用于SV02多重检验校正 | 整数>=1 | SV02检验前 | pending |
| result_summary_sharpe | 结果摘要-夏普 | 最优组/代表组的夏普比率 | 数值 | 回测完成时 | pending |
| result_summary_annual_return | 结果摘要-年化 | 年化收益率 | 百分比 | 回测完成时 | pending |
| result_summary_max_drawdown | 结果摘要-最大回撤 | 最大回撤幅度 | 百分比 | 回测完成时 | pending |
| result_summary_sample_n | 结果摘要-样本量 | 有效样本数 | 整数 | 回测完成时 | pending |
| result_summary_period | 结果摘要-区间 | 回测时间区间，格式 YYYY-MM 至 YYYY-MM | 日期区间 | 回测完成时 | pending |
| evidence_verdict | 证据裁决 | 粘贴SV02限定判定块：supported/not_supported/inconclusive/design_failed + 五关各关结果 | 结构化文本 | SV02判定后 | pending |
| status | 状态 | 假设生命周期状态：待验证/验证中/通过/否决/退役 | 枚举 | 全程维护 | pending |
| cause_of_death | 死因 | 否决/退役时必填：第几关挂的、为什么挂；退役则写曾通过为何失效 | 文本 | 状态变为否决/退役时 | pending |
| next_step | 下一步 | 当前状态下的后续行动，inconclusive/design_failed时不自动否决 | 文本 | 全程维护 | pending |
| first_registered_at | 首次登记日期 | 假设首次录入台账的日期 | 日期 | 创建记录时 | pending |
| last_updated_at | 最后更新日期 | 记录最后一次修改的日期 | 日期 | 每次修改时 | pending |

## 二、实验登记表字段（Experiment Registry）

| 字段名（英文） | 中文 | 含义 | 单位/类型 | 可得时间 | 核验状态 |
|---------------|------|------|-----------|----------|----------|
| experiment_id | 登记号 | 唯一标识每次回测/调参/检验，格式 EXP-XXXX，永不修改删除 | 字符串 | 运行前 | pending |
| linked_hypothesis_id | 关联假设编号 | 指向台账中对应的假设 H-XXXX | 字符串 | 运行前 | pending |
| hypothesis_version | 假设版本 | 关联假设的版本号 vX | 字符串 | 运行前 | pending |
| family_id | 检验族ID | 标识本次实验所属的预注册检验族，与台账对齐 | 字符串 | 运行前 | pending |
| parent_family_id | 上层检验族ID | 跨假设择优时的上层family，与台账对齐 | 字符串 | 运行前 | pending |
| attempt_type | 尝试类型 | planned_test/exploratory_test/robustness/execution_error，决定是否计入M | 枚举 | 运行前 | pending |
| timestamp | 时间戳 | 实验运行的日期时间 | datetime | 运行时 | pending |
| git_commit_hash | 代码版本 | 运行代码对应的 git commit hash，必须跑前已commit | 字符串（40位hex） | 运行前 | pending |
| working_tree_status | 工作树状态 | clean 或 dirty；dirty时需附diff/content_hash | 枚举 | 运行前 | pending |
| diff_or_content_hash | 脏代码hash | 工作树非clean时，保存diff或实际运行内容的hash | 字符串 | 运行前（dirty时） | pending |
| environment_lock_hash | 环境锁hash | 运行环境（依赖版本等）的锁定hash | 字符串 | 运行前 | pending |
| random_seed | 随机种子 | 伪随机数生成器的种子值，用于复现随机性结果 | 整数 | 运行前 | pending |
| data_snapshot_id | 数据快照标识 | 数据版本号/快照日期/数据文件hash，能唯一切回当时数据 | 字符串 | 运行前 | pending |
| params_file | 参数集文件 | 参数配置文件路径，如 params_exp_XXXX.yaml | 文件路径 | 运行前 | pending |
| params_summary | 关键参数摘要 | 均线周期/阈值/持有期/止损/股票池/回测区间等核心参数摘要 | 文本 | 运行前 | pending |
| backtest_period | 回测区间 | 回测的起止时间范围 | 日期区间 | 运行前 | pending |
| in_sample_period | 样本内区间 | 参数优化/模型训练的样本内时间段 | 日期区间 | 运行前 | pending |
| out_sample_period | 样本外区间 | 独立验证的样本外时间段 | 日期区间 | 运行前 | pending |
| result_sharpe | 夏普比率 | 策略夏普比率 | 数值 | 回测完成时 | pending |
| result_annual_return | 年化收益率 | 年化收益率 | 百分比 | 回测完成时 | pending |
| result_max_drawdown | 最大回撤 | 最大回撤幅度 | 百分比 | 回测完成时 | pending |
| result_sample_n | 样本量 | 有效样本数 | 整数 | 回测完成时 | pending |
| result_win_rate | 胜率 | 交易胜率 | 百分比 | 回测完成时 | pending |
| output_path | 输出工件路径 | 回测输出文件路径 | 文件路径 | 回测完成时 | pending |
| output_content_hash | 输出hash | 回测输出内容的hash，用于验证复算一致性 | 字符串 | 回测完成时 | pending |
| evidence_verdict | 证据裁决 | supported/not_supported/inconclusive/design_failed，若走了SV02附p值及校正后p值 | 枚举+数值 | SV02判定后 | pending |
| p_value | p值 | 原始检验p值，记录来自SV02的输出 | 数值(0~1) | SV02判定后 | pending |
| corrected_p_value | 校正后p值 | 经多重检验校正后的p值，基于M计算 | 数值(0~1) | SV02判定后 | pending |
| failed_gate | 挂在哪一关 | 若证据裁决非supported，记录SV02五关中哪一关未通过 | 整数(1~5) | SV02判定后 | pending |
| proceed_decision | 往下走 | 是否将该组结果送往SV02完整推断或进入下游 | 布尔 | 运行后 | pending |
| notes | 备注 | 补充说明 | 文本 | 任意时刻 | pending |

## 三、复核清单字段（Review Checklist）

| 字段名（英文） | 中文 | 含义 | 单位/类型 | 可得时间 | 核验状态 |
|---------------|------|------|-----------|----------|----------|
| review_date | 复核日期 | 执行复核的日期 | 日期 | 复核时 | pending |
| reviewer | 复核人/角色 | 执行复核的人员或角色标识 | 字符串 | 复核时 | pending |
| review_conclusion | RG01结论 | 合格/条件合格/不合格，反映治理留痕完整度 | 枚举 | 复核完成时 | pending |
| major_gaps | 主要缺口 | 治理留痕中的缺失项列表 | 文本数组 | 复核时 | pending |
| required_evidence | 必须补齐的证据 | 达到合格所需补充的证据项 | 文本数组 | 复核时 | pending |
| allow_to_sv02 | 是否允许进入SV02 | 是/否/条件允许 | 枚举 | 复核完成时 | pending |
| allow_to_ic01 | 是否允许进入IC01 | 是/否 | 枚举 | 复核完成时 | pending |
| next_review_date | 下次复核日期 | 条件合格时的下次复核截止日 | 日期 | 复核完成时 | pending |
| redline_violations | 红线违规 | 触发直接不合格的红线项：无H0H1/只登记最优组/缺复算要素/未标pending/绕过SV02/删否决记录 | 枚举数组 | 复核时 | pending |

## 四、常见口径差异

| 口径差异项 | 差异描述 | 建议统一方式 | 核验状态 |
|-----------|----------|-------------|----------|
| 夏普比率计算口径 | 不同实验/数据源可能采用不同无风险利率、不同年化因子（sqrt(252) vs sqrt(250) vs sqrt(240)） | 全体系统一用 sqrt(252)，无风险利率在台账中显式记录 | pending |
| 最大回撤定义 | 是否包含盘中回撤、是否包含未平仓持仓的浮亏、是否将再投资分红纳入NAV | 统一为"日频收盘净值，含分红再投资，盘中回撤单独注记" | pending |
| 回撤区间样本内外划分 | 各实验可能用不同切分规则：固定比例（70/30）、滚动窗口、或自定义日期 | 在登记表 backtest_period / in_sample_period / out_sample_period 三个字段显式记录切分方式 | pending |
| 尝试数M的统计口径 | 不同 family_id 定义下M的含义不同：单假设内的尝试 vs 跨假设择优的上层family；机械数全部行 vs 按SV02 family规则计数 | M不机械等于登记表行数，由预注册family和attempt_type共同决定，依赖结构需显式记录 | pending |
| 证据裁决的判定一致性 | "通过"依赖SV02五关全部通过，但不同假设的判定严格程度（如单尾vs双尾、alpha水平）可能不同 | 判定标准在台账"判据"字段显式记录，配合SV02判定块中的各关详细结果 | pending |
| Agent假设与人工假设的来源标注 | Agent产生的假设可能与人工假设混合在同一台账，来源字段的枚举值可能被误填 | Agent假设用 H-A-XXXX 编号前缀，source字段标注 Agent + model_id；人工假设用 H-XXXX | pending |
| 代码版本的"可复算"标准 | 有些实验用已push的commit，有些用本地未push的commit，有些用dirty代码+diff | dirty代码实验不能声称"可复算"；统一要求 clean commit 或附完整 diff/content_hash | pending |

## 五、已知数据陷阱

| 陷阱 | 影响 | 规避方式 | 核验状态 |
|------|------|---------|----------|
| 夏普比率含/不含无风险利率混用 | 同一台账中不同假设的夏普不可直接比较；M计算时若跨假设比较会误判优劣 | 台账 result_summary_sharpe 显式注记是否扣除无风险利率及利率值 | pending |
| family_id 定义过宽或过窄 | 过宽→M膨胀→校正过度→真信号被拒；过窄→M低估→校正不足→假信号过关 | family_id 在实验前预注册，写清"哪些尝试共享同一次发现机会"；依赖结构和层次在台账中记录 | pending |
| attempt_type 被错误标记 | execution_error 被标为 exploratory_test → M被高估；planned_test 被标为 exploratory_test → M被低估 | attempt_type 在运行前确定，不在结果出来后反填；execution_error 留档但不在M中计数 | pending |
| 证据裁决直接覆盖旧值 | 丢失历史判定链，无法追溯"第一次判定是 inconclusive，补数据后变成 supported"的过程 | 每次SV02判定追加新裁决块而不覆盖旧块；台账版本号递增，supersedes链完整 | pending |
| supersedes 链断裂 | 直接编辑旧假设内容，旧失败信息被覆盖，失去"快速否决"功能 | 修改必须创建新版本（v2），supersedes 指向旧版本；旧记录永久保留 | pending |
| 用未commit的脏代码跑回测 | 无法复算——即使diff保存了，也可能遗漏环境变量/未保存的修改片段 | 跑前 git commit + 记录 commit hash；脏代码实验标注 not_reproducible | pending |
| 数据快照未锁定 | 回测使用"最新数据"，数据源更新后结果不可复现 | 每次回测记录数据快照标识（数据版本号/日期/hash），机制由 DE 系提供 | pending |
| 事后补记"我试了几组" | M 来自记忆而非登记表，系统性低估失败尝试 | 不登记就不算数——每次运行都实时登记，不看结果好不好 | pending |
| 被否决假设删除不留死因 | 三个月后重复提出同一假设，浪费一周重验 | 否决/退役行永不删除，死因必填；台账可作为可搜索数据库查重 | pending |
| RG01与SV02边界模糊 | 在RG01台账中自行做统计判定（如"p<0.05所以通过"），绕过SV02五关 | 台账 evidence_verdict 字段只粘贴 SV02 判定块；RG01 不自行做检验 | pending |

## 六、provenance 元字段（所有记录共用）

| 字段名（英文） | 中文 | 含义 | 核验状态 |
|---------------|------|------|----------|
| source_url_or_citation | 来源URL/引用 | 数据或知识的原始来源链接或文献引用 | pending |
| published_at | 发布日期 | 来源的原始发布日期 | pending |
| retrieved_at | 获取日期 | 实际获取该数据的日期 | pending |
| raw_snapshot_id | 原始快照ID | 数据快照的唯一标识hash | pending |
| content_hash | 内容hash | 数据内容的完整性校验hash | pending |
| model_provider | 模型供应商 | 如使用AI模型，记录供应商名称 | pending |
| model_id | 模型ID | 使用模型的版本标识 | pending |
| prompt_version | prompt版本 | prompt模板的版本号 | pending |
| output_version | 输出版本 | 模型输出的版本号 | pending |
| human_reviewer | 人工审查者 | 人工审查该记录的人员标识 | pending |
| review_decision | 审查决定 | 人工审查的结论（approved/rejected/pending） | pending |

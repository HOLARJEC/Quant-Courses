---
status: draft
tier: phaseB
course: SV03
title: Walk-Forward 与稳健性
type: syllabus
source_validated_at: pending / 待联网核验
---

# SV03 Walk-Forward 与稳健性 · Syllabus

## 1. 课程编号与名称

**SV03 · Walk-Forward、交叉验证与稳健性**（Walk-Forward, Cross-Validation & Robustness）

## 2. 一句话定位

把“一次性样本内外切分”升级为**滚动、时序正确、可复审的稳健性验证流程**，直面市场非平稳、参数漂移和结构变化，回答“这个 edge 离开最初样本后还能不能活”。

## 3. 前置 / 后续

- **前置：** [[SV01]] 回测框架和一次性样本内外切分、[[SV02]] 显著性和多重检验、[[DE02]] PIT 数据资产、[[RG01]] 实验登记。
- **并行：** [[ML01]] 模型风险和时序验证、[[TCA01]] 成本后可交易性、[[SV04]] 事件研究稳健性。
- **后续：** [[SD02]]/[[SD03]]/[[SD04]] 策略上线前稳健性体检、[[SV05]] 绩效归因与暴露诊断、[[IC01]] 投委会式策略评审。

## 4. 为什么这门课存在

SV01 的一次性样本内/外切分只回答“这一次切分是否站得住”。真实研究更难：市场状态会变，数据口径会变，参与者会学习，参数也可能只在一段时间里有效。一次样本外好看，可能只是切到了顺风期；一次样本外难看，也可能只是暂时遇到不适配状态。

SV03 用 walk-forward 把研究者放进更接近实盘的处境：只用过去训练或选参，向前验证一小段，再滚动到下一段。它不负责发明新 alpha，而是负责把“看上去有效的 alpha”压成三类判断：稳定可推进、条件性可推进、证据不足应停止。

## 5. 学完能得到什么能力

- 设计 rolling、anchored、expanding 三类 walk-forward 折，并解释训练窗、验证窗、重估频率和泄漏风险。
- 解释为什么金融时间序列不能随机 K-fold；能画出 purged/embargo 验证的直觉边界，所有外部定义保持 `pending / 待联网核验`。
- 用逐折收益、胜率、回撤、换手、成本后收益和 SV02 显著性结果做稳定性判读。
- 区分“稳健高原”和“漂移孤峰”：最优参数是否只是某一折或某一市场状态的偶然。
- 识别非平稳、结构变化和 edge decay 的迹象，输出 `Pass / Conditional Pass / Reject` 的上线前证据。

## 6. 核心问题

1. 一次样本外好看，是 edge 稳定，还是刚好切到顺风期？
2. 金融数据能不能像普通表格数据一样随机 K-fold？如果不能，信息从哪里泄漏？
3. 参数每折都变，是策略适应市场，还是研究者在追噪声？
4. 多数折小赚、少数折大亏，应该判稳健还是危险？
5. A 股某类事件或因子在不同市场阶段表现不一致时，应该重估、限用，还是停止？

## 7. Lessons

| 编号 | 标题 | 目标 |
|---|---|---|
| L1 | Walk-Forward 折设计与时间边界 | 把研究问题拆成时序正确的训练/验证折 |
| L2 | Purged/Embargo 与泄漏防线 | 理解随机切分、标签重叠和邻近样本造成的虚假稳定 |
| L3 | 稳健性判读、参数漂移与放行裁决 | 把多折结果转成可审查的上线前结论 |

## 8. 实操内容

- 为一个 A 股教学占位策略设计 rolling、anchored、expanding 三套折表。
- 写出一个随机 K-fold 泄漏诊断 memo，并改成时序正确验证方案。
- 用逐折占位数据计算折级收益、回撤、命中率、参数漂移、成本后收益和 SV02 摘录。
- 按 `review-checklist.md` 给出 `Pass / Conditional Pass / Reject`，并说明重估周期、禁用条件和待联网核验事项。

## 9. 产出物

| 产出物 | 用途 | 合格标准 |
|---|---|---|
| `fold-design-table` | 定义训练窗、验证窗、重估点和禁用边界 | 每折只用过去训练，验证窗互不偷看，gap/purge/embargo 风险写清 |
| `leakage-diagnosis-memo` | 解释随机切分或错误时序切分为何失真 | 至少指出未来信息、标签重叠、参数后验选择三类风险 |
| `walk-forward-report` | 给 SD/IC 课程的稳健性证据 | 包含逐折结果、SV02 摘录、参数稳定性、成本后判断和裁决 |
| `review-checklist.md` 过检记录 | 上线前稳健性准入 | 明确 `Pass / Conditional Pass / Reject`、限制、复审周期和待核验事实 |

## 10. 考核标准

- 能把 walk-forward 写成“过去训练 -> 未来验证 -> 记录折级证据 -> 滚动前推”的工作流，而不是把全样本参数套到每一折。
- 能解释三种窗口：
  - rolling：固定长度训练窗，适合担心旧市场状态失效的场景。
  - anchored：固定起点并滚动终点，适合想保留初始基准样本的场景。
  - expanding：训练样本逐步扩展，适合认为长期数据仍有信息的场景。
- 能使用基础折级公式，不夸大统计精度：

```text
fold_return_i = product(1 + daily_return_t in test_i) - 1
fold_sharpe_i = mean(test_return_i) / std(test_return_i) * sqrt(periods_per_year)
stability_rate = count(folds passing minimum bar) / total_folds
parameter_drift = max(best_param_i) - min(best_param_i)
```

- 能说明折数越多不一定越好：折太短会让噪声变大，折太多会增加选择空间和多重检验压力。
- 能拒绝“全样本最优参数在每个验证窗都有效”的后验叙事。

## 11. 推荐资源

| 类型 | 材料 | 用途 |
|---|---|---|
| 必读 | [[SV01]] 回测方法与绩效分析 | 回测接口、样本内外切分、成本口径 |
| 必读 | [[SV02]] 统计检验与显著性 | 折级显著性、多重检验、效应量 |
| 必读 | [[DE02]] 数据资产治理 | PIT 数据、幸存者偏差、成分股历史 |
| 必读 | 本课 `references/` | walk-forward、purged/embargo、非平稳和问题集骨架 |
| 方法 | walk-forward、time-series CV、purged/embargo、结构突变相关论文/教材/工具文档 | 全部引用、定义和工具行为均为 `pending / 待联网核验` |

## 12. 暂缓范围

- 单次显著性检验、bootstrap、多重检验、power analysis -> [[SV02]]。
- 回测搭建、摩擦成本建模、一次性样本内外切分 -> [[SV01]]/[[TCA01]]。
- 绩效归因、暴露诊断、行业/风格解释 -> [[SV05]]。
- 数据治理、成分股历史、复权、停牌和交易日历 -> [[DE02]]。
- 在线学习、自适应再训练和模型服务工程 -> ML/AI 长期进阶课。

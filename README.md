# 量化投资课程体系

> **⚠️ 重要声明**
>
> 本课程为**教育目的**编写。所有策略、参数、仓位计算、回测结果均为教学示例，**不构成投资建议**。实盘交易风险自担。
>
> 课程中大量内容标记为 `pending / 待联网核验`（A 股交易规则、券商 API 行为、数据源字段、税率法规等），这些为教学假设，未经官方来源核实，**不构成事实陈述或操作依据**。
>
> 课程涉及合规、税务内容仅提供框架认知，不构成法律或税务建议。详见 [`LICENSE`](../LICENSE)。
>
> 课表见 [`CALENDAR.md`](CALENDAR.md)，质量标准见 [`可读性/`](可读性/)。

---

## 总览

| 阶段 | 课程数 | 节数 | 质量 | 定位 |
|------|--------|------|------|------|
| Phase A | 22 | 92 | A（语言标准化 + 五件套齐，外部来源 pending） | 跑通窄 alpha 闭环 |
| Phase B | 26 | 95 | A（语言标准化 + 五件套齐，外部来源 pending） | alpha 工业化、组合化、治理化 |
| Phase C | 11 | 0 | 占位 | 长期进阶方向 |

**总计：59 门 / 187 节**

---

## Phase A：跑通窄 alpha 闭环（22 门 / 92 节）

### 工具与环境
| TS01 | [环境与依赖](<Phase-A/Toolchain & Setup 工具与环境/TS01-环境与依赖/syllabus.md>) | 3 节 |
| TS02 | [研究工作流](<Phase-A/Toolchain & Setup 工具与环境/TS02-研究工作流/syllabus.md>) | 2 节 |

### 交易实训
| TR01 | [最小闭环](<Phase-A/Trading Practice 交易实训/TR01-最小闭环/syllabus.md>) | 2 节 |
| TR02 | [模拟交易实训](<Phase-A/Trading Practice 交易实训/TR02-模拟交易实训/syllabus.md>) | 4 节 |

### 量化地基
| QF01 | [金融市场基础](<Phase-A/Quant Foundations 量化地基/QF01-金融市场基础/syllabus.md>) | 6 节 |
| QF02 | [执行现实](<Phase-A/Quant Foundations 量化地基/QF02-执行现实/syllabus.md>) | 5 节 |

### 风险管理
| RM01 | [风险数学与资金曲线](<Phase-A/Risk Management 风险管理/RM01-风险数学与资金曲线/syllabus.md>) | 3 节 |
| RM02 | [仓位止损与资金管理](<Phase-A/Risk Management 风险管理/RM02-仓位止损与资金管理/syllabus.md>) | 5 节 |

### 数据工程
| DE01 | [数据获取与行情可视化](<Phase-A/Data Engineering 数据工程/DE01-数据获取与行情可视化/syllabus.md>) | 4 节 |
| DE02 | [数据资产治理](<Phase-A/Data Engineering 数据工程/DE02-数据资产治理/syllabus.md>) | 4 节 |

### 策略验证
| SV01 | [回测方法与绩效分析](<Phase-A/Strategy Validation 策略验证/SV01-回测方法与绩效分析/syllabus.md>) | 6 节 |
| SV02 | [统计检验与显著性](<Phase-A/Strategy Validation 策略验证/SV02-统计检验与显著性/syllabus.md>) | 6 节 |
| SV04 | [事件研究法](<Phase-A/Strategy Validation 策略验证/SV04-事件研究法/syllabus.md>) | 4 节 |

### 基本面与事件研究
| QM02 | [供应链映射与价格传导](<Phase-A/Quantamental Research 基本面与事件研究/QM02-供应链映射与价格传导-lite/syllabus.md>) | 3 节 |
| QM03 | [公司研究与估值](<Phase-A/Quantamental Research 基本面与事件研究/QM03-公司研究与估值-lite/syllabus.md>) | 4 节 |

### 策略构建
| SD01 | [策略实验课](<Phase-A/Strategy Design 策略构建/SD01-策略实验课/syllabus.md>) | 6 节 |
| SD02 | [截面多因子](<Phase-A/Strategy Design 策略构建/SD02-截面多因子/syllabus.md>) | 5 节 |

### 实盘工程
| EX01 | [券商 API 与订单状态机](<Phase-A/Execution Engineering 实盘工程/EX01-券商API与订单状态机/syllabus.md>) | 4 节 |
| EX02 | [日内执行与做T验证](<Phase-A/Execution Engineering 实盘工程/EX02-日内执行与做T验证-lite/syllabus.md>) | 3 节 |

### 研究治理
| RG01 | [研究治理与实验登记](<Phase-A/Research Governance 研究治理/RG01-研究治理与实验登记/syllabus.md>) | 3 节 |
| RG02 | [AI 归因实验](<Phase-A/Research Governance 研究治理/RG02-AI归因实验/syllabus.md>) | 4 节 |

### AI 投研
| AI01 | [AI Agent 投研实验](<Phase-A/AI Agent Investing AI投研/AI01-AI-Agent投研实验/syllabus.md>) | 6 节 |

---

## Phase B：alpha 工业化、组合化、治理化（26 门 / 95 节）

### 基本面 alpha 主线
| QM01 | [财报解读与收入质量](<Phase-B/Quantamental Research 基本面与事件研究/QM01-财报解读与收入质量/syllabus.md>) | 4 节 |
| QM02 | [供应链映射与价格传导](<Phase-B/Quantamental Research 基本面与事件研究/QM02-供应链映射与价格传导/syllabus.md>) | 4 节 |
| QM03 | [预期差与市场反应](<Phase-B/Quantamental Research 基本面与事件研究/QM03-预期差与市场反应/syllabus.md>) | 4 节 |

### 数据工程
| DE03 | [基本面与财务数据](<Phase-B/Data Engineering 数据工程/DE03-基本面与财务数据/syllabus.md>) | 3 节 |
| DE04 | [事件日历与公告](<Phase-B/Data Engineering 数据工程/DE04-事件日历与公告/syllabus.md>) | 3 节 |

### 策略验证
| SV04 | [事件研究法](<Phase-B/Strategy Validation 策略验证/SV04-事件研究法/syllabus.md>) | 3 节 |
| SV03 | [Walk-Forward 与稳健性](<Phase-B/Strategy Validation 策略验证/SV03-WalkForward与稳健性/syllabus.md>) | 3 节 |
| SV05 | [绩效归因与暴露诊断](<Phase-B/Strategy Validation 策略验证/SV05-绩效归因与暴露诊断/syllabus.md>) | 4 节 |

### 策略构建
| SD04 | [事件驱动策略](<Phase-B/Strategy Design 策略构建/SD04-事件驱动策略/syllabus.md>) | 3 节 |
| SD03 | [组合构建与优化](<Phase-B/Strategy Design 策略构建/SD03-组合构建与优化/syllabus.md>) | 4 节 |

### 量化地基
| QF04 | [交易底层逻辑与市场微观结构直觉](<Phase-B/Quant Foundations 量化地基/QF04-交易底层逻辑与市场微观结构直觉/syllabus.md>) | 4 节 |

### 量化数学
| ML01 | [实用机器学习与模型风险](<Phase-B/Quant Math 量化数学/ML01-实用机器学习与模型风险/syllabus.md>) | 3 节 |
| MQ01 | [交易概率与统计直觉](<Phase-B/Quant Math 量化数学/MQ01-交易概率与统计直觉/syllabus.md>) | 5 节 |
| MQ02 | [量化建模数学](<Phase-B/Quant Math 量化数学/MQ02-量化建模数学/syllabus.md>) | 5 节 |

### 风险管理
| RM03 | [组合风险与集中度](<Phase-B/Risk Management 风险管理/RM03-组合风险与集中度/syllabus.md>) | 5 节 |
| RM04 | [压力测试与尾部风险](<Phase-B/Risk Management 风险管理/RM04-压力测试与尾部风险/syllabus.md>) | 3 节 |
| RM05 | [流动性容量与执行风险](<Phase-B/Risk Management 风险管理/RM05-流动性容量与执行风险/syllabus.md>) | 3 节 |

### 实盘工程
| TCA01 | [交易成本分析](<Phase-B/Execution Engineering 实盘工程/TCA01-交易成本分析/syllabus.md>) | 3 节 |
| EX02 | [对账监控与故障恢复](<Phase-B/Execution Engineering 实盘工程/EX02-对账监控与故障恢复/syllabus.md>) | 4 节 |
| EX03 | [实盘风控熔断系统](<Phase-B/Execution Engineering 实盘工程/EX03-实盘风控熔断系统/syllabus.md>) | 4 节 |

### 研究治理
| IC01 | [投资委员会与策略评审](<Phase-B/Research Governance 研究治理/IC01-投资委员会与策略评审/syllabus.md>) | 3 节 |
| RG02 | [合规税务与数据边界](<Phase-B/Research Governance 研究治理/RG02-合规税务与数据边界/syllabus.md>) | 3 节 |

### 交易实训
| CAP01 | [完整策略档案包](<Phase-B/Trading Practice 交易实训/CAP01-完整策略档案包/syllabus.md>) | 3 节 |
| TR03 | [实盘灰度上线](<Phase-B/Trading Practice 交易实训/TR03-实盘灰度上线/syllabus.md>) | 4 节 |
| TR04 | [初级交易员面试训练](<Phase-B/Trading Practice 交易实训/TR04-初级交易员面试训练/syllabus.md>) | 4 节 |

### AI 投研
| AI02 | [Agent 假设台账接入](<Phase-B/AI Agent Investing AI投研/AI02-Agent假设台账接入/syllabus.md>) | 4 节 |

---

## Phase C：长期进阶（11 门 / 0 节）

远期占位，不进入主线。含衍生品（DV01-04）、高级数学（MQ03）、市场微观结构（QF03）、多 Agent 编排（AI03-05）、配对协整（SD05）、宏观传导（RG03）。

---

## 从哪里开始

1. 打开 [`CALENDAR.md`](CALENDAR.md)，从 Day 1 开始
2. 按当天课表打开对应 `syllabus.md` → `lessons/`
3. 每节完成验收后对照 `review-checklist.md` 自检
4. Phase A 收口后持续跑 TR02 模拟盘攒证据

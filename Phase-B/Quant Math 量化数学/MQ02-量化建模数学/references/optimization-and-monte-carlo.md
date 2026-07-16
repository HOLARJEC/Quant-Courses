# Optimization and Monte Carlo Skeleton

> R2 skeleton。服务 MQ02 的优化与稳健性模块；不声称任何 API 或教材已核验。

## 1. Optimization Boundary

| topic | include | exclude | downstream | source_validated_at |
|---|---|---|---|---|
| Mean-variance | 输入、输出、约束、失稳点 | 完整组合课实现 | SD03 / RM03 | pending |
| Risk budget | 风险贡献直觉、权重约束 | 复杂风险平价推导 | RM03 | pending |
| Regularization | 约束/惩罚如何降低不稳定 | 模型库细节 | SD02 / ML01 | pending |

## 2. Monte Carlo Boundary

| topic | include | exclude | downstream | source_validated_at |
|---|---|---|---|---|
| Path simulation | seed、分布假设、路径统计 | 高级随机过程 | RM01 / SV03 | pending |
| Bootstrap | 重采样、置信区间直觉 | 正式显著性流程 | SV02 | pending |
| Stress inputs | 参数扰动、敏感性 | 压力测试全课 | RM04 | pending |

## 3. Problem Skeleton

1. 同一组预期收益，协方差轻微扰动后，记录优化权重变化。
2. 加入单资产权重上限，比较约束前后的集中度。
3. 对同一收益序列做普通 bootstrap 与 block bootstrap，说明保留的时间结构差异。
4. Monte Carlo 模拟前写出假设卡：分布、相关性、样本长度、seed、失败条件。

## 4. Notebook Acceptance

- 输入、约束、目标函数必须在 notebook 顶部显式列出。
- 输出不只给最优权重，还要给敏感性和失败案例。
- 所有 API 文档引用保持 `source_validated_at: pending`。

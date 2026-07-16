---
course: SV02
artifact: notebooks-roadmap
status: roadmap
source_validated_at: pending
---

# SV02 Notebook Roadmap

> 这里不创建 `.ipynb` 文件。本 README 只定义未来 notebook 的学习路径。所有 `scipy`、`statsmodels`、公式、外部论文事实、样本日期、证券代码和数据可得性均为 `pending / 待联网核验`。

## 目标

未来 notebook 应复现一份《显著性体检报告》，训练学习者把“看起来有效”翻译成 H0/H1、p 值、CI、power、多重检验、稳健性和经济解释。

## 建议文件

| 顺序 | Notebook 名称 | 目的 | 对应 SV02 五关 |
|---:|---|---|---|
| 1 | `01-hypothesis-test-and-ci.ipynb` | 对收益序列做 t 检验、CI、p 值解释 | 第②关 |
| 2 | `02-robust-se-and-bootstrap.ipynb` | 对比普通 SE、HC/HAC、bootstrap CI | 第②关 |
| 3 | `03-power-and-sample-size.ipynb` | 计算 power、最小可检出效应和样本量 | 第①关 |
| 4 | `04-multiple-testing-verdict.ipynb` | Bonferroni/Holm/BH-FDR 校正并输出判定 | 第③关 |
| 5 | `05-full-significance-check.ipynb` | 串起五关生成体检报告 | 第①至⑤关 |

## 输入契约

- 来自 SV01 的策略日收益、基准日收益、交易记录。
- 可选输入：因子 IC 序列或事件 CAR 序列。
- 每个输入必须记录样本区间、样本量、生成代码版本和是否参与过调参。

## 验收标准

- 每个检验都写清 H0/H1、单尾/双尾理由、alpha。
- 每个 p 值都配一句“它不表示什么”。
- 多重检验必须诚实记录 M，包括隐形尝试。
- power 不足时必须输出“检验不了”，不得输出“有效/无效”。
- 最终报告必须给出通过、黄灯或否决，以及死因。

## 解释边界

统计显著不是可交易；统计不显著也不是证明无效。SV02 notebook 的目标是给下游一个诚实裁决，而不是把每个假设救成信号。

# SV01 Bias And Overfit Skeleton

> R2 skeleton only. Treat all external method claims as `source_validated_at: pending`.

## Bias Map

| bias / risk | where it appears | minimum defense | related_lessons | source_validated_at |
|---|---|---|---|---|
| look-ahead bias | signal timing, shifted features, same-bar execution, full-sample statistics | record information timestamp and enforce one-bar or next-tradable execution assumptions | L2, L5 | pending |
| survivorship bias | current constituents or still-listed stocks only | require point-in-time universe notes and delisted/security-status caveats | L5 | pending |
| overfitting | parameter grid search, repeated strategy variants | compare IS/OOS, inspect parameter plateau vs isolated peak, record trial count | L4, L5 | pending |
| data snooping | selecting best result after many attempts | route p-values and claims to SV02 multiple-testing checks | L4, L5 | pending |
| cost blindness | zero-cost equity curve used for decision | rerun commission/slippage/tax sensitivity before simulation approval | L6 | pending |
| liquidity/capacity illusion | assuming unlimited fill at close or mid price | require turnover, volume, and fill-assumption caveats | L6 | pending |

## Reference Entries

### Backtest bias taxonomy

| field | value |
|---|---|
| title | Backtesting bias and model-validation reading pack |
| source_type | book / paper / article |
| url_or_citation | 待联网核验 |
| why_read | Give SV01 a common vocabulary for false confidence in historical simulations. |
| related_lessons | L4, L5, L6 |
| required_scope | Look-ahead, survivorship, optimization, data snooping, cost and liquidity assumptions. |
| after_reading | Annotate a backtest report with every bias that could inflate the result. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Exact references and recommended definitions need external validation. |

### Walk-forward bridge

| field | value |
|---|---|
| title | Walk-forward validation as SV01-to-SV03 bridge |
| source_type | internal / method |
| url_or_citation | `SV03` syllabus; external references 待联网核验 |
| why_read | Keep SV01 from overpromising: one IS/OOS split is a first screen, not final robustness. |
| related_lessons | L4 |
| required_scope | Rolling, anchored, and expanding windows at concept level only. |
| after_reading | Explain when a strategy needs SV03 before it can enter gray-box/live validation. |
| enters_assessment | no |
| source_validated_at | pending |
| known_uncertainties | Exact window design and purged/embargo CV rules belong to SV03 and need validation. |

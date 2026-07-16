# SV03 Bias And Overfit Reading Notes

> Draft reference notes. External method details require validation and remain `pending / 待联网核验`.

## Risk Map

| risk | SV03-specific form | minimum defense | source_validated_at |
|---|---|---|---|
| random CV leakage | shuffled folds let future regimes inform past decisions | use time-ordered folds or validated purged/embargo design | pending |
| label overlap leakage | overlapping holding periods share information across train/test | purge overlapping labels and document embargo | pending |
| repeated-fold overfitting | choosing windows after seeing fold results | pre-register window scheme and count design changes | pending |
| parameter drift | best parameters move wildly across folds | require parameter-stability plots and plateau checks | pending |
| regime dependence | edge exists only in one market regime | segment fold results and state regime caveat | pending |
| multiple comparisons | many folds, windows, and variants inflate confidence | hand off p-values/trials to SV02 multiple-testing logic | pending |

## Reference Entry

| field | value |
|---|---|
| title | Financial time-series validation bias reading pack |
| source_type | paper / book / article |
| url_or_citation | 待联网核验 |
| why_read | Make SV03 a robustness workflow rather than another way to optimize until results look good. |
| related_lessons | syllabus sections 5-7 |
| required_scope | Leakage, non-stationarity, walk-forward overfitting, parameter instability. |
| after_reading | Write a walk-forward report that separates stable evidence from fold-mined luck. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Exact canonical references and recommended checks need validation. |

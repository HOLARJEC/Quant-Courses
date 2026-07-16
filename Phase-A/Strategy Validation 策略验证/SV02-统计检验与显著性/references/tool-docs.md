# SV02 Tool Docs Skeleton

> API facts are pending validation. Verify against installed package versions before teaching exact signatures.

## Reference Entries

### scipy.stats

| field | value |
|---|---|
| title | SciPy statistics documentation |
| source_type | docs |
| url_or_citation | 待联网核验 |
| why_read | Anchor t-tests, bootstrap, permutation tests, correlation tests, and confidence intervals. |
| related_lessons | L1, L2, L3, L6 |
| required_scope | `ttest_1samp`, paired/independent t-tests, `bootstrap`, permutation tests, Pearson/Spearman correlation. |
| after_reading | Build a minimal wrapper that returns statistic, p-value, CI where available, and caveats. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Function names, keyword defaults, return objects, alternative-hypothesis support. |

### statsmodels regression and robust covariance

| field | value |
|---|---|
| title | statsmodels OLS and covariance documentation |
| source_type | docs |
| url_or_citation | 待联网核验 |
| why_read | Support alpha/beta regression, robust standard errors, HAC/Newey-West style correction. |
| related_lessons | L2, L6; consumed by SV04 and SV05 |
| required_scope | OLS setup, constants, fit results, robust covariance options, diagnostics. |
| after_reading | Compare ordinary, heteroskedasticity-robust, and autocorrelation-robust t-stat outputs. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Exact `cov_type` names, HAC lag handling, diagnostics APIs, summary-table fields. |

### statsmodels multiple testing and power

| field | value |
|---|---|
| title | statsmodels multiple testing and power-analysis documentation |
| source_type | docs |
| url_or_citation | 待联网核验 |
| why_read | Standardize Bonferroni/Holm/FDR correction and sample-size analysis across courses. |
| related_lessons | L4, L5 |
| required_scope | `multipletests`, T-test power calculators, effect-size conventions. |
| after_reading | Produce a corrected-significance table and a minimum-detectable-effect note. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Method names, default alpha, power-model assumptions, effect-size mapping to Sharpe. |

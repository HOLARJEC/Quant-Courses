# SV03 Problem Set

> Draft-phase exercises. Tool, paper, market-rule, fee, API, data-field, and A-share facts are `pending / 待联网核验`.

## Problems

### 1. Fold design

- task: Design rolling, anchored, and expanding walk-forward folds for one return history.
- expected_output: Fold table with train start/end, gap, test start/end, refit point, frozen parameters, and leakage notes.
- acceptance: Every test window is later than its training window; all true market/calendar/data facts are marked pending.
- enters_assessment: yes
- source_validated_at: pending

### 2. Random K-fold leakage diagnosis

- task: Compare a random split with a time-ordered split and identify where future information leaks.
- expected_output: A short leakage memo plus corrected validation design with purge/embargo caveats.
- acceptance: Memo names at least three leakage channels, including one that is not an explicit future-return field.
- enters_assessment: yes
- source_validated_at: pending

### 3. Parameter stability

- task: Plot best parameter by fold and mark whether results show a plateau or drift.
- expected_output: Parameter-drift table, plateau/drift note, and go/no-go robustness verdict.
- acceptance: Verdict distinguishes stable plateau, drifting isolated optimum, and state-dependent edge.
- enters_assessment: yes
- source_validated_at: pending

### 4. Fold-level significance

- task: Apply SV02-style significance checks to each fold and summarize which folds survive.
- expected_output: Fold verdict table with multiple-testing caveat and cost-after interpretation.
- acceptance: Does not convert weak per-fold p-values into a broad pass without effect size and multiple-testing caveat.
- enters_assessment: yes
- source_validated_at: pending

### 5. A-share robustness report

- task: Use teaching placeholder data to write a walk-forward robustness report for an A-share strategy idea.
- expected_output: One-page report with fold design, fold results, parameter stability, counterargument, final verdict, and pending-source list.
- acceptance: All real securities, rules, dates, costs, fields, tools, and method citations remain `pending / 待联网核验`.
- enters_assessment: yes
- source_validated_at: pending

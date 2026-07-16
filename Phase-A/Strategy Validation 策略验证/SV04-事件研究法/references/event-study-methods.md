# SV04-lite Event Study Methods Skeleton

> R2 skeleton only. External method references and all date/API facts are pending validation.

## Method Spine

| step | method item | minimum course stance | related_lessons | source_validated_at |
|---:|---|---|---|---|
| 1 | Event date definition | Use the market-knowable date as t=0; do not use occurrence/effective date without proof. | L1 | pending |
| 2 | Estimation window | Estimate normal return before the event window, with a gap when needed. | L1, L2 | pending |
| 3 | Normal return model | Teach mean-adjusted model as baseline and market model as main lite method. | L2 | pending |
| 4 | AR / CAR | Compute abnormal return and cumulative abnormal return on event-time axis. | L3 | pending |
| 5 | Cross-sectional aggregation | Average aligned AR/CAR across same event type. | L3 | pending |
| 6 | Significance | Send CAR sample to SV02 tests and multiple-testing checks. | L4 | pending |
| 7 | Research ledger | Record event definition, windows, sample, p-value, and verdict in RG01. | L4 | pending |

## Reference Entries

### Event-study textbook / survey

| field | value |
|---|---|
| title | Event study methodology reading |
| source_type | book / paper / article |
| url_or_citation | 待联网核验 |
| why_read | Validate the course's estimation-window, event-window, AR, and CAR terminology. |
| related_lessons | L1-L4 |
| required_scope | Short-window event studies, market model, mean-adjusted model, CAR aggregation, tests. |
| after_reading | Explain the lite pipeline and identify methods deferred to Phase B. |
| enters_assessment | yes |
| source_validated_at | pending |
| known_uncertainties | Canonical references, formula variants, recommended windows, and test assumptions. |

### Phase B deferred methods

| field | value |
|---|---|
| title | Event-study methods deferred from SV04-lite |
| source_type | method / internal |
| url_or_citation | 待联网核验; local syllabus |
| why_read | Keep Phase A focused and prevent BHAR, multi-factor models, and cross-sectional CAR regressions from entering lite scope. |
| related_lessons | L2, L4 |
| required_scope | BHAR, standardized CAR, non-parametric tests, multi-factor normal-return models, event-characteristic regressions. |
| after_reading | Label each advanced method as "Phase B only" unless the course is upgraded. |
| enters_assessment | no |
| source_validated_at | pending |
| known_uncertainties | Which methods become mandatory in a future full SV04 course. |

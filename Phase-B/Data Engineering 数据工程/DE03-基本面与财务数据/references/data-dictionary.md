# DE03 Data Dictionary Skeleton

> Scope: minimum financial PIT fields. Concrete financial metrics, units, and accounting definitions remain pending validation.

## Core Fields

| field | meaning | required | source_validated_at | notes |
|---|---|---|---|---|
| `code` | Security identifier | yes | pending | Identifier format must match governed universe |
| `report_period` | Accounting period end | yes | pending | Not the market availability date |
| `announcement_time` | Market first-known disclosure timestamp | yes | pending | Use for PIT alignment |
| `signal_effective_at` | Earliest timestamp a derived signal may be used | yes | pending | Usually disclosure time plus conservative lag |
| `statement_type` | Financial statement or report type | yes | pending | Definitions pending source validation |
| `field_name` | Canonical financial metric name | yes | pending | Map source-specific names to canonical names |
| `field_value` | Metric value | yes | pending | Unit and scale must be explicit |
| `unit` | Currency/share/ratio/count basis | yes | pending | Do not infer silently |
| `currency` | Reporting currency if applicable | recommended | pending | Validate source behavior |
| `version_id` | Snapshot or restatement version | yes | pending | Required for replay |
| `source_validated_at` | Source/API validation date | yes | pending | Must remain pending until checked |

## Derived Field Guardrails

- TTM, YoY, QoQ, and ratios must record all input periods and their `announcement_time`.
- A derived metric is available only when every input fact is available.
- Restated values require versioning; backtests should query the version available at `as_of`.

## Open Items

- Select the Phase A narrow financial data type.
- Validate whether source supplies announcement timestamps or only dates.
- Define canonical unit/scale conversions.

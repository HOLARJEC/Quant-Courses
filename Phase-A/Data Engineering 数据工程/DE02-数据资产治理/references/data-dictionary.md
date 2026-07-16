# DE02 Data Dictionary Skeleton

> Scope: governed data assets, PIT membership, adjustment factors, lineage, and validation gates. All external/API facts are pending validation.

## Asset Metadata Fields

| field | meaning | required | source_validated_at | notes |
|---|---|---|---|---|
| `asset_id` | Stable asset identifier | yes | pending | Define naming convention before production use |
| `source` | Upstream or internal source | yes | pending | Example values must be validated against code |
| `generated_at` | Asset generation timestamp | yes | pending | Store timezone explicitly |
| `as_of` | Information cutoff for PIT views | yes for PIT views | pending | Never use future snapshots for historical queries |
| `code_version` | Code revision used to generate asset | yes | pending | Usually git commit |
| `checksum` | Content hash for replay checks | yes | pending | Algorithm and scope must be standardized |
| `source_validated_at` | Source/API validation date | yes | pending | Use `pending` until checked |

## PIT And Universe Fields

| field | meaning | required | source_validated_at | notes |
|---|---|---|---|---|
| `code` | Security identifier | yes | pending | Identifier format must be source-specific |
| `name` | Security name | recommended | pending | Names can change; do not use as key |
| `index_code` | Index identifier for constituent snapshots | yes when applicable | pending | Validate index code format |
| `snapshot_date` | Date the membership snapshot was captured | yes | pending | Must be immutable for PIT use |
| `member_start` | Known inclusion/effective date | optional | pending | Coverage and semantics need validation |
| `member_end` | Known removal/effective date | optional | pending | Often missing in current-only sources |
| `delist_date` | Delisting/suspension terminal date | optional | pending | Definitions vary by source |

## Adjustment Fields

| field | meaning | required | source_validated_at | notes |
|---|---|---|---|---|
| `raw_close` | Unadjusted close price | yes for raw+factor design | pending | Source semantics need validation |
| `hfq_factor` | Candidate stable adjustment factor | yes for rebuild design | pending | API or derived factor must be validated |
| `adjustment_mode` | raw/hfq/qfq/raw+factor view | yes | pending | Store with every output view |
| `factor_as_of` | Cutoff used to rebuild qfq-like view | yes for qfq views | pending | Required to replay the same view |

## Validation Gate Fields

| field | meaning | required | source_validated_at | notes |
|---|---|---|---|---|
| `is_real` | Marks real upstream data vs sample/fallback | yes | pending | Verify current code path |
| `schema_status` | Schema validation result | yes | pending | Define allowed values |
| `range_status` | Range/OHLC validation result | yes | pending | Record failures instead of silently coercing |
| `completeness_status` | Calendar/gap validation result | yes | pending | Suspension gaps should be explicit |
| `lineage_status` | Metadata/checksum completeness result | yes | pending | Asset not trusted without lineage |

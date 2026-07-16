# DE02 PIT And Adjustment Skeleton

> Scope: production governance rules for point-in-time membership, survivorship mitigation, and replayable price adjustment.

## PIT Controls

| control | draft_rule | related_lessons | source_validated_at | known_uncertainties |
|---|---|---|---|---|
| Constituent snapshots | Query only snapshots with `snapshot_date <= as_of` | L2 | pending | Snapshot source coverage and historical gaps need validation |
| PIT coverage report | Report earliest snapshot and uncovered periods | L2 | pending | Coverage depends on local accumulation start |
| Delisted registry | Keep a local immutable registry for delisted/suspended samples | L1 | pending | Upstream availability and historical completeness uncertain |
| Survivorship statement | Every universe must state whether delisted samples are included | L1 | pending | Quantification method belongs in downstream experiment |
| Asset lineage | Record source, spec, generated_at, code_version, checksum | L4 | pending | Exact metadata schema must match project code |

## Adjustment Controls

| control | draft_rule | related_lessons | source_validated_at | known_uncertainties |
|---|---|---|---|---|
| Raw+factor storage | Store raw price plus factor instead of treating qfq as permanent truth | L3 | pending | Factor API and derivation need validation |
| `as_of` rebuild | Rebuild adjusted views from a recorded cutoff | L3 | pending | Numerical tolerance and factor gaps need validation |
| No silent drift | Replay the same input/spec and compare checksum | L3, L4 | pending | Checksum scope must be standardized |
| Consumer contract | `load_clean_data()` should read governed assets, not ad hoc fresh pulls | L4 | pending | Current implementation must be inspected before change |

## Acceptance Skeleton

- [ ] Universe query states `as_of`.
- [ ] Membership source and snapshot used are recorded.
- [ ] Delisted-sample inclusion or exclusion is declared.
- [ ] Price view states raw/adjusted basis and factor cutoff.
- [ ] Validation status and lineage metadata are attached.
- [ ] `source_validated_at` is not upgraded from `pending` without evidence.

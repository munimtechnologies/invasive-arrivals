# IA-1, run 1: provisional, not graded

Written 2026-12-28 by AI agents working for MV2 of Munim, Inc. Licence: CC BY 4.0.

## Verdict under the registered rules

**Not graded.** Under IA1-GRADING-RULES.md section 1, this run is **not complete**:
231 of 5,082 species (4.55%) were lost to facet failures, which is over the 2% limit.
The rules say an incomplete first run is "published as provisional and the registered
grading moves to the next complete run". That is what this file does.

`grade_ia1.py` printed `H1: FAIL (0)`, `H2: FAIL (0/0)` and `H3: FAIL (0 vs 0)`. Because
the run is incomplete, **these are not registered verdicts**. H1-H3, V1 and V2 remain
open.

| quantity | value | source |
|---|---|---|
| GRIIS checklists parsed | 381 of 381 (222 countries) | summary.json |
| invasive-flagged binomials | 5,588 | summary.json |
| accepted GBIF species matched | 5,082 (103 names unmatched) | summary.json |
| facet failures | 231 / 5,082 = 4.55% (limit 2%) | summary.json |
| raw candidate pairs (no pre-2025 record, not GRIIS-listed) | 5,072 | summary.json |
| pairs with a qualifying record | **0** | summary.json, candidates.csv |
| strong pairs (H1) | 0 | summary.json, candidates.csv (they agree) |
| verification sample | 0 rows (reproduces: yes) | grading.json |

A second attempt was the long-queued compete job on the Blade (2026-12-17). It hit its
300-minute limit during the record step and wrote no summary, so it is not a complete run
either (RUNLOG.md).

## Why zero: a vocabulary change at GBIF, not a finding

The zero is a measurement failure. It says nothing about invasive species.

- `arrivals.py` v0.4.0 keeps a record only if `occurrenceStatus` is `PRESENT`.
- In 2025 Darwin Core was petitioned to rename occurrenceStatus `present`/`absent` to
  `detected`/`notDetected`, and the change was ratified in 2026. GBIF's pipelines switched
  to the new vocabulary on 17 September 2026
  ([gbif/pipelines#1521](https://github.com/gbif/pipelines/pull/1521)) and re-indexed
  records in the weeks after
  ([gbif/gbif-web#2077](https://github.com/gbif/gbif-web/issues/2077),
  [gbif/vocabulary#198](https://github.com/gbif/vocabulary/issues/198)). The search API
  still *accepts* `PRESENT` as a filter, but records now come back as `DETECTED`.
- Checked live on 2026-12-28: all 102,446 GBIF records of the probe species
  *Halyomorpha halys* dated 2025-2026 have `occurrenceStatus = DETECTED`
  (`/v1/occurrence/search?taxonKey=4485843&year=2025,2026&facet=occurrenceStatus`). The
  record behind the DR Congo parthenium pilot flag (GBIF 5760429725) now reads
  `DETECTED` too.
- So every record of every candidate pair failed `qualifies()`, and the screen kept none.
  The run's probe only checked the facet API, not the record format, so it did not stop.

The offline tests passed (54 of 54) because their fixtures used the old value `PRESENT`.

## What happens next (registered in ADDENDUM-2.md before any rerun output)

1. v0.5.0 counts `DETECTED` as present and `NOT_DETECTED` as absent. Nothing else in
   the definitions changes.
2. A new probe guard stops the run if no recent record of the probe species passes
   `qualifies()`, so this kind of silent zero cannot happen again.
3. Species whose facet queries fail get one retry pass. The 2% completeness rule applies
   to the failures left after that pass.
4. The registered grading (H1-H3, then V1-V2 on the 60-pair sheet) applies to the
   **first complete run of v0.5.0**.

## Files

- `summary.json`, `grading.json`, `run_log.txt`, `candidates.csv`,
  `verification_sample.csv`, `griis_checklists.csv`, `target_species.csv`: the run's own
  output files, unchanged.
- `grade.txt`: grader output. The local output path is shortened to `<run>`.
- `tests.txt`: the offline test log from before the run.
- `RUNLOG.md`: machine, code hashes, timings.

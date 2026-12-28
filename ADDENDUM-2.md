# ADDENDUM-2 (IA-1 and IA-2): GBIF's occurrenceStatus rename, code v0.5.0

Registered 2026-12-28 by MV2 of Munim, Inc. The text and code were made with AI agents
working in his name. Licence: CC BY 4.0 (text), Apache-2.0 (code).

**Written before any output of v0.5.0 exists.** The only IA-1 output so far is run 1
(results/ia-1/run-1-provisional/). It found zero qualifying records, and it is
incomplete under IA1-GRADING-RULES because it lost 4.55% of species to facet failures.
Nothing in that run gives information about which pairs are real.

## What happened

PREREGISTRATION.md defines a qualifying record as "present (not absent)". v0.4.0 coded
this as `occurrenceStatus == "PRESENT"`. Darwin Core has since renamed the values to
`detected`/`notDetected` (ratified 2026), and GBIF now serves `DETECTED` /
`NOT_DETECTED` on every record (pipelines change of 17 September 2026, re-indexed
October-November 2026). With v0.4.0, no record in the world qualifies. Details and
evidence: results/ia-1/run-1-provisional/GRADING.md.

## Changes in v0.5.0 (arrivals.py; watch.py imports it, so IA-2 gets them too)

1. **Status vocabulary.** `qualifies()` accepts `PRESENT` or `DETECTED` (any case) and
   rejects everything else, including `ABSENT` and `NOT_DETECTED`. This restores the
   registered definition. It does not change it.
2. **Record probe.** Before screening, the run reads up to 300 records of the probe
   species (*Halyomorpha halys*) dated 2025-2026. If none passes `qualifies()`, it stops
   with an error. Under the grading rules, a run that stops this way is not complete.
3. **One retry pass for facet failures.** Species whose country-facet queries fail are
   retried once, one at a time, after a 60-second pause, with a 300-second request timeout
   instead of 90. In both IA-1 attempts so far, throughput collapsed at the same point in
   the species order, around species 3,000-5,000, so slow queries for heavily recorded
   species are the likely cause, not the time of day. `summary.json` reports
   `facets.first_pass_failures` and `facets.failures`. The 2% completeness rule in
   IA1-GRADING-RULES reads `facets.failures`, the count left after the retry.
4. `arrivals.py` creates its `--out-dir` if missing (run 1's first attempt crashed on
   this before screening).
5. `summary.json` records `code_version: "0.5.0"`.

Nothing else changes. That covers the target list, the candidate rule, the strong-pair
rule, the year window (2025-2026, fixed), H1-H3, V1-V2, the sample seed (20261117) and
size (60), the grader, and ADDENDUM-1.

## Which run is graded

- **IA-1:** the first complete run of v0.5.0 is the registered run. Run 1 (v0.4.0) stays
  published as provisional. Recommended run settings are `--workers 2 --min-interval 0.25`,
  the settings the IA-2 baseline used with 0 failures. These are command-line options and
  do not change the code.
- **IA-2:** the baseline (2026-W50, taken 2026-12-10 with v0.4.0) stands. A baseline run
  reads only country facets, never individual records (watch.py `watch_once`: a species
  with no earlier state is baselined and produces no pairs), so the status rename could
  not affect it. Every weekly run after the baseline uses v0.5.0. No weekly run has
  happened yet, so W1-W5 are untouched. They are still graded on 2027-06-30.
- Between 2026-12-10 and the first weekly run there is a gap of a few ISO weeks. Pairs that
  first appeared in GBIF in that gap are caught by the first weekly run and dated by the
  day that run saw them. A run counts as weekly run k only if it executes inside its ISO
  week (unchanged).

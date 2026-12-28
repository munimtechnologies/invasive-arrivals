# IA-1 run 1 and IA-2 baseline: run log

- Machine: MV2's Inspiron laptop (Ubuntu, i5-2430M), started through an MT Code thread
  as low-priority batch work (`systemd-run --user -p CPUWeight=1`). This replaced the two
  compete jobs (invasive-arrivals-v1, ia2-baseline-v1), which had waited in the shared
  queue since 2026-11-17.
- Python 3.14.4. Code: tag v0.4.0 of this repo, downloaded as a zip, unmodified.
- sha256:
  - arrivals.py `a067c6b48136e84f160931ca8d0f49d10bf2eec44e4aa9273c0861c6b7fe485e`
  - watch.py `594bd63575149665035bcd48e636ca21bd7a9e96bc41488c58665117d73c651e`
  - lookalike.py `e80201ad07c240f481e3eccd269e678e962540c3466be7891b50c50f6c93e5b2`
  - grade_ia1.py `687c68ba5bfed259e3b5201f86a9221c409fd2571c64ca2f0fb2f7a393363869`
- Offline tests: 54 of 54 passed (tests.txt).

| step | command (from the code folder) | start (UTC) | end (UTC) | exit |
|---|---|---|---|---|
| attempt 1 | arrivals.py --out-dir ia-1 --workers 4 --min-interval 0.2 | 2026-12-09 19:32:14 | 19:32:19 | 1 (output folder did not exist; no screening done) |
| 1 | mkdir -p ia-1 && arrivals.py --out-dir ia-1 --workers 4 --min-interval 0.2 | 2026-12-09 19:32:54 | 2026-12-10 04:13:12 | 0 |
| 2 | grade_ia1.py --run-dir ia-1 --json-out ia-1/grading.json | 2026-12-10 04:13:12 | 04:13:13 | 1 (run incomplete) |
| 3 | grade_ia1.py --run-dir ia-1 --make-sheet ia-1/verification.csv | 04:13:13 | 04:13:14 | 0 (0 rows) |
| 4 | watch.py --state-dir watch --targets watch/targets.csv --build-targets --workers 2 --min-interval 0.25 | 04:13:14 | 05:11:12 | 0 |
| 5 | lookalike.py --state-dir watch --only-week | 05:11:12 | 05:11:13 | 0 |

Attempt 1 failed in its first seconds, before any GBIF screening, because v0.4.0's
`arrivals.py` does not create its output folder. The operator added `mkdir -p` to the
shell step only. No code was changed. v0.5.0 creates the folder itself.

IA-1 HTTP: 20,565 successful calls, 1,026 failed calls. Facet throughput fell sharply
after species 3,000 in the kingdom/name order: 500 species took 44-84 minutes instead of
about 5. The separate compete attempt (below) slowed at the same species, so slow facet
queries for heavily recorded species are the likely cause. The IA-2 baseline makes one
facet query per species instead of two. With 2 workers at a 0.25 s interval it made
11,434 calls with 0 failures.

## Other attempts with the same (v0.1.0-v0.4.0) record filter

- **Compete job invasive-arrivals-v1** (Blade, python:3.12, v0.1.0 code, 1 CPU / 1 GB):
  started 2026-12-17 22:26 UTC after a month in the queue. It finished the facet step
  (5,081 species, 5,159 raw candidate pairs) and was stopped by the job's 300-minute limit
  during the record step (exit 124). It wrote no summary.json, so under
  IA1-GRADING-RULES it is not a complete run. It would also have kept zero records, for
  the reason given in GRADING.md.
- **Compete job ia2-baseline-v1** (Blade, v0.2.0 watch.py): a second IA-2 baseline on
  2026-12-14 (ISO week 2026-W51), with 5,082 species, 0 facet failures and 11,435 calls.
  It independently reproduces the Inspiron baseline (2026-W50, 5,081 species). The
  Inspiron baseline came first, so it is the registered one.

Results were copied to the Dell automatically when the run finished (2026-12-10 05:15 UTC).
They were read and published on 2026-12-28.

# IA-2 run log

One row per watch run. Weekly runs count toward W1-W5 only if they execute inside their
ISO week (IA2-PREREG). Made with AI agents working for MV2 of Munim, Inc. CC BY 4.0.

| week | taken (UTC) | kind | code | machine | species | new pairs | arrivals | facet failures | http calls / failures | status |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-W50 | 2026-12-10T05:11:11Z | baseline | v0.4.0 (watch.py sha256 594bd635...) | Inspiron (MT Code, systemd-run CPUWeight=1) | 5,081 | 0 (baseline) | 0 (baseline) | 0 | 11,434 / 0 | ok |
| 2026-W51 | 2026-12-14T14:54:07Z | repeat baseline (reproducibility check only, separate state) | v0.2.0 | Blade, sealed compete job ia2-baseline-v1 | 5,082 | 0 (baseline) | 0 (baseline) | 0 | 11,435 / 0 | ok |

The baseline reads country facets only, so GBIF's occurrenceStatus rename (ADDENDUM-2)
does not affect it. All weekly runs use v0.5.0 or later.

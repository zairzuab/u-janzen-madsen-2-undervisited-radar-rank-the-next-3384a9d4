# Handoff — Breakout Radar X

Status: implementation, model selection and direct public-case verification are complete. The kit's official `grade-local` command could not reach grading in this environment; details are below.

## Architecture and files

- `main.py`: deterministic Python file-based entrypoint. Reads `*.in` from `MAKEFUN_INPUT_DIR` (default `/input`) and writes matching `.out` answers under `MAKEFUN_OUTPUT_DIR` (default `/output`). No stdin/stdout protocol, network, external runtime dependencies, randomness or wall-clock dependency.
- It estimates platform regime from the median weekly log-rate change for established games. Drift <= -0.115 returns no picks; quiet returns up to 3, normal up to 5, viral up to 10.
- Each regime has a fitted ridge ranker using activity/trend, spike persistence, favorites share, session length, age and current visits. Game IDs, names and creators are not model signals.
- It excludes pre-release zero days from individual trend features and shrinks short-history trends. For the short public example format it returns the only eligible game where only one exists.
- `README.md`, `LICENSE`, `.makefun/owner.json`, `COMPETITOR_RESEARCH.md`, and `EXPERIMENTS.md` are present.

## Model selection and practice backtest

R3 is selected: three regime-specific ridge scorers fit to the public breakout snapshots, with leave-one-snapshot-out evaluation and regime-dependent list sizes. The held-out outcomes below are computed using the official scoring formula; bar is 0.4 for practice cases.

| Snapshot | Score | Bar | Pass |
|---|---:|---:|---|
| p01 | 0.000 | 0.4 | no |
| p02 | 0.469 | 0.4 | yes |
| p03 | 0.469 | 0.4 | yes |
| p04 | 0.146 | 0.4 | no |
| p05 | 0.553 | 0.4 | yes |
| p06 | 0.311 | 0.4 | no |
| p07 | 0.426 | 0.4 | yes |
| p08 | 0.584 | 0.4 | yes |
| p09 | 0.732 | 0.4 | yes |
| p10 | 1.000 | 1.0 | yes |
| p11 | 1.000 | 1.0 | yes |
| p12 | 1.000 | 1.0 | yes |

These are leave-one-snapshot-out results from the scratch experiment harness. Separately, the final refit was run directly on all 13 public examples and checked by the kit's official per-case checker. That is an in-sample dev check because the final coefficients used all public practice outcomes; it is not a hidden-performance estimate.

| Case | Direct score | Bar | Pass |
|---|---:|---:|---|
| ex1 | 1.0000 | 1.0 | yes |
| p01 | 0.0000 | 0.4 | no |
| p02 | 0.7039 | 0.4 | yes |
| p03 | 0.7039 | 0.4 | yes |
| p04 | 0.3601 | 0.4 | no |
| p05 | 0.5087 | 0.4 | yes |
| p06 | 0.4172 | 0.4 | yes |
| p07 | 0.4132 | 0.4 | yes |
| p08 | 0.7670 | 0.4 | yes |
| p09 | 0.8415 | 0.4 | yes |
| p10 | 1.0000 | 0.4 | yes |
| p11 | 1.0000 | 0.4 | yes |
| p12 | 1.0000 | 0.4 | yes |

The direct run passed 11/13 cases (including ex1), produced no stdout/stderr, and wrote byte-identical outputs on two consecutive runs. Contract tests also passed for malformed and empty input, the short-history one-eligible-game example, uniqueness/eligibility, and regime-specific shortlist lengths. A maximum-size 340-game synthetic input returned 10 eligible unique IDs in 0.0626 seconds on Python 3.14.9. The seven required repository files are below 26 KB including relative paths and separators; no generated/binary files remain. See `EXPERIMENTS.md` for held-out results, direct per-case scores and limitations.

## Grade-local and remaining limits

The requested Docker grade-local invocation could not run: Docker is not installed (`spawnSync docker ENOENT`). The kit verified its 52 listed kit files and public example digests before reaching this blocker. `--driver process --worktree` was also attempted, but the kit requires Python 3.13 and it is not on PATH; the available interpreter is Python 3.14.9. No `grade-local` score is available, and no pinned-sandbox or Python 3.13 run has been verified. The direct checker run used the shipped checker with Node 24.22.1 and the program with Python 3.14.9.

No hidden tests were run. The practice-set model can miss quiet/normal examples even in held-out evaluation; no hidden accuracy is claimed. The repository has not been submitted. Parent handles recording closure, submission and any submission-time checks.

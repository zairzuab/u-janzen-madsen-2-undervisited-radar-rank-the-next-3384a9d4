# Experiments and validation

All labeled training/evaluation data came from the kit's 12 public practice snapshots and their public 30-day outcomes. Candidate predictions were evaluated with a leave-one-snapshot-out split; a held-out snapshot's labels were not used to fit its scorer. Ranking scores use the competition's official NDCG-like score formula. The dev pass bar for each practice case is 0.4. Empty-week cases only pass with an empty answer.

## Model versions

### R0 — Global logistic ranker, original daily-window features

Features included log visits, daily-volume trend, acceleration, recent growth, spike concentration/persistence, favorite share, session length, age and platform drift. The model was fit across the other practice snapshots in each held-out fold. A fixed regime shortlist was used: 3 quiet, 5 normal, 10 viral, and 0 for sufficiently negative drift.

Leave-one-snapshot-out: mean score 0.372 across 12 practice cases; 4/12 met the 0.4 bar. This was a weak baseline; notably, early-release zero days could look like a large positive trend.

### R1 — Launch-adjusted global logistic ranker

Removed pre-release zero days using `days_since_release`, shrank trend estimates for short histories, and added current recent-average activity. The same global logistic fitting and regime shortlist were used.

Leave-one-snapshot-out: mean score 0.357; 4/12 met the 0.4 bar. This reduced the early-launch trend artifact but did not improve the small-sample validation mean, so a single global logistic model was not selected.

### R2 — Global ridge model for breakout labels

Kept the launch-adjusted features and changed the target from a logistic score to a ridge regression fit against the public binary breakout label (30-day visits at least 100,000). Each fold held out one whole snapshot. This produced more usable candidate rankings: mean score 0.580 and 8/12 practice cases met the 0.4 bar with regime-bucket shortlist lengths.

### R3 — Regime-specific ridge models (selected)

Fit three separate ridge scorers to the public labeled breakout weeks in each platform regime. In each held-out fold, the model trained on the other two breakout snapshots in the same regime. The final shipped coefficients were refit on all three public breakout snapshots per regime. Feature transformations and tie-breaking are deterministic and implemented in `main.py`; no training data or hidden outcomes are loaded at runtime.

Regime boundaries are based on the observed platform median log weekly rate change among established games: drift <= -0.115 returns an empty list; (-0.115, -0.0135) selects the quiet model and 3 IDs; [-0.0135, 0.10) selects the normal model and 5 IDs; drift >= 0.10 selects the viral model and up to 10 IDs. These boundaries separate the supplied public no-breakout/quiet, normal, and viral examples; the small sample means they may not transfer perfectly.

Threshold sensitivity on the 12 practice snapshots: no-breakout drift ranged from -0.1693 to -0.1453, quiet from -0.0843 to -0.0248, normal from -0.0021 to +0.0260, and viral from +0.1825 to +0.2184. A 0.001-grid sweep found that boundaries in ranges [-0.145, -0.085] for empty-vs-quiet, [-0.024, -0.003] for quiet-vs-normal, and [+0.030, +0.180] for normal-vs-viral all classify the 12 public snapshots correctly. The selected thresholds are inside those intervals; changing them to (-0.095, -0.023, 0.05) or (-0.135, -0.004, 0.15) also preserves the 12 observed classifications. Moving the empty cutoff to -0.08 wrongly empties p03, and moving it to -0.15 fails to empty p10 and p11. This is only a small-sample sensitivity check, not evidence the same gaps hold in hidden snapshots.

Leave-one-snapshot-out scores at the 0.4 practice bar:

| Snapshot | Regime | Breakouts | Picks | Score | Pass |
|---|---|---:|---:|---:|---|
| p01 | quiet | 2 | 3 | 0.000 | no |
| p02 | quiet | 2 | 3 | 0.469 | yes |
| p03 | quiet | 3 | 3 | 0.469 | yes |
| p04 | normal | 5 | 5 | 0.146 | no |
| p05 | normal | 4 | 5 | 0.553 | yes |
| p06 | normal | 7 | 5 | 0.311 | no |
| p07 | viral | 15 | 10 | 0.426 | yes |
| p08 | viral | 14 | 10 | 0.584 | yes |
| p09 | viral | 16 | 10 | 0.732 | yes |
| p10 | no-breakout | 0 | 0 | 1.000 | yes |
| p11 | no-breakout | 0 | 0 | 1.000 | yes |
| p12 | no-breakout | 0 | 0 | 1.000 | yes |

Overall R3: 9/12 practice snapshots at or above 0.4 (6/9 breakout snapshots and all 3 no-breakout snapshots). This is out-of-fold on the supplied examples, not hidden-test evidence. The no-breakout drift rule correctly classified all 3 public no-breakout snapshots and did not classify the 9 breakout snapshots as empty in this sample.

## Synthetic and contract tests

The final `main.py` was run twice against all 13 public `.in` files. Both runs produced 13 matching output files with byte-identical contents and empty stdout/stderr. The official checker script accepted 11 of 13 direct outputs; its per-case scores are recorded below. This direct grade uses the final models fit on all public practice outcomes, so it is in-sample and must not be read as an unbiased estimate of hidden performance.

| Case | Checker score | Bar | Pass |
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

Synthetic contract checks passed for empty and malformed records, the one-eligible-game short-history example case, deterministic malformed/empty file outputs, and four generated platform regimes with drift -0.20, -0.05, 0.00 and +0.18. Their output sizes were respectively 0, 3, 5 and 10; returned IDs were unique and eligible. These are implementation tests, not labeled prediction-accuracy tests.

The kit's requested `grade-local` command was attempted. The exact `--driver docker` invocation first required `--worktree` because the repository has no commit; with `--worktree` the kit verified its 52 files and public data, then stopped because `docker` is not installed (`spawnSync docker ENOENT`). The supported `--driver process --worktree` route also stopped before grading because `python3.13` is not on PATH; this environment has Python 3.14.9. Therefore no `grade-local` score is available. The direct checker run above is not a substitute for the pinned Python 3.13 sandbox grade.

## Selection rationale and limits

R3 is retained because its held-out performance was highest among the tested versions and the regime-specific viral model passed all three public viral examples at the dev bar. R3 remains unreliable on the two difficult quiet/normal held-out cases shown above. The practice sample is small, its regimes are separated unusually cleanly, and a low-confidence breakout prediction cannot be distinguished from a future breakout that begins after the snapshot. No hidden results are available to validate these choices. Avoid interpreting the regression output as a calibrated probability.

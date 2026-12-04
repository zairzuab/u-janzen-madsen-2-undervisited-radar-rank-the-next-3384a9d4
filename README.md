# Breakout Radar X

A deterministic, offline shortlist model for the make.fun competition [Undervisited Radar: Rank the Next Roblox Breakout](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4).

The entry reads each `*.in` snapshot from `MAKEFUN_INPUT_DIR` (default `/input`) and writes `{ "ranked": [...] }` to the matching `.out` file in `MAKEFUN_OUTPUT_DIR` (default `/output`). It returns only eligible game IDs and never uses the network.

Approach:

- Estimate the weekly platform regime from the median change in established games' daily visit rates. Very weak platform drift yields an empty list; quiet, normal and viral regimes use progressively longer shortlists (3, 5 and 10 IDs).
- Rank eligible candidates with a small, regime-specific ridge model trained on the public practice outcomes. The features cover current scale, activity among observed post-release days, trend and acceleration, spike persistence, favorites share, session length and game age. Names, creator names, IDs and snapshot dates are not features.
- Exclude pre-release zero days from a game's trend features, and shrink trend estimates for short histories. This reduces launch-age artifacts.
- Use fixed coefficients, stable tie-breaking and JSON file I/O only; there is no random or wall-clock-dependent behavior.

Validation details and limitations are in `EXPERIMENTS.md` and `HANDOFF.md`. The training set contains only 12 public practice snapshots, so held-out practice performance is a small-sample check, not a guarantee about hidden weeks.

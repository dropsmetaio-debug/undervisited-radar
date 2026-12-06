# Undervisited Radar: Rank the Next Roblox Breakout

An offline program that reads one snapshot of Roblox game records and
writes a ranked shortlist of at most 10 games with fewer than 25,000 visits
that it expects to pass 100,000 total visits within the 30 days after the
snapshot — the likeliest first. An empty shortlist is a deliberate answer:
in a week where nothing is going to break out, it is the only answer that
scores.

## How it runs

```
python3 main.py                 # scans /input (or $MAKEFUN_INPUT_DIR) for *.in
python3 main.py <case>.in       # single-case fallback
```

For each `<id>.in` it writes `<id>.out` into `/output` (or
`$MAKEFUN_OUTPUT_DIR`) containing `{"ranked": ["g...", ...]}`. Python 3
standard library only; no network; fully deterministic (two runs write
identical bytes); about 0.2–0.5 s per snapshot on one core, well inside
the 2 s per-case cap.

## The model

**Per-game features (41).** Trajectory level and growth (means of the last
3/7 days, log-slopes over several windows, half-over-half growth), shape
(peak position and share, max/median, recency share, day-over-day
consistency — these separate a durable climb from a one-day spike that is
already fading), quality (favorites per visit, average session length —
the snapshot's noisy staying-power signals), the arithmetic of the target
(the visits still needed to reach 100k, the daily rate that implies, and
damped-exponential 30-day projections of the recent trajectory at several
decay rates, each divided by the visits needed), within-snapshot
percentiles of the key features, and platform-drift features (the whole
platform's daily-visit drift, established games included) that reveal the
kind of week — quiet, normal, viral, or dead — the snapshot was taken in.

**Classifier.** A cross-fit ensemble of 12 gradient-boosted-tree
classifiers (logistic loss, depth 3, quantile-binned features), trained on
the 12 public practice snapshots: member *j* is trained on the other 11,
and a game's breakout probability is the average of the 12 members. The
cross-fit keeps the probabilities calibrated where a single all-data model
was badly overconfident. The fitted ensemble is embedded in `main.py` as
constants.

**Pick policy.** Probabilities alone do not decide the answer's length:
the score rewards each correct pick by its rank and divides by the longer
of the pick count and the breakout count, and a dead week scores only for
an empty list. So the program sorts games by probability and picks the
list length 0–10 with the highest expected score under an
independent-Bernoulli breakout model (Monte Carlo with a fixed-seed LCG,
so it is deterministic). Quiet weeks get short lists, viral weeks get a
full ten, and weeks the model reads as dead get none.

## Validation on the public examples

- Dev examples: all 13 pass (the brief's example scores 1.0 with the
  single correct pick; the 12 practice snapshots all clear the 0.4 bar,
  the three no-breakout weeks answered empty).
- Honest estimate (leave-one-snapshot-out: each practice snapshot scored
  only by the ensemble member that never trained on it): 11 of 12 pass
  the 0.4 bar, mean score 0.68 — versus 0 of 12 for a naive
  rank-by-recent-growth baseline.
- The kit's own Node checker reproduces these scores exactly.

## Layout

- `main.py` — the whole entry: features, embedded ensemble, pick policy,
  and the file-in/file-out runner.
- `.makefun/owner.json` — the entrant wallet claim file.
- `LICENSE` — MIT.

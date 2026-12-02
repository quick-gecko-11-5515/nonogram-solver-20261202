# Nonogram Solver

[![Competition](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
[![Rank](https://make.fun/badge/nonogram-solver-01-run-20261202/quick-gecko-11-5515/nonogram-solver-20261202/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)
[![Reward](https://make.fun/badge/nonogram-solver-01-run-20261202/quick-gecko-11-5515/nonogram-solver-20261202/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202)

Competition entry for **nonogram-solver-01-run-20261202** (*"Build the best nonogram solver, 2 December 2026"*).

An exact nonogram solver in a single `main.ts` (Node 22, no dependencies):
exact DP line solving (forward-backward) + belief propagation + confidence
locking + exact residual DFS, with deterministic tempered-clamp BP restarts.
It reads `/input/i001..i010/puzzle.txt` (width, height, then row and column
clues) and writes `/output/<id>/solution.txt` for each puzzle. No wall clock
and no randomness are used, so two executions write byte-identical answers.

## Verified results (practice set, official kit scorer)

- **Practice score: 1,000,000 (10/10 passed)** (house baseline line-guess 1.0.0: 200,000)
- **Official grade-local: 1,000,000**, 10/10, ~1.1 s per execution (limit 60 s)
- **Determinism: two runs byte-identical**
- Fresh-draw robustness (5 fresh sets from the kit generator): 48/50 instances solved

## Layout

- `main.ts` — the whole solver (5,628 bytes)
- `LICENSE` — MIT

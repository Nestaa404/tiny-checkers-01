# Tiny Checkers Engine

A 4 KB Python checkers engine for the make.fun Tiny Checkers bounty:
https://make.fun/c/tiny-checkers-01-run-20261201

[![make.fun entry](https://make.fun/badge/entry/Nestaa404/tiny-checkers-01)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![make.fun rank](https://make.fun/badge/rank/Nestaa404/tiny-checkers-01)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![make.fun reward](https://make.fun/badge/reward/Nestaa404/tiny-checkers-01)](https://make.fun/c/tiny-checkers-01-run-20261201)

## Design

- 32-square bitboards with bulk shift-group move generation (captures
  detected by parallel shifts, multi-jumps by recursion).
- Iterative-deepening PVS alpha-beta with a transposition table,
  capture extensions, late-move reductions, futility pruning,
  killers and history move ordering.
- Incremental material + piece-square evaluation with mobility,
  passed-man bonuses and simple king-endgame terms; evaluation
  weights fitted with Texel tuning on self-play games.
- Deterministic node budgets (no wall clock, no randomness), paced
  across the 24-game trial from the opponent rating.

`main.py` is the compressed entry (LZMA-packed by `makefun compress`);
it unpacks and runs the engine against `MAKEFUN_ENV_URL`.

# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/qiwzpro/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/qiwzpro/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in under 4 KB of Python, for the [make.fun tiny-checkers-01-run-20261201 bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

64-bit bitboards, alpha-beta + PVS, transposition table, killer/history
move ordering, capture-only quiescence, iterative deepening to a fixed
node budget (15,000 nodes). Material + piece-square evaluation, king 175.
Deterministic; no clock, no model calls, no network except the game env.

## Run it

```sh
MAKEFUN_ENV_URL=<env server URL> python3 main.py
```

Run by the make.fun env: `MAKEFUN_ENV_URL` must point at the env server.
`main.py` is a compressed payload made by `makefun compress` (LZMA,
stdlib only) from the readable source `engine.py`; it unpacks the engine
at startup and the payload counts toward the 4 KB cap.

Practice grade-local: trial-0 Elo 1226 (same logic, quiet VM). A 16,000-node
variant graded 1255 but hit the 360 s trial clock, so 15,000 was kept.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

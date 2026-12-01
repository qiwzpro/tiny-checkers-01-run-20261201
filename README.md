# tiny-checkers

A checkers engine in under 4 KB of Python, for the make.fun
tiny-checkers-01-run-20261201 bounty.

64-bit bitboards, alpha-beta + PVS, transposition table, killer/history
move ordering, capture-only quiescence, iterative deepening to a fixed
node budget (16,000 nodes). Material + piece-square evaluation, king 175.
Deterministic; no clock, no model calls, no network except the game env.

Run by the make.fun env: `MAKEFUN_ENV_URL` must point at the env server.
`main.py` is a compressed payload (zlib + base64, stdlib only) that
unpacks the engine at startup; the payload counts toward the 4 KB cap.

Practice grade-local: Elo ~1250 (trial-0 1244, trial-1 1252).

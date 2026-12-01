# tiny-checkers-4kb

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/fzy2012/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/fzy2012/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 3,996 bytes of Python. Bitboard move generation for
8x8 English draughts (mandatory captures, full multi-jump sequences, short
kings, crowning ends the move), negamax alpha-beta search with a
transposition table, PVS, late-move reductions, killer moves, capture
quiescence and iterative deepening on a fixed node budget (never the
clock, so trials replay move-for-move). Evaluation: material (man 100,
king 150), advancement and back-rank piece-square tables, king centrality
and a trade-down term. The readable source is lzma-compressed into a
self-extracting main.py with the kit's `makefun compress`, as the
competition rules allow.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8911 python3 main.py
```

The harness serves the env at `MAKEFUN_ENV_URL`; the program asks it for
the game in play and sends moves until the trial is done.

---

<sub>Entered on [make.fun](https://make.fun/?ref=6cmt2rrm&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

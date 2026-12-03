# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/9395362-gif/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/9395362-gif/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A strong checkers (8x8 English draughts) engine in at most 4,096 bytes of
Python, for the make.fun competition "The strongest checkers engine in 4 KB
of Python" (tiny-checkers-01-run-20261201).

`main.py` is the whole engine: iterative-deepening alpha-beta search with a
fixed node budget (fully deterministic — no wall clock, no unseeded
randomness), transposition table, capture-first move ordering, quiescence
through forced captures, and an evaluation of material + piece-square +
mobility + endgame terms. It plays through the env at `MAKEFUN_ENV_URL`.

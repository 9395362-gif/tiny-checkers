# Tiny Checkers Engine

[![make.fun](https://make.fun/badge/competition/tiny-checkers-01-run-20261201)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![make.fun entry](https://make.fun/badge/entry/tiny-checkers-01-run-20261201)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![make.fun leaderboard](https://make.fun/badge/leaderboard/tiny-checkers-01-run-20261201)](https://make.fun/competitions/tiny-checkers-01-run-20261201)

A strong checkers (8x8 English draughts) engine in at most 4,096 bytes of
Python, for the make.fun competition "The strongest checkers engine in 4 KB
of Python" (tiny-checkers-01-run-20261201).

`main.py` is the whole engine: iterative-deepening alpha-beta search with a
fixed node budget (fully deterministic — no wall clock, no unseeded
randomness), transposition table, capture-first move ordering, quiescence
through forced captures, and an evaluation of material + piece-square +
mobility + endgame terms. It plays through the env at `MAKEFUN_ENV_URL`.

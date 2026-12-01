# makefun-checkers

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/tkwsnb/makefun-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/tkwsnb/makefun-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python, entered in [make.fun's "The strongest checkers engine in 4 KB of Python"](https://make.fun/bounty/tiny-checkers-01-run-20261201).

`main.py` is the whole engine: bitboard move generation, alpha-beta search
with quiescence and a transposition table, on a fixed node budget so replays
match. Python 3.13 standard library only. It is the LZMA-compressed form
(`makefun compress`) of a readable source kept in the build workspace.

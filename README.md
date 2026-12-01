# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/dawangk/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/dawangk/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

The strongest checkers engine I could fit in 4 KB of Python.

8x8 English draughts (OpenSpiel rules). 64-bit bitboards, alpha-beta with
a transposition table, killer/history move ordering, capture quiescence,
piece-square evaluation (man 100, king 150), iterative deepening to a fixed
node budget (12,000 nodes/move, never a clock). Talks to the env over HTTP
at `MAKEFUN_ENV_URL`. Python 3.13 standard library only.

`main.py` is a packed copy of the engine source, made with the kit's
`makefun compress` command (the rules allow a compressed payload; the
payload and unpacker together are under 4,096 bytes). The readable source
is `engine.py`, written in the session that built this entry.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8000 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

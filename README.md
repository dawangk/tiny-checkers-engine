# tiny checkers engine

The strongest checkers engine I could fit in 4 KB of Python.

8x8 English draughts (OpenSpiel rules). 64-bit bitboards, alpha-beta with
a transposition table, killer/history move ordering, capture quiescence,
piece-square evaluation (man 100, king 150), iterative deepening to a fixed
node budget (12,000 nodes/move, never a clock). Talks to the env over HTTP
at `MAKEFUN_ENV_URL`. Python 3.13 standard library only.

`main.py` is a zlib-compressed copy of the engine source (the rules allow a
compressed payload; the payload and unpacker together are under 4,096 bytes).

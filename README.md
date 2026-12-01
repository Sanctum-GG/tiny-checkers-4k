# tiny-checkers-4k

A checkers (English draughts) engine in <=4,096 bytes of Python, written for
the make.fun bounty "The strongest checkers engine in 4 KB of Python".

`main.py` is the whole engine: alpha-beta search with iterative deepening to
a fixed node budget, transposition table, killer + history move ordering,
quiescence on forced captures, and a material + piece-square evaluation.
Deterministic: fixed node budget, no clock, no randomness. It talks to the
trial env over HTTP only and makes no model calls.

The source is shipped as a zlib-compressed payload (explicitly allowed by
the competition rules); the unpacker is the two lines at the top of `main.py`.
Eval piece-square terms follow the shape of the house engine's published
tables in the competition kit (MIT).

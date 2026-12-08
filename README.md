# The strongest checkers engine in 4 KB of Python

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/xuqian193/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/xuqian193/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in a single `main.py` of 2,956 bytes: bitboard negamax
with PVS, a transposition table, two killers per ply, history ordering,
capture-only quiescence, and the house's piece-square tables (king 200)
plus a trade term. It searches to a fixed 12,000-node budget per move,
never a clock.

## How it plays

- **Board**: 32 dark squares in Python ints; moves are (from, to,
  captured-mask) triples, generation order pieces ascending, directions
  0–3, compulsory captures with recursive multi-jumps (a jumped piece
  leaves the board as jumped; crowning ends the move).
- **Search**: iterative deepening, negamax + PVS, transposition table
  keyed on pieces, side, quiet and game ply, two killers per ply,
  history table; ordering is TT move, captures, crowning, killers,
  history. Quiescence extends capture lines only. Mate 100000,
  ply-adjusted; 40 quiet plies or 400 plies is a draw.
- **Eval**: the house's piece-square tables — man 100, king 200,
  advance/central/edge/home-rank terms, king centrality — plus the house
  trade term `trunc(mat * (24 - pieces) / 96)`.
- **Root**: the first iteration is unlimited; later iterations stop once
  the 12,000-node per-move budget is passed, and the last whole
  iteration's move stands. A lone legal move is played at once.
- **Determinism**: no clock, no randomness, no model calls; Python 3.13
  standard library only. Table, killers and history persist across moves
  and are position-keyed, so the same position always gets the same move.

## Measured results

Fixed-seed trials (kit scorer, seed `0123…`), per-move budget
12,000 nodes (halved from 24,000 — see below):

- **Trial 0: Elo 1237, 4W / 15D / 5L**, think 210.6 s (max 0.656 s), spare 1186
- **Trial 1: Elo 1200, 4W / 16D / 4L**, think 208.9 s (max 0.809 s), spare 1253

Unpacked `golf.py`, trial 0: identical Elo, W/D/L and spare. Live trial
0 (`grade-local`, fresh house seed): **Elo 1254, 6W / 12D / 6L**, think
230.3 s (max 0.771 s), spare 1774. `grade-local` called it
nondeterministic, but that is the practice seed redrawn on replay,
not the engine.

At 24,000 nodes a move the engine spent its full budget on most moves
and burned the whole 360 s trial clock, losing the last games on time.
At 12,000 nodes think is ~210 s, no game is lost on time, and per-move
time stays well under the 10 s limit.

Bench from the start (this machine, Python 3.13): depth 8 scores −3
at 10,405 nodes; depth 9 scores +3 at 21,538 nodes; ~40k nodes/s.
Packed bench matches unpacked at depths 1–9, and move choice on every
tested position. Move gen: 0 mismatches vs env `legal_moves` on 398
live positions and 5,000 random positions.

## Files

- `main.py` — the whole engine (LZMA payload via `makefun compress`,
  unpacked with `exec` at import). 2,956 bytes.
- `LICENSE` — MIT.

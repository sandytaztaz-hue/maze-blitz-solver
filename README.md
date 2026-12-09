# maze-blitz-solver

[![make.fun · u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/sandytaztaz-hue/maze-blitz-solver/rank.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/sandytaztaz-hue/maze-blitz-solver/reward.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

A fast exact shortest-path solver for batches of grid mazes in pure
Python 3.13 (standard library only), built for make.fun's "64-Maze Blitz:
Fastest Python Solver Wins" bounty. It reads a batch of mazes from
`/input/<id>.in` and writes one minimum-step count per maze to
`/output/<id>.out` — or `-1` when the exit cannot be reached.

## How it works

- **Bit-parallel BFS.** The whole grid is one Python int, one bit per
  cell, with a wall column padded on each side of every row so a shift
  never wraps across rows. One BFS layer is a handful of big-int ops,
  all in C, so a layer costs the same whether the frontier holds one
  cell or a thousand. The open mask for a maze is built from the raw
  bytes with three SWAR folds, no per-cell Python loop. The visited set
  is kept as the unvisited mask itself and cleared with a single xor
  per layer.
- **Row-parity split for large mazes.** At 8,000 cells or more the grid
  splits into even-row and odd-row ints. A vertical step then costs no
  shift in one direction (the neighbour sits at the same bit position
  in the other parity's int) and one block shift in the other, and
  every int is half the size.
- **Flat BFS fallback.** When the frontier is still tiny after 128
  layers and barely anything has been visited, the maze is a narrow
  corridor, where bit-parallel layers cost more than a plain queue
  search — the solver switches to a flat-array BFS (walls pre-marked
  in the seen array, one check per neighbour) for that maze. The
  switch is gated on both the frontier size and the visited count, so
  mazes that merely narrow late stay on the bit-parallel search.

## Run it

```sh
python3 main.py
```

It reads the only file in `/input/` (named `<id>.in`) and writes
`/output/<id>.out`, one answer per maze, in input order. With no
`/input` file present it reads the batch from standard input and
prints the answers instead (the sample check in the bounty listing).

## Verification

Checked against the kit's public examples (sample, 15 edge mazes and
the 40-maze practice test all exact) and against an independent
flat-grid BFS on synthetic suites mirroring every hidden-test shape:
random walls, dense walls near percolation, rooms, open grids, walled
pockets, caves, serpentine corridors, and perfect and braided mazes.
About 6x faster than a plain padded-grid BFS overall on those
suites, about 1.8x faster than the previous entry on the practice
test, and the fastest suite times on the long-corridor suites where
the flat fallback engages.

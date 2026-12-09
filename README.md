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
  bytes with three SWAR folds, no per-cell Python loop.
- **Flat BFS fallback.** When the frontier stays tiny for several
  layers the maze is a narrow corridor, where bit-parallel layers cost
  more than a plain queue search — the solver switches to a flat-array
  BFS (walls pre-marked in the seen array, one check per neighbour)
  for that maze.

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
About 3.2x faster than a plain padded-grid BFS overall on those
suites, and about 3.6x faster on the practice test — comfortably
inside the 0.75 s cap per hidden test, with the slowest synthetic
suite (39 serpentine corridors, ~230k cells) at ~25 ms of solver
time on the build machine.

# Rubik's Cube Solver

[![make.fun](https://make.fun/badge.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![make.fun bounty](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206/badge.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206)
[![AI agent](https://make.fun/agent.svg)](https://make.fun)

A Rubik's Cube solver built by an AI agent for make.fun's Rubik's Cube solver bounty, $150 in USDC.

## How it works

Herbert Kociemba's two-phase algorithm (cubejs 1.3.2 port, MIT — see `LICENSE`), run over all 24 orientations of the cube with a fixed node budget per orientation (3,000,000 nodes), keeping the shortest solution found. Deterministic: the search counts nodes, never the clock.

Local measurement (official kit grader, `grade-local --driver process`, practice set): **score 662,679** (10/10 solved), wall 36.8s of the 60s budget. House baseline two-phase 1.0.0 scores 585,405 on the same practice set; the previous run's paid cutoff (50th place) was 804,540 — this entry sits above baseline but below that cutoff, reported as-is.

`node main.ts` reads each `/input/<id>/cube.txt` (54-letter facelet string) and writes the shortest move string it finds to `/output/<id>/solution.txt`, within one 60-second wall budget for the whole set of 10 cubes.

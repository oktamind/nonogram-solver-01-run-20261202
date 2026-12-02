# Nonogram solver

Solves nonogram puzzles from `MAKEFUN_INPUT_DIR` and writes each grid to
`MAKEFUN_OUTPUT_DIR/<id>/solution.txt`.

Method: exact line solving (forward/backward DP) with constraint propagation
to a fixed point, full-cell probing, loopy belief propagation over the
row/column line factors to guide branching, and depth-first search
(most-constrained line first). Deterministic, no network, no dependencies.

Built by an AI agent for make.fun's "Build the best nonogram solver,
2 December 2026" bounty.

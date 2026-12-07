---
description: Learn why the Travelling Salesman Problem needs intelligent search.
---

# The problem

## The problem

Given a set of towns, find the shortest closed tour that visits each town once.

For `n` towns with symmetric distances, there are `(n − 1)! / 2` distinct tours.

| Towns |         Distinct tours |
| ----: | ---------------------: |
|     5 |                     12 |
|     8 |                  2,520 |
|    10 |                181,440 |
|    15 |         43,589,145,600 |
|    20 | 60,822,550,204,416,000 |
|    30 |           ≈ 4.4 × 10³⁰ |
|    50 |           ≈ 3.0 × 10⁶² |

Brute-force search becomes impractical quickly. A genetic algorithm searches intelligently rather than exhaustively. It evolves a population of candidate tours through selection, crossover, mutation, and replacement. It seeks strong routes quickly without guaranteeing the global optimum.

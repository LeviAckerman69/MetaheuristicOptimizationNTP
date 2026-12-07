---
description: >-
  Understand the representation, selection, crossover, mutation, and replacement
  strategy.
---

# Genetic algorithm

## Genetic algorithm

### Representation and fitness

A solution is a permutation of town indices. It represents a closed tour that returns to its starting town.

Fitness is the total Euclidean distance between towns. Lower fitness is better.

### Evolution loop

The algorithm uses steady-state evolution. Every step creates one child and replaces the worst solution. The population remains sorted, so its best route stays at index `0`.

```
1. Select parent A by tournament selection.
2. Select parent B, excluding parent A.
3. Apply a selected crossover operator.
4. Apply a selected mutation operator.
5. Insert the result in sorted order.
6. Remove the worst solution and record the step.
```

Tournament size is `min(5, N)` for parent A and `min(5, N - 1)` for parent B. Operators are selected uniformly from enabled options.

### Crossover operators

| Operator                         | Description                                                                   |
| -------------------------------- | ----------------------------------------------------------------------------- |
| Partially Mapped Crossover (PMX) | Copies a segment from parent A and resolves duplicates using mapped values.   |
| Cycle Crossover (CX)             | Takes one position cycle from parent A and remaining positions from parent B. |
| Order Crossover (OX)             | Copies a segment from parent A, then fills missing towns in parent B's order. |

### Mutation operators

| Operator  | Description                                                          |
| --------- | -------------------------------------------------------------------- |
| Swap      | Exchanges two random towns.                                          |
| Insert    | Moves a random town to another position.                             |
| Inversion | Reverses a segment containing 20% of towns, with a minimum of three. |
| Scramble  | Shuffles a segment containing 20% of towns, with a minimum of three. |

Continuous evolution uses short work batches and pauses briefly between them. This keeps the UI responsive.

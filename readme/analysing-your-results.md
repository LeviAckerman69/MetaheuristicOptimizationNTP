---
description: Measure crossover, mutation, and best-route improvements.
---

# Analysing your results

## Analysing your results

Smaller fitness values mean shorter routes.

| Measure                                        | Formula                                                  |
| ---------------------------------------------- | -------------------------------------------------------- |
| Crossover improvement versus the better parent | `min(ParentAFitness, ParentBFitness) − CrossoverFitness` |
| Mutation improvement                           | `CrossoverFitness − MutationFitness`                     |
| Actual best-route improvement                  | `BestFitnessBefore − BestFitnessAfter`                   |

Keep negative crossover and mutation differences. They record outcomes that made a child worse.

Include unsuccessful steps in attempt counts and success rates. These measures report observed results. They do not prove an operator is always superior.

### Query the SQLite log

Copy `tsp.db` somewhere safe. Then inspect it with a SQLite tool such as DB Browser for SQLite.

```sql
SELECT CrossoverAlgorithm,
       COUNT(*) AS Attempts,
       AVG(OffspringSurvived) AS SurvivalRate,
       AVG(MIN(ParentAFitness, ParentBFitness) - CrossoverFitness) AS AvgGainVsBetterParent
FROM EvolutionSteps
GROUP BY CrossoverAlgorithm
ORDER BY SurvivalRate DESC;
```

```sql
SELECT MutationAlgorithm,
       COUNT(*) AS Attempts,
       AVG(CrossoverFitness - MutationFitness) AS AvgMutationGain,
       SUM(BestFitnessBefore - BestFitnessAfter) AS TotalBestRouteImprovement
FROM EvolutionSteps
GROUP BY MutationAlgorithm
ORDER BY AvgMutationGain DESC;
```

A negative average gain is not a bug. It can be the expected cost of a disruptive operator that occasionally delivers a valuable improvement.

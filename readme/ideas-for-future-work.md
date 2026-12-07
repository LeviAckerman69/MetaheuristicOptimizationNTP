---
description: Potential improvements for the optimizer and application.
---

# Ideas for future work

## Ideas for future work

* **More operators:** Edge Recombination crossover, Or-opt and 3-opt moves, and configurable tournament or segment sizes.
* **A hybrid approach:** Run a short 2-opt local search on each child before replacement.
* **Adaptive operator selection:** Weight operators using their logged success rates.
* **Diversity management:** Reject duplicate routes or normalize rotations and reflections.
* **Background evolution:** Move large runs off the UI thread.
* **Convergence charts and CSV export:** Add both to run history.
* **Known-optimum benchmarks:** Load standard TSP instances and compare against published optima.

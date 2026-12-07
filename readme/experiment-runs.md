---
description: Save, review, and analyse reproducible optimization runs.
---

# Experiment runs

## Experiment runs

### Save a run

Create a population, evolve it, and stop evolution. While logged in, select **Runs → Save current run…**.

Enter a name and optional notes. The saved summary includes the owner, population creation time, and initial and current best distances.

Creating a population starts a new experiment. Stopping and resuming continues it. Changing town coordinates, adding towns, or removing towns clears it.

Each save creates an independent snapshot. Saving again never overwrites an earlier run.

### Run contents

A saved run includes:

* Every completed evolution step since population creation.
* A town snapshot with IDs, names, and coordinates.
* A PNG preview of the best route.
* Initial and final best distances, owner, creation time, and notes.

Manual and continuous evolution steps both enter the log. Steps remain in memory until saving.

Each step stores:

* Parent IDs, permutations, and fitness values.
* Crossover and mutation names, permutations, and fitness values.
* Best fitness before and after replacement, plus the survival outcome.

Permutations use comma-separated, zero-based town indices. `TownSnapshot` stores the corresponding IDs, names, and coordinates as JSON. Historical data stays interpretable after towns change.

New saves store the best-route preview in `ExperimentRuns.RoutePreview`. The preview keeps town labels and remains unchanged after later edits.

Older runs may show **No route preview was saved**.

### Run history

Open **Runs → Run history…** while logged in. It only shows the current user's runs.

Sort by newest, oldest, name, or final distance. Filter by name, inclusive date range, and maximum final distance. Select **Apply / Refresh** to run filters. Select **Clear filters** to restore all runs.

You can rename a run, edit its notes, inspect evolution steps, open **Route preview**, or delete it. Recorded distances and steps never change when editing a run. Deleting a run also deletes its recorded steps.

Closing the window or choosing another run discards unsaved name and note edits. A username change appears after refreshing the history.

**Improvement (%)** is `(initial - final) / initial × 100`. It shows **N/A** when the initial distance is zero. The value is calculated on demand.

### Analyse results

Smaller route distance means better fitness.

* **Crossover improvement:** `min(ParentAFitness, ParentBFitness) - CrossoverFitness`
* **Mutation improvement:** `CrossoverFitness - MutationFitness`
* **Best-route improvement:** `BestFitnessBefore - BestFitnessAfter`

Keep negative values when analysing attempts. They show worse outcomes. These metrics describe observed results, not inherent algorithm quality.

Include unsuccessful steps when calculating attempts and success rates.

{% hint style="warning" %}
Runs saved before step logging and town snapshots cannot reconstruct their earlier history.
{% endhint %}

{% hint style="info" %}
The **Owner** column reads the current username. It is not a historical username snapshot.
{% endhint %}

---
description: Save, review, and analyse reproducible optimization runs.
---

# Experiment runs

## Experiment runs

### Save a run

Create a population, evolve it, and stop evolution. While logged in, select **Runs → Save current run…**.

Each save creates an independent snapshot. Creating a new population starts a new experiment. Changing towns clears the current experiment.

Stopping and resuming retains the experiment. Saving again never overwrites an earlier run.

### Run contents

A saved run includes:

* A complete evolution log since population creation.
* A town snapshot with IDs, names, and coordinates.
* A PNG preview of the best route.
* Initial and final best distances, owner, creation time, and notes.

Each evolution step stores parent permutations and fitness, selected operators, child results, best fitness before and after, and whether the offspring survived replacement.

New saves store the best-route preview in `ExperimentRuns.RoutePreview`. The preview keeps town labels and remains unchanged after later edits.

### Run history

Open **Runs → Run history…** while logged in. You can sort by date, name, or final distance. Filter by name, inclusive date range, or maximum final distance.

You can rename a run, edit its notes, inspect evolution steps, view its route preview, or delete it. Deleting a run also deletes its recorded steps.

Closing the window or choosing another run discards unsaved name and note edits. A username change appears after refreshing the history.

### Analyse results

Smaller route distance means better fitness.

* **Crossover improvement:** `min(ParentAFitness, ParentBFitness) - CrossoverFitness`
* **Mutation improvement:** `CrossoverFitness - MutationFitness`
* **Best-route improvement:** `BestFitnessBefore - BestFitnessAfter`

Keep negative values when analysing attempts. They show worse outcomes. These metrics describe observed results, not inherent algorithm quality.

{% hint style="warning" %}
Runs saved before step logging and town snapshots cannot reconstruct their earlier history.
{% endhint %}

{% hint style="info" %}
The **Owner** column reads the current username. It is not a historical username snapshot.
{% endhint %}

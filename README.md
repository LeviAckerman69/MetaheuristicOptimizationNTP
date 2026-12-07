---
description: >-
  A Windows application for exploring the Travelling Salesman Problem with a
  genetic algorithm.
---

# MetaheuristicOptimizationNTP

## MetaheuristicOptimizationNTP

> Scatter towns across the canvas. Then evolve a shorter route home.

Build TSP problems, watch routes improve, and inspect every saved experiment. The application uses a genetic algorithm built with C#, WPF, and MVVM.

### What you can do

<table data-view="cards"><thead><tr><th>Explore</th><th data-card-target data-type="content-ref">Guide</th></tr></thead><tbody><tr><td>Create a map, seed routes, and evolve a solution.</td><td><a href="readme/use-the-application.md">use-the-application.md</a></td></tr><tr><td>Understand selection, crossover, mutation, and survival.</td><td><a href="readme/genetic-algorithm.md">genetic-algorithm.md</a></td></tr><tr><td>Save evidence and compare operator outcomes.</td><td><a href="readme/experiment-runs.md">experiment-runs.md</a></td></tr></tbody></table>

### Start here

Use the guides below to install the application, create a problem, run an experiment, and understand the algorithm.

{% hint style="info" %}
Routes minimize Euclidean distance measured in canvas pixels. Lower fitness values are better.
{% endhint %}

{% content-ref url="readme/getting-started.md" %}
[getting-started.md](readme/getting-started.md)
{% endcontent-ref %}

{% content-ref url="readme/use-the-application.md" %}
[use-the-application.md](readme/use-the-application.md)
{% endcontent-ref %}

{% content-ref url="readme/genetic-algorithm.md" %}
[genetic-algorithm.md](readme/genetic-algorithm.md)
{% endcontent-ref %}

{% content-ref url="readme/experiment-runs.md" %}
[experiment-runs.md](readme/experiment-runs.md)
{% endcontent-ref %}

{% content-ref url="readme/accounts-and-data.md" %}
[accounts-and-data.md](readme/accounts-and-data.md)
{% endcontent-ref %}

{% content-ref url="readme/architecture-and-limitations.md" %}
[architecture-and-limitations.md](readme/architecture-and-limitations.md)
{% endcontent-ref %}

### Database migrations

The application applies EF Core migrations on startup instead of using `EnsureCreated`. Existing towns and accounts are preserved. Before upgrading a database created by an older version, the application makes a one-time SQLite backup beside it: `tsp.db.before-migrations.bak`. The initial migration accepts the existing `Towns` and `Users` tables without recreating them.

To add a future schema change from the repository folder:

```powershell
dotnet tool restore
dotnet ef migrations add DescribeYourChange --project MetaheuristicOptimizationNTP.csproj --output-dir Database/Migrations
```

Restart the application to apply the migration. Do not use `EnsureCreated` alongside migrations.

### Saving experiment runs

Create a population, evolve it, and stop evolution. Log in and choose **Runs → Save current run…**. Enter a name and optional notes. The saved summary includes the owner, population creation time, initial best distance, and current best distance. Creating a new population starts a new experiment; stopping and resuming evolution continues the same experiment. Changing town coordinates or adding/removing towns clears the current population and experiment.

Each saved run includes all completed evolution steps since population creation, including steps performed manually and during continuous evolution. Steps remain in memory until **Save current run** saves the run and its complete log together. Stop/resume keeps the log; creating a new population or changing the problem clears it. Saving again creates an independent snapshot.

Each step records both parent IDs, permutations and fitness; the crossover name, resulting permutation and fitness; the mutation name, resulting permutation and fitness; the population's best fitness before and after the step; and whether the offspring survived replacement. Permutations contain comma-separated, zero-based town indices. A JSON text column on the run preserves those indices' town IDs, names and coordinates, so later town edits/deletions do not change historical data. This is database storage, not a separate JSON file.

For reports, smaller fitness (route distance) is better:

* Crossover improvement versus the better parent: `min(ParentAFitness, ParentBFitness) - CrossoverFitness`.
* Mutation improvement: `CrossoverFitness - MutationFitness`.
* Actual best-route improvement for the crossover/mutation pair: `BestFitnessBefore - BestFitnessAfter`.

Keep negative crossover/mutation differences: these represent worse results. Include unsuccessful steps when calculating attempt counts and success rates. These measures describe observed outcomes; they do not prove that an algorithm is inherently superior across different problems or run conditions. Previously saved runs have no step log or town snapshot; their history cannot be reconstructed.

Deleting a run deletes its steps. Deleting an account also deletes its saved runs and their steps. Open **Runs → Run history…** while logged in to view your saved runs. Select a run to edit its name and notes, inspect its evolution steps, or delete it with confirmation. Recorded distances and steps remain unchanged when editing descriptions. Closing or selecting another run discards unsaved edits.

History supports sorting by date, name and final distance in either direction. Filter by name, inclusive start/end dates and maximum final distance, then choose **Apply / Refresh**. **Clear filters** restores all your runs. Improvement (%) is calculated as `(initial - final) / initial * 100`, or N/A when the initial distance is zero; it is not stored as a separate editable database value.

The **Owner** column looks up the username from `Users` through the run's `UserId` relationship. Refreshing history after a username change displays the updated name.

New saves include a PNG of the run's best route in the `ExperimentRuns.RoutePreview` BLOB column. Select a run in history and open **Route preview** to view the image read from the database. The saved preview includes town labels and stays unchanged when the live problem is edited. Older runs without an image show a "No route preview was saved" message.

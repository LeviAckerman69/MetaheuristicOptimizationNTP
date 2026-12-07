---
description: >-
  A Windows application for exploring the Travelling Salesman Problem with a
  genetic algorithm.
---

# MetaheuristicOptimizationNTP

## MetaheuristicOptimizationNTP

> Scatter towns across the canvas. Then evolve a shorter route home.

Build TSP problems, watch routes improve, and inspect every saved experiment. The application uses a genetic algorithm built with C#, WPF, and MVVM.

### The problem

The Travelling Salesman Problem asks for the shortest closed tour.\
It must visit every town exactly once.

Exhaustive search grows too quickly for practical use. This application uses a genetic algorithm to find strong routes quickly. It does not guarantee the global optimum.

For `n` towns with symmetric distances, there are `(n − 1)! / 2` distinct tours.

| Towns |         Distinct tours |
| ----: | ---------------------: |
|     5 |                     12 |
|    10 |                181,440 |
|    20 | 60,822,550,204,416,000 |
|    50 |           ≈ 3.0 × 10⁶² |

### Features

* Create, move, and remove towns on an interactive canvas.
* Configure tournament selection, PMX, CX, OX, and four mutation operators.
* Evolve routes continuously or one step at a time.
* Inspect every population member on the canvas.
* Save complete experiment logs, town snapshots, and route previews.
* Manage saved runs and local user accounts.

### What you can do

<table data-view="cards"><thead><tr><th>Explore</th><th data-card-target data-type="content-ref">Guide</th></tr></thead><tbody><tr><td>Create a map, seed routes, and evolve a solution.</td><td><a href="readme/a-tour-of-the-application.md">a-tour-of-the-application.md</a></td></tr><tr><td>Understand selection, crossover, mutation, and survival.</td><td><a href="readme/the-algorithm-in-depth.md">the-algorithm-in-depth.md</a></td></tr><tr><td>Save evidence and compare operator outcomes.</td><td><a href="readme/experiment-runs.md">experiment-runs.md</a></td></tr></tbody></table>

### Start here

Use the guides below to install the application, create a problem, run an experiment, and understand the algorithm.

{% hint style="info" %}
Routes minimize Euclidean distance measured in canvas pixels. Lower fitness values are better.
{% endhint %}

{% content-ref url="readme/getting-started.md" %}
[getting-started.md](readme/getting-started.md)
{% endcontent-ref %}

{% content-ref url="readme/a-tour-of-the-application.md" %}
[a-tour-of-the-application.md](readme/a-tour-of-the-application.md)
{% endcontent-ref %}

{% content-ref url="readme/the-algorithm-in-depth.md" %}
[the-algorithm-in-depth.md](readme/the-algorithm-in-depth.md)
{% endcontent-ref %}

{% content-ref url="readme/experiment-runs.md" %}
[experiment-runs.md](readme/experiment-runs.md)
{% endcontent-ref %}

{% content-ref url="readme/accounts.md" %}
[accounts.md](readme/accounts.md)
{% endcontent-ref %}

{% content-ref url="readme/architecture.md" %}
[architecture.md](readme/architecture.md)
{% endcontent-ref %}

### Technology

| Area               | Technology                                                  |
| ------------------ | ----------------------------------------------------------- |
| Language / runtime | C# (`LangVersion` preview), .NET 10 (`net10.0-windows`)     |
| UI                 | WPF and CommunityToolkit.Mvvm 8.4.2                         |
| Persistence        | Entity Framework Core 10, SQLite, and code-first migrations |
| Other packages     | WPF-UI 4.3.0, ASP.NET Core Identity EF, and SQLitePCLRaw    |
| Tooling            | `dotnet-ef` 10.0.10                                         |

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

### Technology

The application targets `.NET 10` on Windows. It uses WPF, MVVM, EF Core, and SQLite.

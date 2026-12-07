---
description: Explore the project structure and implementation design.
---

# Architecture

## Architecture

### Project structure

```
MetaheuristicOptimizationNTP/
├── App.xaml / App.xaml.cs         Application entry point
├── Components/TownDisplay.cs      Canvas rendering and mouse input
├── Database/                      SQLite configuration, context, migrations
├── Helper/                        Selection, previews, and option helpers
├── Services/AuthenticationService.cs
├── Structures/                    Entities, population, solutions, operators
├── View/                          XAML windows and dialogs
└── ViewModel/                     Main partial view model and dialogs
```

Views use XAML with minimal code-behind. View models use `ObservableObject`, `ObservableValidator`, and `[RelayCommand]` from CommunityToolkit.Mvvm.

`MainViewModel` is split into partial classes by concern. These include optimization, towns, runs, authentication, configuration, and canvas editing.

### Design choices

* **Operators as data:** `AlgorithmOption<T>` binds a name, enabled state, and delegate.
* **Edit-on-a-copy configuration:** **Cancel** never changes live settings.
* **Custom-drawn canvas:** `TownDisplay` renders towns and routes directly.
* **Defensive persistence:** failed writes roll back in-memory changes.
* **Reproducible history:** town snapshots and raw permutations preserve past runs.

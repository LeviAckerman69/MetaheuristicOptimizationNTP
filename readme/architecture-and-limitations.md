---
description: Explore the project structure, MVVM design, and current constraints.
---

# Architecture and limitations

## Architecture and limitations

### Project structure

```
MetaheuristicOptimizationNTP/
├── App.xaml / App.xaml.cs  Application entry point
├── Components/     Canvas rendering and input
├── Database/       SQLite configuration, EF Core context, and migrations
├── Helper/         Selection, previews, and algorithm option helpers
├── Services/       Authentication
├── Structures/     TSP entities, population, solutions, and operators
├── View/           XAML windows and dialogs
└── ViewModel/      MVVM view models and application behavior
```

Views use XAML with minimal code-behind. View models use `ObservableObject`, `ObservableValidator`, and `[RelayCommand]` from CommunityToolkit.Mvvm.

`MainViewModel` is split into partial classes by concern. These include optimization, towns, runs, authentication, configuration, and canvas editing.

### Design choices

* **Operators as data:** `AlgorithmOption<T>` binds a name, enabled state, and delegate.
* **Safe configuration:** dialogs edit copies until **Confirm** applies the changes.
* **Defensive persistence:** failed writes roll back the in-memory update.
* **Reproducible runs:** town snapshots preserve historical route meaning.

### Known limitations

* Distances are measured in canvas pixels. They have no real-world unit.
* Tournament size and mutation segment length are fixed.
* Every child is mutated and replacement always removes the worst solution.
* Enabled operators have equal selection probability.
* Duplicate and equivalent routes are not removed.
* Large populations or town counts can reduce responsiveness.
* Evolution logs grow quickly and remain in memory until a run is saved.
* The application is Windows-only because it uses WPF.

{% hint style="warning" %}
Password hashing uses a single SHA-256 pass with a salt and recovered pepper. Use PBKDF2 or Argon2 for production software.
{% endhint %}

---
description: Review the runtime, UI, persistence, packages, and tooling.
---

# Tech stack

| Area               | Technology                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| Language / runtime | C# (`LangVersion` preview), .NET 10 (`net10.0-windows`)                                                |
| UI                 | WPF, MVVM via [CommunityToolkit.Mvvm](https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/) 8.4.2 |
| Persistence        | Entity Framework Core 10 with SQLite and code-first migrations                                         |
| Other packages     | WPF-UI 4.3.0, Microsoft.AspNetCore.Identity.EntityFrameworkCore, SQLitePCLRaw                          |
| Tooling            | `dotnet-ef` 10.0.10, configured in `dotnet-tools.json`                                                 |

### Runtime and application model

The project targets `net10.0-windows`. It therefore runs on Windows only.

WPF provides the desktop UI. The application uses MVVM to separate XAML views from state and commands. `CommunityToolkit.Mvvm` supplies observable properties, validation, and relay commands.

`MainViewModel` is a partial class split by concern. Separate files cover optimisation, towns, accounts, configuration, runs, and canvas editing. This keeps the main workflow discoverable without duplicating application state.

### UI and visualisation

`TownDisplay` is a custom WPF `FrameworkElement`. It draws towns and the selected route directly on the canvas. It also handles mouse input for adding, moving, and removing towns.

[WPF-UI](https://wpfui.lepo.co/) provides the application's Windows-style controls and visual components. The UI updates the displayed route during evolution while preserving a responsive window.

### Data storage

Entity Framework Core 10 uses SQLite through a code-first model. The local database stores towns, accounts, saved runs, and evolution-step logs.

The database is created in the user's local application data directory:

```
%LOCALAPPDATA%\MetaheuristicOptimizationNTP\tsp.db
```

Migrations run automatically at startup. Before upgrading an older database, the application creates a one-time backup named `tsp.db.before-migrations.bak`.

`Microsoft.AspNetCore.Identity.EntityFrameworkCore` supports the account-related persistence model. `SQLitePCLRaw` provides the SQLite native-library layer required by the database provider.

### Development tooling

The repository pins the Entity Framework command-line tools in `dotnet-tools.json`. Restore them before creating or applying migrations:

```powershell
dotnet tool restore
```

Create a migration from the repository root:

```powershell
dotnet ef migrations add DescribeYourChange --project MetaheuristicOptimizationNTP.csproj --output-dir Database/Migrations
```

Run the application with the .NET SDK:

```powershell
dotnet run --project MetaheuristicOptimizationNTP.csproj
```

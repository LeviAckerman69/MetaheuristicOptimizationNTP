---
description: Understand local SQLite storage, migrations, and the data model.
---

# Database and migrations

## Database and migrations

The application applies EF Core migrations at startup. It does not use `EnsureCreated`.

Existing towns and accounts are preserved. Before upgrading an older database, the application creates a one-time backup beside the database: `tsp.db.before-migrations.bak`.

The initial migration accepts existing `Towns` and `Users` tables without recreating them.

### Schema

```mermaid
erDiagram
    Users ||--o{ ExperimentRuns : owns
    ExperimentRuns ||--o{ EvolutionSteps : logs

    Towns {
        guid Id
        string Name
        double X
        double Y
    }
    Users {
        guid Id
        string Name
        string PasswordHash
    }
    ExperimentRuns {
        guid Id
        guid UserId
        string Name
        datetime StartedAt
        double InitialBestDistance
        double FinalBestDistance
        string Notes
        string TownSnapshot
        blob RoutePreview
    }
    EvolutionSteps {
        guid Id
        guid ExperimentRunId
        int StepNumber
        string CrossoverAlgorithm
        string MutationAlgorithm
        double BestFitnessBefore
        double BestFitnessAfter
        bool OffspringSurvived
    }
```

The diagram omits per-step parent and child permutations and fitness values. Migrations are `InitialDatabase`, `AddExperimentRuns`, `AddEvolutionSteps`, and `AddRunRoutePreview`.

### Add a schema change

```powershell
dotnet tool restore
dotnet ef migrations add DescribeYourChange --project MetaheuristicOptimizationNTP.csproj --output-dir Database/Migrations
```

Restart the application to apply the migration. Do not use `EnsureCreated` alongside migrations.

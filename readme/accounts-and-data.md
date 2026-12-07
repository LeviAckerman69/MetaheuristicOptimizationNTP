---
description: Manage user accounts, local data, and database migrations.
---

# Accounts and data

## Accounts and data

### Accounts

Use **User → Register…** to create an account. Usernames are stored in lowercase and must contain 5–60 characters.

Use **User → Login / Logout** to manage the active session. The status bar shows the signed-in user. **User → My account…** lets you change your username or password, or permanently delete your account.

Saving and browsing runs requires a signed-in user. Run history only shows the current user's runs.

{% hint style="warning" %}
Deleting an account permanently deletes its saved runs and their evolution steps.
{% endhint %}

### Database and migrations

The application applies Entity Framework Core migrations on startup. It does not use `EnsureCreated`.

Before upgrading an older database, the application creates a one-time backup beside the database:

```
tsp.db.before-migrations.bak
```

| Table            | Purpose                                                       |
| ---------------- | ------------------------------------------------------------- |
| `Towns`          | Defines the current TSP problem.                              |
| `Users`          | Stores accounts.                                              |
| `ExperimentRuns` | Stores saved runs, notes, town snapshots, and route previews. |
| `EvolutionSteps` | Stores individual steps for a saved run.                      |

The database lives at `%LOCALAPPDATA%\MetaheuristicOptimizationNTP\tsp.db`. The initial migration accepts existing `Towns` and `Users` tables without recreating them.

### Add a migration

{% code title="PowerShell" %}
```powershell
dotnet tool restore
dotnet ef migrations add DescribeYourChange --project MetaheuristicOptimizationNTP.csproj --output-dir Database/Migrations
```
{% endcode %}

Restart the application to apply the migration. Do not use `EnsureCreated` alongside migrations.

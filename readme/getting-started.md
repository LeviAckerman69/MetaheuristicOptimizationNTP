---
description: Install and run MetaheuristicOptimizationNTP on Windows.
---

# Getting started

## Getting started

### Requirements

* Windows, because the application uses WPF.
* [.NET 10 SDK](https://dotnet.microsoft.com/download).
* Visual Studio or JetBrains Rider, optionally.

### Build and run

{% code title="PowerShell" lineNumbers="true" %}
```powershell
git clone https://github.com/LeviAckerman69/MetaheuristicOptimizationNTP.git
cd MetaheuristicOptimizationNTP
dotnet run --project MetaheuristicOptimizationNTP.csproj
```
{% endcode %}

You can also open `MetaheuristicOptimizationNTP.slnx` in Visual Studio and press **F5**.

On first launch, the application creates its database and applies migrations automatically.

{% hint style="info" %}
**Local database:** `%LOCALAPPDATA%\MetaheuristicOptimizationNTP\tsp.db`
{% endhint %}

```
%LOCALAPPDATA%\MetaheuristicOptimizationNTP\tsp.db
```

{% hint style="info" %}
The project targets `net10.0-windows`. It cannot run on macOS or Linux.
{% endhint %}

{% hint style="warning" %}
If `dotnet run` cannot find an SDK, install the .NET 10 SDK. A runtime alone is insufficient.
{% endhint %}

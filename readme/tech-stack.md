---
description: Review the runtime, UI, persistence, packages, and tooling.
---

# Tech stack

## Tech stack

| Area               | Technology                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| Language / runtime | C# (`LangVersion` preview), .NET 10 (`net10.0-windows`)                                                |
| UI                 | WPF, MVVM via [CommunityToolkit.Mvvm](https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/) 8.4.2 |
| Persistence        | Entity Framework Core 10 with SQLite and code-first migrations                                         |
| Other packages     | WPF-UI 4.3.0, Microsoft.AspNetCore.Identity.EntityFrameworkCore, SQLitePCLRaw                          |
| Tooling            | `dotnet-ef` 10.0.10, configured in `dotnet-tools.json`                                                 |

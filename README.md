# GM Campaign Manager

Collaborative knowledge base with role-based access.
Built for tabletop RPG campaigns: the game master sees everything, players see only what is shared with them.

> Work in progress. Live demo, screenshots and full documentation will be added before release.

## Tech stack

- **Now:** C# / .NET 10, ASP.NET Core Web API, SQL Server 2022 (Docker), Serilog
- **Planned:** EF Core 10, ASP.NET Core Identity + JWT, FluentValidation, xUnit + Testcontainers, Angular, GitHub Actions, Azure

## Solution structure

| Project | Responsibility |
|---|---|
| `GmManager.Api` | HTTP layer: controllers, middleware, dependency injection setup |
| `GmManager.Core` | Domain: entities, services, business rules. Depends on nothing |
| `GmManager.Infrastructure` | Data access: EF Core `DbContext`, configurations, migrations |
| `GmManager.Tests` | Unit and integration tests |

Dependencies point inward: `Api → Core, Infrastructure` and `Infrastructure → Core`.

## Running locally

Prerequisites: [.NET 10 SDK](https://dotnet.microsoft.com/download), [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
cp .env.example .env                  # set your own SA password
docker compose up -d                  # SQL Server 2022 on localhost:1433
dotnet run --project GmManager.Api
```

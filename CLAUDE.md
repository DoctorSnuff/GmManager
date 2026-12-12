# GM Campaign Manager

Collaborative knowledge base with role-based access (tabletop RPG campaigns). Portfolio project, ASP.NET Core .NET 10.

## Commands

```bash
docker compose up -d                  # SQL Server 2022 (password in .env, see .env.example)
dotnet build GmManager.slnx
dotnet test GmManager.slnx
dotnet run --project GmManager.Api
```

## Structure

- `GmManager.Api` — controllers, middleware, DI setup (composition root)
- `GmManager.Core` — entities, services, business rules; references nothing
- `GmManager.Infrastructure` — EF Core DbContext, configurations, migrations; references Core
- `GmManager.Tests` — xUnit unit and integration tests

## Conventions

- Visibility is filtered in the database query, never after loading and never on the frontend.
- A record the user may not see returns **404, not 403**, so its existence is not revealed.
- The API returns DTOs, never EF entities. Players get DTOs without GM-only fields (e.g. `GmNotes`).
- Errors are returned as `ProblemDetails`.
- Secrets never go into `appsettings.json`: use `dotnet user-secrets` locally, environment settings in Azure.
- Code, comments, commits and docs in English.

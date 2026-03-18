# Project Structure

## Repository layout

```
lovematch/
├── docker-compose.yml          # Orchestrates app + SQL Server + volumes
├── WebApp/                     # The entire ASP.NET Core application
│   ├── Dockerfile
│   ├── WebApp.csproj
│   ├── Program.cs              # App entry point, DI registrations, middleware
│   ├── appsettings.json        # Production / Docker config
│   ├── appsettings.Development.json  # Local dev overrides (not in Docker image)
│   │
│   ├── Domain/                 # Core business layer — no infrastructure dependencies
│   │   ├── Entities/           # EF Core entity classes
│   │   ├── Enums/              # Shared enumerations
│   │   ├── Interfaces/         # Service + repository contracts
│   │   └── Seeders/            # DataSeeder — runs on every app startup
│   │
│   ├── Application/
│   │   └── Services/           # Business logic implementations
│   │
│   ├── Infrastructure/
│   │   ├── Data/               # AppDbContext + Fluent API configuration
│   │   ├── Migrations/         # EF Core migration files
│   │   └── Repositories/       # Generic Repository<T> implementation
│   │
│   ├── Controllers/
│   │   ├── API/                # REST API controllers (BaseApiController + 7 controllers)
│   │   └── Web/                # MVC web controllers (HomeController)
│   │
│   ├── Presentation/
│   │   ├── DTOs/               # Request and response data transfer objects
│   │   └── ViewModels/         # MVC view models (ErrorViewModel)
│   │
│   ├── Components/             # Blazor Server components
│   │   ├── App.razor           # Root Blazor component
│   │   ├── Routes.razor        # Client-side router
│   │   ├── _Imports.razor      # Global Blazor usings
│   │   ├── CustomAuthStateProvider.cs
│   │   └── Layout/
│   │       └── MainLayout.razor
│   │
│   ├── Areas/
│   │   └── Identity/           # Scaffolded ASP.NET Identity UI pages
│   │
│   └── wwwroot/                # Static assets (CSS, JS, images)
```

## Naming conventions

| Type | Convention | Example |
|------|-----------|---------|
| Entity classes | PascalCase noun | `UserProfile`, `GameInvite` |
| Interfaces | `I` prefix | `IProfileService`, `IRepository<T>` |
| Service implementations | No prefix | `ProfileService` |
| DTOs | Suffix `Request` or `Response` | `SendLikeRequest`, `MatchResponse` |
| Controllers | Suffix `Controller` | `ProfileController` |
| Enums | PascalCase | `AccountStatus.Approved` |

## Dependency flow

```
Controllers → Services (via interfaces) → DbContext (via EF Core)
                                        → Repository<T> (via IRepository<T>)
```

Controllers never touch `AppDbContext` directly. Services own all database interaction. This means every service is independently testable by mocking its interface.

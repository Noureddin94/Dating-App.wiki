# Getting Started

## Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9)
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
- [SQL Server Management Studio](https://aka.ms/ssmsfullsetup) (optional, for inspecting the database)

## Running with Docker (recommended)

This is the easiest way to run the full stack — app, database, and all.

```bash
git clone https://github.com/your-username/lovematch.git
cd lovematch
docker compose up --build
```

On first run Docker will:
1. Pull the SQL Server 2022 image
2. Build the .NET app image
3. Wait for SQL Server to be healthy
4. Apply all EF Core migrations automatically
5. Seed the database with roles, an admin user, and 4 test users

Once running:
- App: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger`
- SQL Server: `localhost,1433` (connect with SSMS using `sa` / `YourStrongPassword123!`)

To stop:
```bash
docker compose down
```

Data is persisted in a named Docker volume (`sqldata`) so your database survives container restarts. To wipe everything including the data:
```bash
docker compose down -v
```

## Running locally in Visual Studio

### 1. Configure the local connection string

Make sure `appsettings.Development.json` has your local SQL Server instance:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=YOUR_SERVER\\SQLEXPRESS;Initial Catalog=dating-app-v1;Integrated Security=True;Encrypt=True;TrustServerCertificate=True"
  }
}
```

Replace `YOUR_SERVER` with your machine name (e.g. `NOVA211`).

### 2. Apply migrations

Open PowerShell in the `WebApp` folder:

```powershell
$env:ASPNETCORE_ENVIRONMENT="Development"
dotnet ef database update --output-dir Infrastructure/Migrations
```

### 3. Run the project

Press **F5** in Visual Studio or:

```bash
dotnet run
```

The app will auto-migrate and seed the database on startup. Swagger is available at `/swagger` in both Development and Production environments.

## Adding a new migration

Whenever you change an entity or add a new one, create a migration:

```powershell
$env:ASPNETCORE_ENVIRONMENT="Development"
dotnet ef migrations add YourMigrationName --output-dir Infrastructure/Migrations
dotnet ef database update
```

In Docker, migrations are applied automatically on every `docker compose up`.

## Environment variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ASPNETCORE_ENVIRONMENT` | Runtime environment | `Production` |
| `ASPNETCORE_URLS` | Binding URL | `http://+:8080` |
| `ConnectionStrings__DefaultConnection` | Full SQL Server connection string | — |

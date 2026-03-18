# Docker Setup

## Services

The `docker-compose.yml` at the repo root defines two services and one named volume:

```
db      SQL Server 2022 — port 1433
webapp  ASP.NET Core app — port 8080
```

## docker-compose.yml explained

```yaml
services:

  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: datingapp-db
    environment:
      SA_PASSWORD: "YourStrongPassword123!"
      ACCEPT_EULA: "Y"
    ports:
      - "1433:1433"
    volumes:
      - sqldata:/var/opt/mssql          # data persists across restarts
    healthcheck:
      test: ["CMD-SHELL", "/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P 'YourStrongPassword123!' -Q 'SELECT 1' -No -C || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 20s                 # give SQL Server time to initialise

  webapp:
    build:
      context: ./WebApp
      dockerfile: Dockerfile
    container_name: datingapp-web
    ports:
      - "8080:8080"
    environment:
      ConnectionStrings__DefaultConnection: "Server=db,1433;Database=dating-app-v1;User Id=sa;Password=YourStrongPassword123!;TrustServerCertificate=True"
      ASPNETCORE_URLS: "http://+:8080"
      ASPNETCORE_ENVIRONMENT: "Development"
    depends_on:
      db:
        condition: service_healthy      # waits for healthcheck to pass

volumes:
  sqldata:                              # named volume survives docker compose down
```

## Dockerfile

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY *.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:9.0
WORKDIR /app
COPY --from=build /app/publish .
EXPOSE 8080
ENTRYPOINT ["dotnet", "WebApp.dll"]
```

Multi-stage build — the SDK image compiles the app, the smaller ASP.NET runtime image runs it. Final image contains no SDK or source code.

## .dockerignore

The `WebApp/.dockerignore` file prevents local build artifacts from being copied into the Docker build context:

```
bin/
obj/
.vs/
*.user
appsettings.Development.json
```

Without `.dockerignore`, the local `obj/` folder (containing Windows-built NuGet package assets) gets copied in and breaks the Linux build.

## Common commands

```bash
# Start everything (build if needed)
docker compose up --build

# Start in background
docker compose up -d --build

# View live logs
docker compose logs -f webapp

# Stop containers (keeps data volume)
docker compose down

# Stop and delete all data
docker compose down -v

# Rebuild just the app after code changes
docker compose up --build webapp

# Open a shell in the running app container
docker exec -it datingapp-web bash

# Open sqlcmd in the database container
docker exec -it datingapp-db /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "YourStrongPassword123!" -C
```

## Connecting SSMS to the Docker database

| Field | Value |
|-------|-------|
| Server name | `localhost,1433` |
| Authentication | SQL Server Authentication |
| Login | `sa` |
| Password | `YourStrongPassword123!` |
| Trust server certificate | checked |

## Data persistence

Database files are stored in the `sqldata` Docker volume at `/var/opt/mssql` inside the container. This survives `docker compose down` and `docker compose up` cycles. Only `docker compose down -v` destroys the volume and all data. On next startup the seeder re-creates all seed data.

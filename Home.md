# LoveMatch — Project Wiki

Welcome to the LoveMatch dating application wiki. This wiki covers everything you need to understand, run, and contribute to the project.

## Pages

| Page | Description |
|------|-------------|
| [Project Overview](Project-Overview) | What the app does, tech stack, architecture |
| [Getting Started](Getting-Started) | How to run the project locally and with Docker |
| [Project Structure](Project-Structure) | Folder layout and what lives where |
| [Domain & Entities](Domain-and-Entities) | Database schema, entity relationships |
| [API Reference](API-Reference) | All endpoints, request/response formats |
| [Services](Services) | Business logic layer documentation |
| [Authentication](Authentication) | Identity, JWT, roles and policies |
| [Docker Setup](Docker-Setup) | Docker Compose, volumes, health checks |
| [Database & Migrations](Database-and-Migrations) | EF Core migrations, seeding |
| [Real-time Features](Real-time-Features) | SignalR hubs — chat and game events |
| [Roadmap](Roadmap) | What's built, what's next |

## Quick Start

```bash
# Clone and run with Docker
git clone https://github.com/your-username/lovematch.git
cd lovematch
docker compose up --build
```

App: `http://localhost:8080`  
Swagger: `http://localhost:8080/swagger`

## Seeded Test Accounts

| Email | Password | Role |
|-------|----------|------|
| admin@datingapp.nl | Admin@1234! | Admin |
| emma@datingapp.nl | User@1234! | ApprovedUser |
| liam@datingapp.nl | User@1234! | ApprovedUser |
| sofia@datingapp.nl | User@1234! | ApprovedUser |
| noah@datingapp.nl | User@1234! | ApprovedUser |

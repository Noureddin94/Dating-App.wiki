<html>
<body>
<!--StartFragment--><html><head></head><body><h1>LoveMatch — Project Wiki</h1>
<p>Welcome to the LoveMatch dating application wiki. This wiki covers everything you need to understand, run, and contribute to the project.</p>
<h2>Pages</h2>

Page | Description
-- | --
Project Overview | What the app does, tech stack, architecture
Getting Started | How to run the project locally and with Docker
Project Structure | Folder layout and what lives where
Domain & Entities | Database schema, entity relationships
API Reference | All endpoints, request/response formats
Services | Business logic layer documentation
Authentication | Identity, JWT, roles and policies
Docker Setup | Docker Compose, volumes, health checks
Database & Migrations | EF Core migrations, seeding
Real-time Features | SignalR hubs — chat and game events
Roadmap | What's built, what's next

</body></html><!--EndFragment-->
</body>
</html># LoveMatch — Project Wiki

Welcome to the LoveMatch dating application wiki. This wiki covers everything you need to understand, run, and contribute to the project.

## Pages

| Page | Description |
|------|-------------|
| [[Project Overview](https://claude.ai/chat/Project-Overview)](Project-Overview) | What the app does, tech stack, architecture |
| [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) | How to run the project locally and with Docker |
| [[Project Structure](https://claude.ai/chat/Project-Structure)](Project-Structure) | Folder layout and what lives where |
| [[Domain & Entities](https://claude.ai/chat/Domain-and-Entities)](Domain-and-Entities) | Database schema, entity relationships |
| [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) | All endpoints, request/response formats |
| [[Services](https://claude.ai/chat/Services)](Services) | Business logic layer documentation |
| [[Authentication](https://claude.ai/chat/Authentication)](Authentication) | Identity, JWT, roles and policies |
| [[Docker Setup](https://claude.ai/chat/Docker-Setup)](Docker-Setup) | Docker Compose, volumes, health checks |
| [[Database & Migrations](https://claude.ai/chat/Database-and-Migrations)](Database-and-Migrations) | EF Core migrations, seeding |
| [[Real-time Features](https://claude.ai/chat/Real-time-Features)](Real-time-Features) | SignalR hubs — chat and game events |
| [[Roadmap](https://claude.ai/chat/Roadmap)](Roadmap) | What's built, what's next |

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
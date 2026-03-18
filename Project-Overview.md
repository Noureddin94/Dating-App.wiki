# Project Overview

## What is LoveMatch?

LoveMatch is a dating application built with ASP.NET Core 9. Users can browse profiles, like or dislike other users, match when interest is mutual, send messages, and play in-app games with other users — all without requiring a match first.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend framework | ASP.NET Core 9 |
| Language | C# 13 |
| Database | SQL Server 2022 |
| ORM | Entity Framework Core 9 |
| Authentication | ASP.NET Core Identity + JWT Bearer |
| Real-time | SignalR |
| Frontend | Blazor Server |
| API documentation | Swagger / Swashbuckle |
| Containerisation | Docker + Docker Compose |

## Architecture

The project follows a layered architecture within a single ASP.NET Core web application:

```
Presentation layer    Controllers/API, Blazor Components, DTOs
Application layer     Services (business logic)
Domain layer          Entities, Interfaces, Enums, Seeders
Infrastructure layer  EF Core DbContext, Repositories, Migrations
```

All layers live in one project (`WebApp.csproj`) which keeps the setup simple while still maintaining clear separation of concerns through namespaces and folder structure.

## Key Features

### For guests (no account required)
- Browse approved user profiles (read-only)
- Prompted to register when attempting any action (FR-1 to FR-6)

### For registered users
- Full profile with up to 6 images
- Like or dislike profiles — max 20 likes per day
- Mutual likes create a match automatically
- Unlimited messaging with matched users
- Up to 5 messages per day to unmatched users
- Send game invites to any approved user — no match required
- Accept or decline game invites
- In-game chat during active sessions
- Block and report other users

### For admins
- Dashboard to view all users
- Approve, reject, or suspend pending users
- Review and resolve reports

## User Account States

```
Register → Pending → Approved  (can use all features)
                  → Rejected   (notified, limited access)
                  → Suspended  (blocked from app)
                  → Deleted
```

Pending users have the same limitations as guest users until an admin approves them.

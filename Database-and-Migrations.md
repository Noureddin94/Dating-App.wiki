# Database & Migrations

## Overview

The project uses Entity Framework Core 9 with SQL Server. `AppDbContext` extends `IdentityDbContext<IdentityUser>` and adds all custom entities. All schema configuration is done through the Fluent API in `OnModelCreating` — no data annotations on entities.

## AppDbContext location

```
Infrastructure/Data/AppDbContext.cs
```

## Notable schema configurations

### Enums stored as strings
All enum properties are stored as `nvarchar` rather than integers. This makes the database readable without needing to look up enum values:

```csharp
e.Property(p => p.Status).HasConversion<string>();
```

### Unique indexes
| Table | Unique index | Purpose |
|-------|-------------|---------|
| Likes | (SenderId, ReceiverId) | One like/dislike per pair |
| Matches | (User1Id, User2Id) | No duplicate matches |
| Blocks | (BlockerId, BlockedId) | One block per pair |
| DailyActionCounts | (UserId, ActionType, Date) | One row per user per day per action |
| Conversations | MatchId | One conversation per match |
| UserProfiles | UserId | One profile per identity user |

### Check constraint on Messages
```sql
CONSTRAINT CK_Message_Context CHECK (
    (ConversationId IS NOT NULL AND GameSessionId IS NULL) OR
    (ConversationId IS NULL AND GameSessionId IS NOT NULL)
)
```

## Migrations

Migration files live in `Infrastructure/Migrations/`.

### Creating a migration

```powershell
# Always set environment so the local connection string is used
$env:ASPNETCORE_ENVIRONMENT="Development"
dotnet ef migrations add YourMigrationName --output-dir Infrastructure/Migrations
```

### Applying migrations locally

```powershell
$env:ASPNETCORE_ENVIRONMENT="Development"
dotnet ef database update
```

### Applying migrations in Docker

Migrations are applied automatically on every app startup via `MigrateAsync()` in `Program.cs`:

```csharp
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
await db.Database.MigrateAsync();
```

`MigrateAsync()` is idempotent — it checks `__EFMigrationsHistory` and only applies migrations that haven't run yet.

### Removing the last migration

```powershell
$env:ASPNETCORE_ENVIRONMENT="Development"
dotnet ef migrations remove
```

## Data seeding

`DataSeeder` in `Domain/Seeders/DataSeeder.cs` runs on every app startup after migrations. It is fully idempotent — each user is checked by email before creation, so re-running never creates duplicates.

### What gets seeded

| Data | Details |
|------|---------|
| Roles | `Admin`, `ApprovedUser` |
| Admin user | `admin@datingapp.nl` / `Admin@1234!` |
| Test users | 4 approved users with profiles (Emma, Liam, Sofia, Noah) |

### Adding more seed data

Open `DataSeeder.cs` and add to the `fakeUsers` array in `SeedFakeUsersAsync`. The seeder handles creating the `IdentityUser`, assigning the role, and creating the `UserProfile` in one consistent flow.

## Checking the database

Connect SSMS to `localhost,1433` (Docker) or your local SQL Express instance, then:

```sql
-- Verify all users and their profiles
SELECT u.Email, p.FirstName, p.LastName, p.Status
FROM AspNetUsers u
JOIN UserProfiles p ON p.UserId = u.Id

-- Check applied migrations
SELECT * FROM __EFMigrationsHistory

-- Check all tables exist
SELECT TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_TYPE = 'BASE TABLE'
ORDER BY TABLE_NAME
```

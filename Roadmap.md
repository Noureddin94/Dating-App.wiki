# Roadmap

## Phase 1 — Foundation (complete)

- [x] ASP.NET Core 9 project structure
- [x] Docker + SQL Server 2022 running
- [x] ASP.NET Core Identity + JWT configured
- [x] Blazor Server wired up with App.razor, Routes.razor, MainLayout
- [x] Swagger working in both local and Docker environments
- [x] `.dockerignore` and health check configured

## Phase 2 — Repository & Service layer (complete)

- [x] `IRepository<T>` generic interface
- [x] `Repository<T>` EF Core implementation
- [x] `IProfileService` + `ProfileService`
- [x] `ILikeService` + `LikeService` (20 likes/day rate limit)
- [x] `IMatchService` + `MatchService`
- [x] `IMessageService` + `MessageService` (5 unmatched messages/day rate limit)
- [x] `IGameService` + `GameService`
- [x] `IModerationService` + `ModerationService`
- [x] `IAdminService` + `AdminService`
- [x] All services registered in `Program.cs`

## Phase 3 — API controllers (complete)

- [x] `BaseApiController` with shared error handling
- [x] All DTOs in `Presentation/DTOs/Dtos.cs`
- [x] `ProfileController` (CRUD, discovery feed, image upload)
- [x] `LikeController` (like/dislike + daily status)
- [x] `MatchController` (list and get matches)
- [x] `MessageController` (send, history, read receipts, rate limit status)
- [x] `GameController` (full invite + session lifecycle)
- [x] `ModerationController` (block, unblock, report)
- [x] `AdminController` (user management, report resolution)
- [x] Guest discovery endpoint (`[AllowAnonymous]`)
- [x] `DataSeeder` with admin + 4 fake approved users
- [x] Auto-migration on Docker startup via `MigrateAsync()`

## Phase 4 — Real-time (SignalR hubs)

- [ ] `ChatHub` — real-time message delivery for conversations and game sessions
- [ ] `GameHub` — game invite notifications and move synchronisation
- [ ] `NotificationHub` — match alerts and invite response notifications
- [ ] SignalR client integration in Blazor components

## Phase 5 — Admin dashboard (Blazor)

- [ ] Admin-only Blazor layout and route guard
- [ ] User list with filters (name, status)
- [ ] User detail page with profile images
- [ ] Approve / reject / suspend actions
- [ ] Pending reports list and resolve actions
- [ ] Basic stats (total users, pending approvals, open reports)

## Phase 6 — User-facing frontend (Blazor)

- [ ] Registration flow with profile creation
- [ ] Profile page with image upload (real blob storage)
- [ ] Swipe / discovery UI
- [ ] Match list
- [ ] Chat UI with real-time messages via SignalR
- [ ] Game invite and session UI
- [ ] Block and report UI
- [ ] Mobile-responsive layout

## Known issues / technical debt

| Issue | Description | Priority |
|-------|-------------|----------|
| Shadow FK on ProfileImages | EF generated a `UserProfileId` column — remove navigation property from `UserProfile` and create a migration | High |
| Image blob storage stub | `ProfileController.AddImage` generates a path string but doesn't store the file | Medium |
| `CustomAuthStateProvider` | Returns unauthenticated state — needs a real implementation for Blazor auth | Medium |
| Admin approval doesn't assign role | `AdminService.ApproveUserAsync` sets `AccountStatus` but doesn't call `userManager.AddToRoleAsync` | Medium |
| No input validation | DTOs have no `[Required]` or `FluentValidation` — bad input can reach services | Low |
| No pagination on matches | `GetMatchesForUserAsync` returns all matches with no skip/take | Low |

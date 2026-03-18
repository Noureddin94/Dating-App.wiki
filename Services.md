# Services

All services live in `Application/Services/` and implement interfaces from `Domain/Interfaces/`. They are registered as `Scoped` in `Program.cs` and injected into controllers via constructor injection.

## IProfileService / ProfileService

Handles user profile creation, updates, image management, and the discovery feed.

### Key methods

| Method | Description |
|--------|-------------|
| `GetByUserIdAsync(userId)` | Returns a profile with images included |
| `CreateAsync(...)` | Creates a new profile in Pending status |
| `UpdateAsync(profile)` | Persists profile changes |
| `GetStatusAsync(userId)` | Returns just the AccountStatus |
| `AddImageAsync(...)` | Adds an image — enforces 6 image max (FR-15) |
| `DeleteImageAsync(...)` | Deletes an image — validates ownership |
| `SetPrimaryImageAsync(...)` | Promotes one image and demotes all others |
| `GetDiscoveryFeedAsync(userId, skip, take)` | Returns approved profiles, excludes acted-on and blocked |

The discovery feed excludes profiles the requesting user has already liked or disliked, plus any blocked users in either direction. Pass `null` as `userId` for the guest feed — the exclusion logic is skipped.

## ILikeService / LikeService

Handles like/dislike actions with daily rate limiting.

### Key methods

| Method | Description |
|--------|-------------|
| `SendAsync(senderId, receiverId, isLike)` | Records the action, enforces 20/day limit on likes |
| `GetDailyLikeCountAsync(userId)` | Returns today's like count |
| `HasLikedAsync(senderId, receiverId)` | Returns true if a like (not dislike) exists |
| `IsMutualLikeAsync(user1Id, user2Id)` | Returns true if both users liked each other |

Dislikes do not count toward the daily limit. Only `isLike: true` increments `DailyActionCount`.

## IMatchService / MatchService

Creates and queries matches.

### Key methods

| Method | Description |
|--------|-------------|
| `TryCreateMatchAsync(user1Id, user2Id)` | Checks for mutual like, creates Match + Conversation if found |
| `GetMatchesForUserAsync(userId)` | Returns all matches with navigation properties loaded |
| `GetMatchAsync(user1Id, user2Id)` | Gets a specific match between two users |
| `IsMatchedAsync(user1Id, user2Id)` | Quick boolean check |

`TryCreateMatchAsync` normalises the ID pair so the smaller ID is always `User1Id`. This prevents duplicates under the unique index regardless of which user calls the endpoint.

## IMessageService / MessageService

Sends messages with context-aware rate limiting.

### Key methods

| Method | Description |
|--------|-------------|
| `SendToUserAsync(senderId, receiverId, content)` | Sends to a user — checks match and session status |
| `SendToSessionAsync(senderId, sessionId, content)` | Sends in a game session chat |
| `GetConversationMessagesAsync(conversationId, skip, take)` | Paginated message history |
| `GetSessionMessagesAsync(sessionId)` | All session messages |
| `MarkAsReadAsync(conversationId, readByUserId)` | Marks messages not sent by this user as read |
| `GetUnmatchedMessageCountTodayAsync(senderId)` | Returns today's unmatched send count |

Rate limiting logic: if the sender is matched with the receiver OR shares an active game session, the 5/day unmatched limit is bypassed.

## IGameService / GameService

Manages the full game invite and session lifecycle.

### Key methods

| Method | Description |
|--------|-------------|
| `SendInviteAsync(senderId, receiverId, gameType)` | Creates invite — blocks duplicate pending invites |
| `GetPendingInvitesAsync(userId)` | Returns unexpired pending invites for this user |
| `AcceptInviteAsync(inviteId, userId)` | Accepts invite, creates GameSession |
| `DeclineInviteAsync(inviteId, userId)` | Sets status to Declined |
| `UpdateSessionStateAsync(sessionId, stateJson)` | Persists the latest game state |
| `EndSessionAsync(sessionId, finalStatus)` | Marks session as Completed or Abandoned |
| `ActiveSessionExistsAsync(user1Id, user2Id)` | Used by MessageService to bypass rate limits |

Game invites expire after 24 hours. Accepting an expired invite returns `400`.

## IModerationService / ModerationService

| Method | Description |
|--------|-------------|
| `BlockUserAsync(blockerId, blockedId)` | Creates a Block record — prevents duplicate blocks |
| `UnblockUserAsync(blockerId, blockedId)` | Removes the Block record |
| `IsBlockedAsync(user1Id, user2Id)` | Checks in both directions |
| `ReportUserAsync(...)` | Creates a Report in Pending status |
| `GetPendingReportsAsync()` | Returns all unresolved reports for admin |
| `ResolveReportAsync(reportId, actionTaken)` | Sets status to ActionTaken or Dismissed |

## IAdminService / AdminService

| Method | Description |
|--------|-------------|
| `GetAllUsersAsync(nameFilter, statusFilter)` | Filterable list of all profiles |
| `ApproveUserAsync(userId)` | Sets status to Approved |
| `RejectUserAsync(userId)` | Sets status to Rejected |
| `SuspendUserAsync(userId)` | Sets status to Suspended |
| `GetUserProfileAsync(userId)` | Full profile with images |

## IRepository\<T\> / Repository\<T\>

A generic EF Core repository available for any entity. Services use `AppDbContext` directly for complex queries and fall back to `IRepository<T>` for simple CRUD. Registered as `AddScoped(typeof(IRepository<>), typeof(Repository<>))`.

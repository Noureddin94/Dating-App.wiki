# Domain & Entities

## Entity overview

| Entity | Table | Description |
|--------|-------|-------------|
| `IdentityUser` | `AspNetUsers` | ASP.NET Identity — authentication only |
| `UserProfile` | `UserProfiles` | Extended profile data for each user |
| `ProfileImage` | `ProfileImages` | Up to 6 images per user |
| `Like` | `Likes` | A like or dislike action between two users |
| `Match` | `Matches` | Created when two users mutually like each other |
| `Conversation` | `Conversations` | Auto-created alongside every Match |
| `Message` | `Messages` | Belongs to either a Conversation or a GameSession |
| `GameInvite` | `GameInvites` | Invite sent to any approved user |
| `GameSession` | `GameSessions` | Active game between two users |
| `Block` | `Blocks` | One user blocking another |
| `Report` | `Reports` | A moderation report against a user |
| `DailyActionCount` | `DailyActionCounts` | Rate limiting — likes and unmatched messages |

## Base entity

All entities inherit from `BaseEntity`:

```csharp
public abstract class BaseEntity
{
    public Guid Id { get; set; } = Guid.NewGuid();
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAt { get; set; }
}
```

## Enums

### AccountStatus
```
Pending    → default on registration, same limits as guest
Approved   → full access to all features
Rejected   → notified, limited access
Suspended  → blocked from the app entirely
Deleted    → soft deleted
```

### InviteStatus
```
Pending   → awaiting response
Accepted  → session created
Declined  → receiver declined
Expired   → 24-hour window passed
```

### SessionStatus
```
Active     → game is ongoing
Completed  → game finished normally
Abandoned  → one player left
```

### ReportStatus
```
Pending      → awaiting admin review
Reviewed     → seen but no action
ActionTaken  → user suspended or other action
Dismissed    → report found invalid
```

### ActionType
```
Like              → counted against 20/day limit (FR-19)
UnmatchedMessage  → counted against 5/day limit (FR-25)
```

## Key design decisions

### Message context constraint
A `Message` must belong to either a `Conversation` (match chat) or a `GameSession` (in-game chat) — never both and never neither. This is enforced at the database level with a check constraint:

```sql
CONSTRAINT CK_Message_Context CHECK (
    (ConversationId IS NOT NULL AND GameSessionId IS NULL) OR
    (ConversationId IS NULL AND GameSessionId IS NOT NULL)
)
```

### Match uniqueness
Matches are stored with the lexicographically smaller `UserId` always as `User1Id`. This guarantees the unique index on `(User1Id, User2Id)` works correctly regardless of which user triggers the match check. The same normalisation is applied in `MatchService.IsMatchedAsync`.

### DailyActionCount instead of Redis
Rate limiting (likes and unmatched messages) is tracked in the `DailyActionCounts` table with a unique index on `(UserId, ActionType, Date)`. This avoids an additional infrastructure dependency while being fully persistent across restarts. Limits reset automatically because each new calendar day produces a new row.

### ProfileImage navigation
`ProfileImage` links to `IdentityUser` via `UserId` (string FK). It does not have a navigation property back to `UserProfile` — images are always fetched via `ProfileService.GetImagesAsync(userId)` to keep the query explicit and avoid EF shadow columns.

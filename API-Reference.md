# API Reference

All endpoints are available through Swagger UI at `/swagger`. Every endpoint except the guest discovery feed and Identity endpoints requires a Bearer token.

## Authentication

Obtain a token via the Identity endpoints, then pass it as:
```
Authorization: Bearer <your_token>
```

## Identity endpoints (no auth required)

These are provided by ASP.NET Core Identity automatically.

| Method | Path | Description |
|--------|------|-------------|
| POST | `/register` | Register a new account |
| POST | `/login` | Login and receive an access token |
| POST | `/refresh` | Refresh an expired token |
| POST | `/logout` | Logout |
| GET | `/confirmEmail` | Confirm email address |
| POST | `/forgotPassword` | Request password reset |
| POST | `/resetPassword` | Reset password with token |

## Profile endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/profile/me` | Required | Get your own profile |
| POST | `/api/profile` | Required | Create your profile |
| PUT | `/api/profile/me` | Required | Update your profile |
| GET | `/api/profile/{userId}` | Required | Get another user's profile |
| GET | `/api/profile/discovery` | Required | Get approved profiles for swiping |
| GET | `/api/profile/guest/discovery` | None | Guest browse — no account needed |
| POST | `/api/profile/images` | Required | Upload a profile image (multipart/form-data) |
| DELETE | `/api/profile/images/{imageId}` | Required | Delete one of your images |
| PATCH | `/api/profile/images/{imageId}/primary` | Required | Set an image as primary |

### Create profile request
```json
{
  "firstName": "Emma",
  "lastName": "Bakker",
  "dateOfBirth": "1995-03-14",
  "bio": "Coffee lover and avid reader.",
  "gender": "Female",
  "location": "Amsterdam"
}
```

## Like endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/like` | Required | Like or dislike a profile |
| GET | `/api/like/status` | Required | Check daily like count |

### Send like request
```json
{
  "receiverId": "user-id-here",
  "isLike": true
}
```

### Send like response
```json
{
  "id": "guid",
  "senderId": "guid",
  "receiverId": "guid",
  "isLike": true,
  "createdAt": "2026-03-18T10:00:00Z",
  "matchCreated": true
}
```
`matchCreated: true` means a mutual like was detected and a match was automatically created.

### Daily status response
```json
{ "used": 5, "limit": 20, "remaining": 15 }
```

## Match endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/match` | Required | List all your matches |
| GET | `/api/match/{matchId}` | Required | Get a specific match |

## Message endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/message/user` | Required | Send a message to a user |
| POST | `/api/message/session/{sessionId}` | Required | Send a message in a game session |
| GET | `/api/message/conversation/{conversationId}` | Required | Get conversation messages |
| GET | `/api/message/session/{sessionId}` | Required | Get game session messages |
| PATCH | `/api/message/conversation/{conversationId}/read` | Required | Mark messages as read |
| GET | `/api/message/unmatched/status` | Required | Check unmatched message count |

### Send message to user request
```json
{
  "receiverId": "user-id-here",
  "content": "Hey, want to play a game?"
}
```

Messaging rules enforced server-side:
- Matched users: unlimited messages
- Active game session participants: unlimited messages
- Unmatched users: max 5 messages per day (returns `400` when exceeded)

## Game endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/game/invite` | Required | Send a game invite to any approved user |
| GET | `/api/game/invites/pending` | Required | List your pending incoming invites |
| POST | `/api/game/invite/{inviteId}/accept` | Required | Accept an invite — creates a session |
| POST | `/api/game/invite/{inviteId}/decline` | Required | Decline an invite |
| GET | `/api/game/sessions/active` | Required | List your active game sessions |
| GET | `/api/game/session/{sessionId}` | Required | Get a specific session |
| PATCH | `/api/game/session/{sessionId}/state` | Required | Update game state JSON |
| POST | `/api/game/session/{sessionId}/end` | Required | End a session |

### Send invite request
```json
{
  "receiverId": "user-id-here",
  "gameType": "TicTacToe"
}
```

## Moderation endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/moderation/block` | Required | Block a user |
| DELETE | `/api/moderation/block/{userId}` | Required | Unblock a user |
| POST | `/api/moderation/report` | Required | Report a user |

### Report request
```json
{
  "reportedUserId": "user-id-here",
  "reason": "Inappropriate profile content"
}
```

## Admin endpoints

All admin endpoints require the `Admin` role.

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/admin/users` | List all users with optional filters |
| GET | `/api/admin/users/{userId}` | Get a specific user |
| POST | `/api/admin/users/{userId}/approve` | Approve a pending user |
| POST | `/api/admin/users/{userId}/reject` | Reject a pending user |
| POST | `/api/admin/users/{userId}/suspend` | Suspend a user |
| GET | `/api/admin/reports` | List all pending reports |
| POST | `/api/admin/reports/{reportId}/resolve?actionTaken=true` | Resolve a report |

### Filter users
```
GET /api/admin/users?nameFilter=emma&statusFilter=Pending
```

## Error responses

All endpoints return consistent error shapes:

```json
{ "error": "Human readable message" }
```

| Status | Meaning |
|--------|---------|
| 200 | Success |
| 201 | Created |
| 204 | Success, no content |
| 400 | Bad request — validation or business rule error |
| 401 | Not authenticated |
| 403 | Authenticated but not authorised |
| 404 | Resource not found |
| 409 | Conflict — resource already exists |
| 500 | Unexpected server error |

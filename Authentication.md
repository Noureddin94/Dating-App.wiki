# Authentication

## Overview

Authentication is handled by ASP.NET Core Identity with JWT Bearer tokens. The `AddIdentityApiEndpoints<IdentityUser>()` call in `Program.cs` exposes minimal API endpoints for registration, login, token refresh, and logout without needing any custom controller code.

## Registering and logging in

### Register
```http
POST /register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "YourPassword123!"
}
```

### Login
```http
POST /login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "YourPassword123!"
}
```

Response:
```json
{
  "tokenType": "Bearer",
  "accessToken": "eyJhbGci...",
  "expiresIn": 3600,
  "refreshToken": "..."
}
```

### Using the token
Pass the access token in the Authorization header on all protected requests:
```http
GET /api/profile/me
Authorization: Bearer eyJhbGci...
```

In Swagger UI, click the **Authorize** button at the top right and enter `Bearer <your_token>`.

## Roles

Two roles are seeded automatically on startup:

| Role | Description |
|------|-------------|
| `Admin` | Full access including admin dashboard and user management |
| `ApprovedUser` | Full access to dating features — requires admin approval |

New registrations have no role assigned until an admin approves them. Pending users are limited to guest-level access.

## Authorization policies

Defined in `Program.cs`:

```csharp
options.AddPolicy("AdminOnly",    policy => policy.RequireRole("Admin"));
options.AddPolicy("ApprovedUser", policy => policy.RequireRole("ApprovedUser", "Admin"));
```

`AdminOnly` is used by `AdminController`. All other controllers use `[Authorize]` which only requires a valid token — role-based access to specific features is enforced in the service layer by checking `AccountStatus.Approved`.

## Assigning roles

Roles are assigned by the `DataSeeder` for seeded users. For real users, an admin calls the approve endpoint:

```http
POST /api/admin/users/{userId}/approve
Authorization: Bearer <admin_token>
```

The `AdminService.ApproveUserAsync` method sets `AccountStatus.Approved` on the profile. Assigning the `ApprovedUser` role to the Identity user needs to be wired into this method if you want role-based Blazor UI rendering. Add this to `AdminService`:

```csharp
public async Task ApproveUserAsync(string userId)
{
    await SetStatusAsync(userId, AccountStatus.Approved);
    
    var user = await userManager.FindByIdAsync(userId);
    if (user is not null)
        await userManager.AddToRoleAsync(user, "ApprovedUser");
}
```

## Blazor auth state

`CustomAuthStateProvider` in `Components/` implements `AuthenticationStateProvider` for Blazor Server. Currently returns an unauthenticated state — replace with a real implementation that reads the Identity cookie or JWT when building the Blazor UI in Phase 6.

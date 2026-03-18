# Real-time Features

## Status

SignalR is configured and ready in `Program.cs` but the hub classes have not been built yet. This is Phase 4 of the project roadmap. The infrastructure is in place — building the hubs is the next step.

## What's already configured

In `Program.cs`:
```csharp
// Service registration
builder.Services.AddSignalR();

// Hub mapping (commented out, ready to uncomment)
// app.MapHub<ChatHub>("/hubs/chat");
// app.MapHub<GameHub>("/hubs/game");
// app.MapHub<NotificationHub>("/hubs/notifications");
```

## Planned hubs

### ChatHub — `/hubs/chat`

Handles real-time message delivery between matched users and game session participants.

Planned methods:
| Direction | Method | Description |
|-----------|--------|-------------|
| Client → Server | `SendMessage(conversationId, content)` | Send a message in a match conversation |
| Client → Server | `SendSessionMessage(sessionId, content)` | Send a message in a game session |
| Server → Client | `ReceiveMessage(message)` | Push a new message to both participants |
| Client → Server | `JoinConversation(conversationId)` | Join a SignalR group for a conversation |

### GameHub — `/hubs/game`

Handles game invite notifications and real-time game move synchronisation.

Planned methods:
| Direction | Method | Description |
|-----------|--------|-------------|
| Server → Client | `ReceiveInvite(invite)` | Push a new game invite notification |
| Client → Server | `SendMove(sessionId, moveJson)` | Submit a game move |
| Server → Client | `ReceiveMove(sessionId, moveJson)` | Push opponent's move |
| Server → Client | `SessionEnded(sessionId, status)` | Notify both players the game ended |

### NotificationHub — `/hubs/notifications`

Handles match notifications and other app-wide events.

Planned methods:
| Direction | Method | Description |
|-----------|--------|-------------|
| Server → Client | `ReceiveMatch(match)` | Push a new match notification to both users |
| Server → Client | `ReceiveInviteResponse(inviteId, accepted)` | Notify sender when invite is accepted/declined |

## Implementation plan

### 1. Create the hub classes in `Controllers/API/`

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.SignalR;

namespace WebApp.Controllers.API;

[Authorize]
public class ChatHub : Hub
{
    public async Task JoinConversation(string conversationId)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, conversationId);
    }

    public async Task SendMessage(string conversationId, string content)
    {
        await Clients.Group(conversationId).SendAsync("ReceiveMessage", new
        {
            senderId = Context.UserIdentifier,
            content,
            sentAt = DateTime.UtcNow
        });
    }
}
```

### 2. Uncomment hub mappings in Program.cs

```csharp
app.MapHub<ChatHub>("/hubs/chat");
app.MapHub<GameHub>("/hubs/game");
app.MapHub<NotificationHub>("/hubs/notifications");
```

### 3. Connect from Blazor components

```csharp
var connection = new HubConnectionBuilder()
    .WithUrl("/hubs/chat")
    .Build();

connection.On<object>("ReceiveMessage", message =>
{
    // update UI
    InvokeAsync(StateHasChanged);
});

await connection.StartAsync();
```

Add the SignalR client NuGet package to `WebApp.csproj`:
```xml
<PackageReference Include="Microsoft.AspNetCore.SignalR.Client" Version="9.0.3" />
```

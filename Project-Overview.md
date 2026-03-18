<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Overview</h1>
<h2>What is LoveMatch?</h2>
<p>LoveMatch is a dating application built with ASP.NET Core 9. Users can browse profiles, like or dislike other users, match when interest is mutual, send messages, and play in-app games with other users — all without requiring a match first.</p>
<h2>Tech Stack</h2>

Layer | Technology
-- | --
Backend framework | ASP.NET Core 9
Language | C# 13
Database | SQL Server 2022
ORM | Entity Framework Core 9
Authentication | ASP.NET Core Identity + JWT Bearer
Real-time | SignalR
Frontend | Blazor Server
API documentation | Swagger / Swashbuckle
Containerisation | Docker + Docker Compose


<h2>Architecture</h2>
<p>The project follows a layered architecture within a single ASP.NET Core web application:</p>
<pre><code>Presentation layer    Controllers/API, Blazor Components, DTOs
Application layer     Services (business logic)
Domain layer          Entities, Interfaces, Enums, Seeders
Infrastructure layer  EF Core DbContext, Repositories, Migrations
</code></pre>
<p>All layers live in one project (<code>WebApp.csproj</code>) which keeps the setup simple while still maintaining clear separation of concerns through namespaces and folder structure.</p>
<h2>Key Features</h2>
<h3>For guests (no account required)</h3>
<ul>
<li>Browse approved user profiles (read-only)</li>
<li>Prompted to register when attempting any action (FR-1 to FR-6)</li>
</ul>
<h3>For registered users</h3>
<ul>
<li>Full profile with up to 6 images</li>
<li>Like or dislike profiles — max 20 likes per day</li>
<li>Mutual likes create a match automatically</li>
<li>Unlimited messaging with matched users</li>
<li>Up to 5 messages per day to unmatched users</li>
<li>Send game invites to any approved user — no match required</li>
<li>Accept or decline game invites</li>
<li>In-game chat during active sessions</li>
<li>Block and report other users</li>
</ul>
<h3>For admins</h3>
<ul>
<li>Dashboard to view all users</li>
<li>Approve, reject, or suspend pending users</li>
<li>Review and resolve reports</li>
</ul>
<h2>User Account States</h2>
<pre><code>Register → Pending → Approved  (can use all features)
                  → Rejected   (notified, limited access)
                  → Suspended  (blocked from app)
                  → Deleted
</code></pre>
<p>Pending users have the same limitations as guest users until an admin approves them.</p></body></html><!--EndFragment-->
</body>
</html>
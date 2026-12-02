# ITAMS

**IT Asset Management System for airport and cargo operations.**
A multi-tenant web app: each customer (airline, ground handler) tracks its own devices, maintenance and fault tickets, and can never see another customer's data.

## Features

| Area | What it does |
|---|---|
| **Assets** | Register check-in PCs, boarding printers, cargo scale interfaces and monitors. Status, location, maintenance history. |
| **Tickets** | Fault reports and service requests. Staff raise them from their account; anyone with the organization's **private report link** can report a fault with no sign-in (submit-only). Triage, assignment, priority, resolution notes. Resolving a ticket linked to an asset logs maintenance on it. |
| **Notification bell** | New tickets and assignments for IT staff; progress on their own tickets for requesters. |
| **Staff** | Administrators add people, change roles, reset passwords, disable accounts. |
| **Audit trail** | Append-only record of who did what, when, from where. |
| **Security page** | See every place you are signed in; sign any of them out, or sign out everywhere. |
| **Platform console** | Owner-only: create, suspend and monitor organizations; add their administrators; read-only view of their users, assets and activity. |

## Stack

.NET 10 · ASP.NET Core Web API · EF Core · SQL Server · plain HTML/CSS/JavaScript (ES modules, no framework) · xUnit

## Solution layout

```
ITAMS.Domain/           entities, enums, interfaces
ITAMS.Infrastructure/   DbContext (tenant filter, stamping, auto-audit), migrations, password hashing
ITAMS.Api/              controllers, auth, middleware, wwwroot (login, dashboard, platform console, public report page)
ITAMS.Tests/            integration tests against a real SQL Server database
docs/                   development log
```

## Quick start

**Needs:** .NET 10 SDK, SQL Server LocalDB (or any SQL Server), PowerShell.

```powershell
# 1. Secrets (stored outside the repo, never committed)
$bytes = New-Object byte[] 48
$rng = [Security.Cryptography.RandomNumberGenerator]::Create(); $rng.GetBytes($bytes)
dotnet user-secrets set "Jwt:Key" ([Convert]::ToBase64String($bytes)) --project ITAMS.Api
dotnet user-secrets set "Seed:AdminPassword" '<a dev password>' --project ITAMS.Api
dotnet user-secrets set "Owner:Email" "you@example.com" --project ITAMS.Api
dotnet user-secrets set "Owner:FullName" "Your Name" --project ITAMS.Api
dotnet user-secrets set "Owner:Password" '<a temporary password>' --project ITAMS.Api

# 2. Run (Development creates the database, applies migrations and seeds on start)
dotnet run --project ITAMS.Api --launch-profile https
```

Open `https://localhost:7180/login.html` (use the https profile: the session cookies are `Secure`).

| Sign in as | Company code | Email | Password |
|---|---|---|---|
| Platform owner | `platform` | your `Owner:Email` | the temporary password; you choose a new one at first sign-in |
| Dev admin / technician / auditor | `nahco` | `admin@`, `tech@`, `audit@nahco.local` | your `Seed:AdminPassword` |

Adding a migration (after changing an entity): `dotnet tool install --global dotnet-ef`, then
`dotnet ef migrations add <Name> --project ITAMS.Infrastructure --startup-project ITAMS.Api`

## Roles

| Role | Can |
|---|---|
| `SuperAdmin` | Platform owner. Platform console only; reads customer data, cannot edit it. |
| `TenantAdmin` | Everything in their organization: assets, tickets, staff, audit trail, public report link. |
| `Technician` | Assets, maintenance, handle tickets. |
| `Auditor` | Read-only: assets, tickets, audit trail. |
| `Requester` | Non-IT staff: raise tickets and follow their own. No access to assets. |

## Security model

- **Sessions:** JWT in `HttpOnly; Secure; SameSite=Strict` cookies (15 min) + rotating, hashed refresh tokens. No token is ever readable by JavaScript.
- **Live session check on every request:** disabling a user, changing a role, resetting a password, suspending an organization or signing a session out ends access within seconds. Every sign-in has a hard ceiling (12 h staff, 8 h owner) that refreshing cannot extend.
- **Tenant isolation:** EF query filters on every tenant table, `TenantId` stamped from the signed token (never from the request), enforced in the DbContext and proven by tests.
- **Server-side RBAC** on every endpoint; the API requires sign-in by default.
- **Audit:** automatic, append-only, attributed to the user, IP and device.
- **Hardening:** PBKDF2 (600k iterations), account lockout, rate limits, strict CSP (no inline script/style), CSRF header + SameSite, no `innerHTML` anywhere, honeypot + size cap + rate limit on the public report door.
- **Supply chain:** NuGet lock files, vulnerability audit on restore, Dependabot, CI.

Secrets: `Jwt:Key` (at least 32 bytes) lives in user-secrets in development and environment variables / a key vault in production. Never commit it.

## Configuration

| Setting | Default | Meaning |
|---|---|---|
| `ConnectionStrings:DefaultConnection` | LocalDB (dev) | Database |
| `Jwt:AccessTokenMinutes` / `RefreshTokenDays` | 15 / 7 | Token lifetimes |
| `Session:MaxHours` / `OwnerMaxHours` | 12 / 8 | Hard session ceiling |
| `Session:ValidationCacheSeconds` | 5 | How fast revocations are noticed (0 = every request) |
| `RateLimits:LoginPerMinute` / `ApiPerMinute` | 5 / 120 | Per address / per user |
| `RateLimits:PublicReportPer10Minutes` | 30 | Public report link, per address |
| `AllowedHosts` | `localhost` | **Production: set your real domain** |

## Tests

```powershell
dotnet test
```

About 100 integration tests run the real app against a throw-away SQL Server database (LocalDB by default; set `ITAMS_TEST_SQL` to use another server).
They cover tenant isolation, the public report door, roles, sessions, token tampering, security headers and hostile input. CI (GitHub Actions) runs them on every push.

## Status

**Built:** everything above.
**Next:** two-factor sign-in · asset type-ahead and QR labels · email alerts · reports · bulk import · deployment hardening.
Full history and decisions: [`docs/DEVELOPMENT-LOG.md`](docs/DEVELOPMENT-LOG.md).

## License

© [ITAMS]. All rights reserved.

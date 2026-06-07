# Database Design Document

**Project:** Clean Architecture + CQRS + DDD Boilerplate  
**Engine:** PostgreSQL 17 · **Auxiliary:** Redis 7  
**Last Updated:** June 7, 2026

---

## 1. Design principles

1. **Aggregate-aligned storage** — one primary table per aggregate root.
2. **PostgreSQL is authoritative** — Redis holds rebuildable cache only.
3. **Declarative constraints** — enforce invariants at the database where possible.
4. **Optimistic concurrency** — `row_version` on mutable aggregates.
5. **UTC timestamps** — store as `TIMESTAMPTZ`.

---

## 2. Schema overview

Default EF schema: **`app`**.

```
┌──────────────┐         ┌────────────────────┐
│    users     │ 1:N     │   user_sessions    │
└──────────────┘         └────────────────────┘
```

---

## 3. Tables

### 3.1 `app.users`

| Column | Type | Notes |
|--------|------|-------|
| `id` | `uuid` | PK |
| `username` | `varchar(32)` | unique |
| `email` | `varchar(254)` | unique, normalized |
| `password_hash` | `varchar(255)` | required |
| `created_at` | `timestamptz` | |
| `updated_at` | `timestamptz` | |
| `row_version` | `bigint` | concurrency token |

Indexes: `ux_users_username`, `ux_users_email`.

### 3.2 `app.user_sessions`

| Column | Type | Notes |
|--------|------|-------|
| `id` | `uuid` | PK (session id) |
| `user_id` | `uuid` | FK → users |
| `expires_at` | `timestamptz` | |
| `created_at` | `timestamptz` | |

Index on `user_id` for lookup; expired sessions cleaned by application policy.

---

## 4. Redis keys (session cache)

| Key pattern | Purpose | Rebuildable |
|-------------|---------|-------------|
| `session:{sessionId}` | Active session payload | Yes — from `user_sessions` |

Session cache is written **after** PostgreSQL commit (see `PostCommitSessionCacheBehavior`).

---

## 5. Migrations

- Location: `src/Infrastructure/Migrations/`
- Generate:

```bash
dotnet ef migrations add <Name> \
  -p src/Infrastructure/Solution.Infrastructure.csproj \
  -s src/Api/Solution.Api.csproj
```

- **Never edit** merged migrations — add a new migration instead.
- Development: applied on Api startup.

---

## 6. Transaction boundaries

| Operation | Boundary |
|-----------|----------|
| Register user | Insert user + session in one unit of work; cache session after commit |
| Login | Validate user; insert/replace session; cache after commit |
| Logout | Delete/invalidate session; remove cache entry |

---

## 7. Checklist for schema changes

- [ ] Matches this document and EF configurations
- [ ] Additive where possible
- [ ] Concurrency tokens mapped on mutable entities
- [ ] Handler transaction boundaries still valid

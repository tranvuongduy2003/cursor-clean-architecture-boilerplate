# Clean Architecture + CQRS + DDD Boilerplate

Local-first template with .NET backend and React frontend. Orchestrated by [.NET Aspire](https://aspire.dev).

## About

**.NET boilerplate** demonstrating Clean Architecture, CQRS, and DDD with a sample `User` aggregate. Includes Cursor-native agent configuration for spec → plan → build workflows.

### Cursor agent setup (`.cursor/`)

| Piece | Purpose |
|-------|---------|
| **Rules** (`rules/`) | Layer boundaries, CQRS, Aspire, API contracts, testing, frontend |
| **Skills** (`skills/`) | OpenAPI sync, MCP (Postgres, Neo4j GraphRAG), env setup, git/PR, UI |
| **Commands** | `/spec` → `/plan` → `/build` (see `.cursor/commands/`) |
| **`create-pr` skill** | Ship changes — branch, CI, commit, PR (no slash command; see `.cursor/skills/create-pr/`) |
| **Hooks** (`hooks/`) | Pre-tool guards, verify gate, stop gate |
| **Agents** (`agents/`) | Parallel researchers for `/plan` and `/build` |

Open the repo in [Cursor](https://cursor.com); agents read `core.mdc` and **`docs/CONSTITUTION.md`** plus companion docs before changing code.

**Agent workflow:** `/spec` (spec in `docs/specs/`) → `/plan` (ephemeral plan in `.cursor/plans/`, not committed) → `/build` (implement, then delete plan).

### Stack highlights

- **Clean Architecture** — Domain → Application → Infrastructure; Api as composition root
- **PostgreSQL** (authoritative) + **Redis** (session cache)
- **React 19 + Vite** frontend with OpenAPI → TypeScript codegen
- **.NET Aspire** AppHost — no hand-authored `docker-compose`

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Aspire CLI](https://aspire.dev) 13.3+
- [Node.js 22 LTS](https://nodejs.org/) and [Yarn](https://yarnpkg.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [uv](https://docs.astral.sh/uv/) (optional — for Neo4j GraphRAG MCP via `uvx`)

## First-time setup

From the repository root (Windows PowerShell):

```powershell
.\scripts\Setup-Environments.ps1
```

Or manually:

```bash
dotnet restore Solution.slnx
yarn --cwd web install

cp .env.example .env
cp web/.env.example web/.env
cp .mcp.json.example .mcp.json

dotnet dev-certs https
dotnet dev-certs https --trust
```

## Run locally

### Full stack (Aspire)

```bash
dotnet run --project src/AppHost/Solution.AppHost.csproj
```

Or:

```bash
aspire run --project src/AppHost/Solution.AppHost.csproj
```

| Service | URL / port |
|---------|------------|
| Web (Vite) | `https://localhost:5000` |
| API (HTTPS) | `https://localhost:8000` |
| API (HTTP) | `http://localhost:8001` |
| PostgreSQL | `localhost:5432` |
| Redis | `localhost:6379` |

### Frontend only (`yarn`)

```bash
cp web/.env.example web/.env   # once
yarn --cwd web dev
```

## MCP servers

Copy [`.mcp.json.example`](.mcp.json.example) to `.mcp.json` and set credentials in `.env`:

| Server | Purpose |
|--------|---------|
| `aspire` | Aspire dashboard resources, logs |
| `postgres` | Read-only SQL against local `app` database |
| `neo4j-graphrag` | Cypher, vector/fulltext search, GraphRAG (optional) |

See `.cursor/skills/postgres-mcp/SKILL.md` and `.cursor/skills/neo4j-graphrag/SKILL.md`.

## Docs

| Document | Role |
|----------|------|
| [`docs/CONSTITUTION.md`](docs/CONSTITUTION.md) | Immutable principles |
| [`docs/PRD.md`](docs/PRD.md) | Boilerplate scope |
| [`docs/TECHNICAL.md`](docs/TECHNICAL.md) | Architecture and infrastructure |
| [`docs/DATABASE.md`](docs/DATABASE.md) | Schema design |
| [`docs/specs/`](docs/specs/) | Feature specs (committed) |

Ephemeral plans live in `.cursor/plans/` (gitignored; deleted after `/build`).

## API contract

```bash
yarn --cwd web api:export
yarn --cwd web api:codegen
```

See [`contracts/openapi/README.md`](contracts/openapi/README.md).

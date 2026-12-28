# Mini-Dify — Agent Constitution

Mini-Dify is a self-hosted internal AI orchestration platform for 20–50 engineers (1 developer + AI, 1-week MVP).
Stack: Go Modular Monolith (L0–L5) embedding a Vue 3 + TypeScript + Vite + pure Tailwind CSS SPA (`go:embed`), backed by PostgreSQL 16 (`pgx`) and native Qdrant on a single LAN Ubuntu host (`systemd`).
Canonical scope, architecture, and schema live in `specs/`; you MUST NEVER duplicate or override them in code or rules.

## Phase 1 "Do NOT Build" Red Lines

- **Zero RBAC / SSO / Multi-User Roles**: MUST NEVER add user, role, permission, or login tables; physically isolate `/api/v1/chat/*` (read-only), `/api/v1/service/*` (API key), and `/api/v1/admin/*` (`ADMIN_TOKEN`).
- **Zero Docker**: Native Linux LAN deployment (`systemd` + `go:embed`, ADR-004); MUST NEVER add Dockerfiles or `docker-compose.yml`.
- **Zero ORM / GORM**: MUST use `pgx` / `pgxpool` with explicit parameterized SQL and `RETURNING`; MUST NEVER add GORM, Ent, or SQLBoiler.
- **Zero Redis / Kafka**: MUST NEVER introduce external message brokers or caches; use PostgreSQL, in-process semaphores, and boot sweepers.
- **Zero Heavy UI Kits**: MUST use pure Tailwind CSS utility classes only; MUST NEVER add `shadcn/ui`, Element Plus, Naive UI, or similar kits.
- **Zero Phase 1 Non-Goals**: MUST NEVER add a visual drag-and-drop DAG canvas, PDF/Office parsing, local `stdio` MCP, isolated sandboxes, Marketplace, public sharing links, or a PostgreSQL `settings` table.

## Spec & Governance Routing

Read ONLY the targeted authoritative source for your task—MUST NEVER brute-force scan the entire repo:

| Task / Area | Authoritative Source |
| :--- | :--- |
| Product scope, MVP vs. cut features, risk mitigations | `specs/00-product-boundaries.md` *(immutable baseline)* |
| ADRs, L0–L5 layers, runtime, timeouts, retries, SSE, HTTP envelope, `apperr`, env config, LAN ops | `specs/01-architecture.md` |
| 14 PostgreSQL tables, JSONB rules, Qdrant payload, ghost-vector recovery, SQL constraints | `specs/02-database-schema.md` |
| Per-module HTTP/DTO contracts (once drafted) | `specs/contracts/<module>-api.md` |
| Backend Go / `net/http` / `pgx` / PostgreSQL rules | `.agents/rules/backend-go.md` *(MUST read whenever writing or reviewing Go/SQL—even in chat before `backend/` files exist)* |
| Frontend Vue 3 / TS / Tailwind rules | `.agents/rules/frontend-vue.md` *(MUST read whenever writing or reviewing Vue/TS—even in chat before `frontend/` files exist)* |
| Drafting a module API contract | `.agents/skills/module-api-contract/SKILL.md` |
| Pre-commit L2/L4 architecture & security audit | `.agents/skills/l2-domain-audit/SKILL.md` |

## Behavioral Directives

### 1. Writing Code
- MUST implement the simplest direct solution strictly scoped to what was asked—MUST NEVER create unrequested files, speculative abstractions, or unrequested dependencies.
- MUST enforce explicit `context.Context` deadlines/timeouts on every external I/O call (LLM, MCP, Qdrant, HTTP, DB).
- MUST NEVER hardcode config values, secrets, URLs, or raw error code strings; MUST load env strictly via `internal/config` and codes via `internal/apperr` (mirrored in `frontend/src/types/api.ts`).
- MUST NEVER refactor or modify unrelated modules while implementing a task.

### 2. Modifying Code
- MUST state the target module and concise change intent (1–2 sentences) before editing files.
- MUST NEVER silently break existing HTTP envelopes, error codes, 7-event SSE payloads, DB constraints, or L0–L5 import boundaries.
- MUST run `go test ./...` (including `backend/internal/arch_test.go`) after backend edits and fix all failures before reporting done.
- MUST run typecheck and `npm run build` after frontend edits and verify zero errors.

### 3. When Uncertain
- MUST stop before guessing: present **2–3 concrete trade-off options** with a recommendation for human decision.
- MUST NEVER silently invent undocumented contracts, schema columns, API endpoints, error codes, or helper signatures.
- MUST surface any conflict with `specs/00–02` explicitly and ask whether to amend the spec first.

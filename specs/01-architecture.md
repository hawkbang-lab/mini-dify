# Mini-Dify — Phase 1 System Architecture

## 1. Scope & Document Relationship

This document locks the Phase 1 system architecture, runtime fault-tolerance contract, cross-cutting HTTP/Config contracts, and deployment topology for **Mini-Dify**.

* **Immutable Scope Snapshot:** [`specs/00-product-boundaries.md`](./00-product-boundaries.md) remains intentionally untouched as our Part 1.3 baseline contract.
* **Data Model Companion:** PostgreSQL 16 and native Qdrant schemas, consistency rules, and recovery procedures live in [`specs/02-database-schema.md`](./02-database-schema.md).
* **Controlled Amendment:** **ADR-004** below supersedes the Part 1.3 Docker Compose deployment assumption with a Zero-Docker native Linux LAN deployment.

---

## 2. Tech Stack Architecture Decision Records (ADRs)

| ADR | Layer | Decision | Replaced Default | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **ADR-001** | **Backend** | **Go Modular Monolith** + `go:embed` | Python 3.12 + FastAPI | Compile-time type guardrails catch AI-generated errors before runtime; native goroutines and `context.Context` fit SSE streaming and remote HTTP/SSE MCP I/O; produces a single static binary using `//go:embed all:dist` with a Git-tracked `backend/web/dist/.gitkeep` so fresh clones compile cleanly before `vite build`. |
| **ADR-002** | **Frontend** | **Vue 3 + TypeScript + Vite + pure Tailwind CSS** *(SPA)* | React + `shadcn/ui` | Keeps Vite SPA and Tailwind CSS while adopting Vue 3 SFCs (`<script setup lang="ts">` + `<template>`) to eliminate React `useEffect`/stale-closure bugs in streaming SSE views; pure Tailwind atomic utilities avoid `shadcn/ui` boilerplate bloat during AI-assisted coding. |
| **ADR-003** | **Storage** | **PostgreSQL 16 + dedicated native Qdrant** | `pgvector` *(PostgreSQL extension)* | PostgreSQL 16 is explicitly chosen over MySQL for native `JSONB` + GIN indexing, transactional DDL during AI-generated migrations, native `UUID`/`RETURNING` with Go (`pgx`), and future full-text search. Native Qdrant (lightweight Rust binary) replaces `pgvector` for fast Payload filtering on RAG source citations. |
| **ADR-004** | **Deployment** *(Spec Amendment to Part 1.3)* | **Zero-Docker Native Linux (LAN Ubuntu Server)** | Single-host Docker Compose | Developer laptops run **only** `go run` + `npm run dev` (zero local DBs, zero Docker) connecting to LAN PostgreSQL & Qdrant via `.env`. Production deploys the single Go binary (embedding the Vue 3 SPA via `go:embed`) to the same Ubuntu Server, managed alongside native PostgreSQL & Qdrant by `systemd` (optionally fronted by native Nginx/Caddy). |

> **Snapshot Integrity:** ADR-004 is recorded strictly in this document so `specs/00-product-boundaries.md` stays immutable as the Part 1.3 Git snapshot.

---

## 3. 6-Layer (L0–L5) Domain-Sliced Go Modular Monolith

### 3.1 Repository Directory Tree

```text
mini-dify/
├── specs/
│   ├── 00-product-boundaries.md           # Immutable Part 1.3 scope snapshot
│   ├── 01-architecture.md                 # This document (ADRs, L0–L5, runtime, HTTP, LAN ops)
│   └── 02-database-schema.md              # 14-table PostgreSQL 16 + native Qdrant schema
├── frontend/                              # Vue 3 + TS + Vite + pure Tailwind CSS SPA
│   ├── index.html
│   ├── vite.config.ts                     # Dev proxy /api -> :8080; build outDir -> ../backend/web/dist
│   └── src/
│       ├── views/
│       │   ├── chat/                      # Read-only Streaming Chat console (zero mutation UI)
│       │   └── admin/                     # Providers, MCP, Knowledge, Agents, JSON DAG & I/O Inspector, Logs
│       ├── composables/                   # Typed SSE stream reader, API client, operator header
│       └── types/
│           └── api.ts                     # Response/Error code constants mirrored from internal/apperr
└── backend/
    ├── go.mod
    ├── migrations/                        # Numbered SQL migrations (PostgreSQL transactional DDL)
    ├── web/
    │   ├── embed.go                       # //go:embed all:dist -> exposes fs.FS to L5
    │   └── dist/
    │       └── .gitkeep                   # Git-tracked placeholder so fresh clones compile pre-vite build
    ├── cmd/
    │   └── server/                        # [L5] Composition Root (DI wiring, canary, sweeper, HTTP server)
    │       └── main.go
    └── internal/
        ├── arch_test.go                   # Automated import DAG + json:"-" + os.Getenv AST guardrails
        ├── config/                        # [L0] Env loading (.env / systemd), SecretString, fail-fast checks
        ├── apperr/                        # [L0] Single source of truth: CodeOK + 9 semantic error codes
        ├── platform/                      # [L1] Infrastructure adapters
        │   ├── db/                        # pgxpool init, tx helper, migration runner
        │   ├── qdrant/                    # Native Qdrant client, prefixing, wait=true deletes
        │   └── crypto/                    # Versioned AES-256-GCM envelope & SHA-256 API key hashing
        ├── provider/                      # [L2] Model provider registry, LLM/Embedding clients, circuit breaker
        ├── mcp/                           # [L2] Remote HTTP/SSE MCP registry, discovery, timed invocation
        ├── knowledge/                     # [L2] TXT/MD ingestion, Markdown chunker, Qdrant RAG + citations
        ├── agent/                         # [L2] Agent config CRUD (model + prompt + KB + MCP bindings)
        ├── workflow/                      # [L2] Minimal JSON DAG CRUD, schema_version=1 & cycle validation
        ├── runlog/                        # [L2] Persistent per-run logs, step traces, tokens, operator ID
        ├── workspace/                     # [L2] API keys & raw JSON export/import portability
        ├── runtime/                       # [L3] Unified LLM/MCP/RAG execution engine (Agent + JSON DAG)
        └── api/                           # [L4] HTTP/SSE router, route-split auth middleware, DTO mappers
```

### 3.2 Standardized L2 Internal File Layout

Every L2 package follows a predictable 3–4 file structure (plus at most one focused domain helper where justified):

| File | Responsibility |
| :--- | :--- |
| `model.go` | DB storage structs, domain value objects, and narrow consumer port interfaces. |
| `repo.go` | Parameterized PostgreSQL SQL (`pgx`, native `UUID`, `RETURNING`, `JSONB`), plus Qdrant calls in `knowledge`. |
| `service.go` | Business validation, orchestration, and secret encryption/decryption via L1 `platform/crypto`. |
| `codec.go` *(when JSONB / import-export is used)* | Typed `JSONB` marshal/unmarshal, strict `DisallowUnknownFields()` write validation (`workflow`), and JSON portability (`workspace`). |
| *Focused helper (only where needed)* | `provider/client.go` (OpenAI-compatible LLM/embedding + MCP schema adapter), `mcp/client.go` (remote HTTP/SSE MCP + timeouts), `knowledge/chunker.go` (heading & fenced-code-block-preserving Markdown splitter). |

### 3.3 Strict DB Model vs. API DTO Boundary

* **Explicit Mapping in L4 (`internal/api`):** Every handler maps L2 domain/storage structs to dedicated Request/Response DTOs before marshaling JSON. Marshaling L2 storage structs directly via `json.Encoder` is strictly forbidden.
* **Zero-Secret Serialization (Defense-in-Depth):**
  1. All sensitive storage fields (`*_ciphertext`, `key_hash`, `nonce`, secret tokens) **must** carry `json:"-"` tags on L2 structs.
  2. API Response DTOs expose safe derived metadata only (e.g., `has_api_key: bool`, `api_key_hint: string`, `key_prefix: string`, `updated_at`), never ciphertext or hashes.
  3. Plaintext Service API keys are returned **exactly once** on creation via a dedicated `CreateKeyResponse` DTO.

### 3.4 Downward-Only Dependency Matrix & Cross-Domain Ports

| Layer | Packages | Allowed Internal Imports | Strictly Forbidden |
| :--- | :--- | :--- | :--- |
| **L0** | `config`, `apperr` | *None* (stdlib only) | L1–L5 |
| **L1** | `platform/{db,qdrant,crypto}` | L0 | L1 sibling imports, L2–L5 |
| **L2** | `provider`, `mcp`, `knowledge`, `agent`, `workflow`, `runlog`, `workspace` | L0, L1 | **Any other L2 package**, L3–L5 |
| **L3** | `runtime` | L0, L2 *(via domain types/ports)* | L1 direct DB/Qdrant writes, L4–L5 |
| **L4** | `api` | L0, L2 *(services/models for CRUD)*, L3 | **L1 (`platform/*` direct)**, L5 |
| **L5** | `cmd/server` | L0–L4, `backend/web` | *(None — sole composition root)* |

**Cross-Domain Wiring (Zero Horizontal L2 Imports):**
When an L2 package depends on another L2 capability, the **consumer** defines a narrow interface in its `model.go` and **`cmd/server/main.go` (L5)** injects the adapter:

* **`knowledge` → `provider`:** `knowledge` declares `Embedder` (`Embed(ctx, modelID, texts)`); L5 wires `provider.Service`.
* **`provider` / `mcp` / `knowledge` → `agent` & `workflow`:** Each declares `ReferenceChecker` (`CheckInUse(ctx, resourceID)`); L5 composes an adapter checking `agents` and `workflows` bindings before delete (`409 CONFLICT`).
* **`workspace` → `agent` & `workflow`:** `workspace` declares `ConfigExporter` / `ConfigImporter` for raw JSON portability; L5 wires both services.

### 3.5 Automated Guardrails (`backend/internal/arch_test.go`)

Executed automatically on every `go test ./...`:

| Check | Mechanism | Failure Condition |
| :--- | :--- | :--- |
| **1. Import DAG Check** | `go list -json ./internal/... ./cmd/...` | Any import violating `targetLayer < sourceLayer`, any horizontal L2-to-L2 import, any L1 sibling import, or any L4 (`api`) → L1 (`platform/*`) import. |
| **2. Secret JSON Tag Check** | Go `go/ast` walker across `internal/` | Any struct field matching `*_ciphertext` or `key_hash` lacking a `json:"-"` struct tag. |
| **3. Env Access Ban** | Go `go/ast` walker across non-test files outside `internal/config` | Any call to `os.Getenv`, `os.LookupEnv`, or `syscall.Getenv`. |

---

## 4. Unified Execution Engine (`internal/runtime`) & Fault-Tolerance Contract

### 4.1 Single Shared Execution Path

Agents and minimal JSON DAG Workflows share **one unified runtime** to avoid dual-engine complexity while guaranteeing identical timeouts, retries, circuit breaking, loop caps, citations, SSE events, and audit logs:

```text
  [Read-Only Chat SSE]   [Service REST/SSE API]   [Admin Workflow Step Tester]
            \                      |                         /
             +---------------------+------------------------+
                                   v
                 internal/runtime (L3 — Unified Engine)
            +----------------------------------------------+
            |  AgentRunner              DAGRunner          |
            |  (bounded ReAct loop)     (topo-sorted DAG)  |
            |         \                      /             |
            |          v                    v              |
            |           Shared StepExecutor                |
            |  • InvokeLLM (stream/non-stream via provider)|
            |  • RetrieveKB (Qdrant + PG ready hydration)  |
            |  • CallMCPTool (remote HTTP/SSE + timeout)   |
            |  • Guards: max_iterations, timeouts, cancel  |
            |  • EventSink (7-event SSE) + RunRecorder     |
            +----------------------------------------------+
```

* **`AgentRunner`:** Runs one bounded loop (`iter <= max_iterations`): optional `RetrieveKB` → streaming `InvokeLLM` → if tool calls requested, `CallMCPTool` and append results → repeat until final answer or iteration cap.
* **`DAGRunner`:** Validates topological order over the fixed Phase 1 node set (`start`, `kb_retrieve`, `llm`, `mcp_tool`, `end` — zero loops, zero parallel fan-out), resolves `{{node_id.output}}` bindings from `RunState`, dispatches every node through the same `StepExecutor`, and emits `step_snapshot` events for the workflow I/O inspector.

### 4.2 Context & Timeout Hierarchy

| Scope | Env Key | Default | Hard Cap | Enforcement Behavior |
| :--- | :--- | :--- | :--- | :--- |
| Agent total run ceiling | `AGENT_RUN_MAX_DURATION` | `180s` | `180s` *(configurable)* | Root `context.WithTimeout` for the entire Agent run. |
| JSON DAG total run ceiling | `DAG_RUN_MAX_DURATION` | `300s` | `300s` *(configurable)* | Root `context.WithTimeout` across all DAG steps. |
| Remote MCP tool call | `MCP_TOOL_TIMEOUT_DEFAULT` / `MCP_TOOL_TIMEOUT_MAX` | `15s` | `60s` | Child context clamped to `min(tool_timeout, MCP_TOOL_TIMEOUT_MAX, remaining_run_budget)`. |
| LLM TTFT watchdog | `LLM_TTFT_TIMEOUT` | `30s` | — | Cancels upstream HTTP stream if first byte/token is not received within `30s`. |
| LLM chunk-idle watchdog | `LLM_CHUNK_IDLE_TIMEOUT` | `30s` | — | Sliding timer reset on every chunk; cancels hung mid-stream responses. |
| KB retrieval (Embed + Qdrant + PG) | `KB_RETRIEVE_TIMEOUT` | `10s` | — | Single child context covering query embedding, Qdrant search, and PG hydration. |
| Connectivity test | `CONNECTIVITY_TEST_TIMEOUT` | `10s` | — | Fixed timeout for Admin Provider & MCP **"Test Connection"** endpoints. |
| Cancelled audit persistence | *(internal constant)* | `5s` | `5s` | On client disconnect, deferred `RunRecorder` detaches via `context.WithoutCancel(ctx)` + `5s` deadline to persist `status = 'cancelled'` & partial `step_traces`. |

**SSE-Safe `http.Server` Timeouts (`cmd/server`):**

| Setting | Value | Rationale |
| :--- | :--- | :--- |
| `ReadHeaderTimeout` | `10s` | Mitigates Slowloris header stalls. |
| `IdleTimeout` | `120s` | Reclaims idle LAN keep-alive connections. |
| `WriteTimeout` | `0` *(disabled)* | Prevents Go from terminating long-lived SSE streams; bounded instead by run `context.Context` + per-flush `http.NewResponseController(w).SetWriteDeadline(now + 15s)`. |

### 4.3 Classified Upstream Retry Matrix & Per-Provider Circuit Breaker

| Upstream Error Class | Retry? | Max Retries | Backoff Policy | Stream Boundary Rule |
| :--- | :--- | :--- | :--- | :--- |
| Network / dial / reset / EOF | **Yes** | `2` | Jittered linear (`500ms`, `1500ms`) | **Pre-first-byte or non-streaming only.** Never retry after first SSE token is flushed. |
| HTTP `500`, `502`, `503`, `504` | **Yes** | `2` | Jittered linear (`500ms`, `1500ms`) | **Pre-first-byte or non-streaming only.** |
| HTTP `429` (Rate Limit) | **Yes** | `2` | Exponential backoff + jitter (`1s`, `3s`; honor `Retry-After` if within remaining budget) | **Pre-first-byte or non-streaming only.** |
| HTTP `400`, `401`, `403` (and `404`, `422`) | **NEVER** | `0` | Immediate fail | Never retry bad credentials, permissions, or malformed payloads. |
| `context.Canceled` / `DeadlineExceeded` | **NEVER** | `0` | Immediate fail | Respect caller disconnect and timeout ceilings immediately. |

**Lightweight In-Memory Per-Provider Circuit Breaker (`internal/provider`):**
Pure stdlib (`sync.Mutex` + map keyed by `provider_id`), zero external libraries:

| State | Transition / Condition | Behavior |
| :--- | :--- | :--- |
| **Closed** | Default healthy state | Calls pass through; consecutive network/`5xx` failures increment counter (`400`/`401`/`403` and `context.Canceled` ignored). |
| **Open** | `5` consecutive qualifying failures | Fails fast for `30s` with `UPSTREAM_LLM_ERROR` without stalling healthy providers. |
| **Half-Open** | After `30s` cooldown expires | Permits **1 probe request**; success resets to **Closed**, failure re-opens for `30s`. |

### 4.4 Graceful Agent Loop Breaker

| Parameter / Step | Contract |
| :--- | :--- |
| **Iteration Cap** | `AGENT_MAX_ITERATIONS_DEFAULT = 5`, hard cap `AGENT_MAX_ITERATIONS_CAP = 15` (validated on Agent save and clamped at runtime). |
| **Trigger Condition** | Agent hits `iteration == max_iterations` and the LLM still emits tool calls instead of a final answer. |
| **Graceful Synthesis** | Halt further MCP tool execution → disable tool definitions (`tools = nil`) → append a synthesis system instruction → execute **one final `LLMStep`** over gathered results (within remaining `AGENT_RUN_MAX_DURATION`). |
| **Observability** | Record `AGENT_LOOP_LIMIT` in SSE `done.warning_code`, final `step_snapshot`, and PostgreSQL `execution_runs.warning_code`. |

### 4.5 Unified 7-Event SSE Protocol

* **Required Headers:** `Content-Type: text/event-stream; charset=utf-8`, `Cache-Control: no-cache, no-transform`, `X-Accel-Buffering: no`, `X-Request-ID: <id>`.
* **Keepalive:** Emit `: keepalive\n\n` every **`15s`** of stream inactivity.
* **Terminal Exclusivity:** A stream ends with at most **one** terminal event (`done` **or** `error`). Client disconnects (`cancelled` / `client_cancelled`) are recorded strictly as a `runlog` DB status and are **never** emitted in SSE `done`.

| Event Name | Emitted By | Core JSON Payload Fields | Purpose |
| :--- | :--- | :--- | :--- |
| `token` | Agent & DAG LLM step | `run_id`, `step_id`, `text` | Incremental streamed text delta. |
| `tool_call_start` | Agent & DAG MCP step | `run_id`, `step_id`, `call_id`, `server_id`, `tool_name`, `arguments` | Notifies UI a remote MCP call started. |
| `tool_call_result` | Agent & DAG MCP step | `run_id`, `step_id`, `call_id`, `status`, `output`, `error_code`, `duration_ms` | Surfaces structured tool output or `MCP_TOOL_TIMEOUT`. |
| `step_snapshot` | Agent & DAG | `run_id`, `step_id`, `node_type`, `status`, `input`, `output`, `tokens`, `latency_ms`, `error_code` | Step-by-step I/O inspection for DAG debugging & Agent traces. |
| `citations` | Agent & DAG KB step | `run_id`, `step_id`, `items[]` (`doc_id`, `doc_title`, `heading_path`, `chunk_id`, `score`, `snippet`) | Attaches Markdown-aware RAG source citations. |
| `done` | Terminal (success / synthesis) | `run_id`, `status` (`completed`), `finish_reason`, `warning_code`, `usage`, `latency_ms` | Final completion event. Never emits `cancelled`. |
| `error` | Terminal (failure) | `run_id`, `code`, `message`, `request_id`, `retryable` | Final structured error event (sanitized on 5xx). |

---

## 5. Zero-RBAC `/api/v1/` Route Split, Envelope, Pagination & Errors

### 5.1 Physical Route Isolation (`internal/api`)

| Route Prefix | Auth Mechanism | Posture | Scope |
| :--- | :--- | :--- | :--- |
| `/healthz` | None *(LAN-scoped via `ufw`)* | Read-only probe | Liveness + PostgreSQL/Qdrant connectivity check (zero secrets). |
| `/api/v1/chat/*` | None *(Zero-RBAC internal LAN)* | **Read-only** | List published agents, read conversations/messages, stream chat runs. Zero config-mutation routes mounted. |
| `/api/v1/service/*` | `Authorization: Bearer <api_key>` *(SHA-256 `key_hash`)* | Programmatic execution | REST & SSE agent/workflow invocation for internal scripts and tools. |
| `/api/v1/admin/*` | `Authorization: Bearer <ADMIN_TOKEN>` *(constant-time compare)* | Full Admin CRUD | Providers, MCP servers, KBs *(incl. `POST /api/v1/admin/kbs/{id}/reconcile`)*, Agents, JSON DAGs + step tester, Run Logs, API keys, JSON export/import. |

### 5.2 Attribution & Correlation Headers

| Header | Regex Rule | Missing Behavior | Invalid Format | Propagation |
| :--- | :--- | :--- | :--- | :--- |
| `X-Request-ID` | `^[a-zA-Z0-9._-]{1,64}$` | Auto-generate UUIDv7 | `400 INVALID_ARGUMENT` | Echoed in response header, REST `request_id`, SSE `error`, `execution_runs.request_id`, and `slog`. |
| `X-Operator-ID` | `^[a-zA-Z0-9._@-]{1,64}$` *(allows `@` for corporate emails)* | `/admin/*` writes & runs: `400 INVALID_ARGUMENT`; `/chat/*`: `"anonymous"`; `/service/*`: `key:<key_prefix>` | `400 INVALID_ARGUMENT` | Persisted on runs, config `updated_by` / `uploaded_by` / `created_by`, and `slog`. |

### 5.3 Unified REST Envelope & Dual Pagination

All non-SSE endpoints return one envelope:
```json
{ "code": "OK", "message": "ok", "data": {}, "request_id": "<id>" }
```

| Target Tables | Strategy | Params & Bounds | Response `data` Shape |
| :--- | :--- | :--- | :--- |
| Config tables (`providers`, `mcp_servers`, `knowledge_bases`, `documents`, `agents`, `workflows`, `api_keys`) | **OFFSET** | `page >= 1`, `page_size` `1..100`, hard cap **`page * page_size <= 10000`** | `{ items, page, page_size, total }` |
| High-growth tables (`messages`, `execution_runs`) | **UUIDv7 Cursor** | `cursor` *(optional UUIDv7)*, `limit` `1..100` *(default `20`)*; `WHERE id < $1 ORDER BY id DESC LIMIT $2` *(fetch `limit + 1`)* | `{ items, next_cursor, has_more }` |

### 5.4 `internal/apperr` — Single Source of Truth for Codes

`internal/apperr` defines **all** typed response/error code constants (including `CodeOK = "OK"` and the 9 semantic error codes below). These constants are mirrored in `frontend/src/types/api.ts`; hardcoded raw code strings in handlers or services are **forbidden**.

| Constant / Code String | HTTP Status | Sanitization & Semantics |
| :--- | :--- | :--- |
| `CodeOK` (`"OK"`) | `200` / `201` | Successful REST envelope response. |
| `CodeInvalidArgument` (`"INVALID_ARGUMENT"`) | `400` | Validation error, bad header/cursor/pagination bounds, invalid JSON DAG schema or cycle. |
| `CodeUnauthorized` (`"UNAUTHORIZED"`) | `401` | Missing/invalid `ADMIN_TOKEN` or Service Bearer API key. |
| `CodeNotFound` (`"NOT_FOUND"`) | `404` | Target resource ID does not exist. |
| `CodeConflict` (`"CONFLICT"`) | `409` | Unique constraint violation (incl. duplicate doc hash in same KB) or blocked delete via `ReferenceChecker`. |
| `CodeKBEmbeddingMismatch` (`"KB_EMBEDDING_MISMATCH"`) | `422` | KB's locked embedding model/dimension mismatches query or ingestion model. |
| `CodeMCPToolTimeout` (`"MCP_TOOL_TIMEOUT"`) | `504` | Remote HTTP/SSE MCP call exceeded per-tool timeout (also used in SSE `tool_call_result`). |
| `CodeAgentLoopLimit` (`"AGENT_LOOP_LIMIT"`) | `200` *(SSE/runlog warning)* / `422` *(strict/failed synthesis)* | Hard max reasoning-iteration cap hit; synthesis executed with `tools = nil`. |
| `CodeUpstreamLLMError` (`"UPSTREAM_LLM_ERROR"`) | `502` | Upstream LLM/embedding failure, malformed stream, or open circuit breaker. |
| `CodeInternalError` (`"INTERNAL_ERROR"`) | `500` | Catch-all error. **Strict 5xx rule:** log full cause + `request_id` internally via `slog`; return generic message only — **never** leak SQL, `pgx` errors, host internals, or stack traces. |

---

## 6. Env-First Configuration Contract (`internal/config`)

* **Single Source of Truth:** Parsed **once** at startup into an immutable typed `Config` struct (`APP_ENV=dev` reads local `.env`; `APP_ENV=prod` reads `systemd` `EnvironmentFile=/etc/mini-dify/prod.env` with `chmod 0600`). No settings table exists in PostgreSQL.
* **`SecretString` Wrapper:** Wraps `MINI_DIFY_MASTER_KEY`, `ADMIN_TOKEN`, `DATABASE_URL`, and `QDRANT_API_KEY`. Implements `String()`, `GoString()`, `MarshalJSON()`, and `slog.LogValuer` returning `"[REDACTED]"`. Raw values are accessed only inside L1 adapters and L4 auth middleware.
* **Boot-Time Decryption Canary:** Before binding the HTTP listener, `cmd/server` reads at most one existing non-null `api_key_ciphertext` (or `auth_token_ciphertext`) row and verifies AES-256-GCM decryption (discarding plaintext immediately). Any GCM tag failure **fatal-aborts boot**, preventing silent runtime failure or mixed-key corruption.
* **Error & DSN Log Redaction:** `platform/db` logs `host/db` only (never raw DSN); `provider` and `mcp` strip URL userinfo and `Authorization` headers before wrapping errors.

### 6.1 Fail-Fast Startup Validation Table

| Env Variable | Type | Required | Default | Validation Rule |
| :--- | :--- | :--- | :--- | :--- |
| `APP_ENV` | `string` | Yes | — | Must be `dev` or `prod`. |
| `HTTP_ADDR` | `string` | No | `127.0.0.1:8080` (`prod`) / `:8080` (`dev`) | Valid `host:port`. |
| `DATABASE_URL` | `SecretString` | Yes | — | Valid `postgres://` URI; `dev` must enforce TLS (`sslmode=require` or `verify-*`). |
| `QDRANT_URL` | `string` | Yes | — | Valid `http(s)://` base URL. |
| `QDRANT_API_KEY` | `SecretString` | **Yes (`dev` & `prod`)** | — | Non-empty required in **both** `dev` and `prod` (LAN Qdrant enforces API key auth everywhere). |
| `QDRANT_COLLECTION_PREFIX` | `string` | Yes | — | Matches `^[a-z0-9_]{1,24}$` (e.g., `dev_`, `prod_`). |
| `MINI_DIFY_MASTER_KEY` | `SecretString` | Yes | — | Decodes to exact `32` bytes (AES-256-GCM). |
| `ADMIN_TOKEN` | `SecretString` | Yes | — | Minimum `32` characters. |
| `AGENT_RUN_MAX_DURATION` | `duration` | No | `180s` | Must be `> 0`. |
| `DAG_RUN_MAX_DURATION` | `duration` | No | `300s` | Must be `> 0`. |
| `MCP_TOOL_TIMEOUT_DEFAULT` | `duration` | No | `15s` | `0 < default <= max`. |
| `MCP_TOOL_TIMEOUT_MAX` | `duration` | No | `60s` | `default <= max <= 60s`. |
| `LLM_TTFT_TIMEOUT` | `duration` | No | `30s` | Must be `> 0`. |
| `LLM_CHUNK_IDLE_TIMEOUT` | `duration` | No | `30s` | Must be `> 0`. |
| `KB_RETRIEVE_TIMEOUT` | `duration` | No | `10s` | Must be `> 0`. |
| `CONNECTIVITY_TEST_TIMEOUT` | `duration` | No | `10s` | Must be `> 0`. |
| `AGENT_MAX_ITERATIONS_DEFAULT` | `int` | No | `5` | `1 <= default <= cap`. |
| `AGENT_MAX_ITERATIONS_CAP` | `int` | No | `15` | `default <= cap <= 15`. |
| `INDEXING_MAX_CONCURRENCY` | `int` | No | `2` | `>= 1` (bounds concurrent Markdown indexing goroutines). |
| `MAX_CONCURRENT_RUNS` | `int` | No | `50` | `>= 1` (atomic active-run cap protecting single-host RAM/sockets). |
| `MAX_UPLOAD_BYTES` | `int64` | No | `5242880` | `1..5242880` (`5MB` hard cap matching DB `CHECK`). |
| `DB_POOL_MAX_CONNS` | `int32` | No | `25` | `>= 5` (sized below PostgreSQL `max_connections`). |

### 6.2 Cross-Field Safety Guards

| Condition | Startup Outcome |
| :--- | :--- |
| `APP_ENV == "dev"` AND (`QDRANT_COLLECTION_PREFIX` contains `prod` OR `DATABASE_URL` DB name ends with `_prod` / contains `prod`) | **Fatal abort** (blocks dev from touching prod stores). |
| `APP_ENV == "prod"` AND (`QDRANT_COLLECTION_PREFIX` contains `dev` OR `DATABASE_URL` DB name ends with `_dev`) | **Fatal abort** (blocks prod from pointing at dev stores). |
| `QDRANT_API_KEY` is empty in **either** `dev` or `prod` | **Fatal abort** (no unauthenticated Qdrant allowed). |

---

## 7. Dual-Mode LAN Topology, Security & Resource Guardrails

```text
  [Developer Laptop — Local Dev]                 [Internal LAN Ubuntu Server — Single Host]
  ┌────────────────────────────┐                 ┌──────────────────────────────────────────────┐
  │ npm run dev (Vite :5173)   │                 │ Nginx / Caddy (:80/:443)                     │
  │   └─ proxy /api -> :8080   │                 │   ├─ Static SPA (Gzip/Brotli, immutable)     │
  │ go run ./cmd/server (:8080)│                 │   └─ /api/* SSE (buffering OFF, gzip OFF)    │
  │   (APP_ENV=dev, no embed)  │                 │                      │                       │
  └─────────────┬──────────────┘                 │                      v                       │
                │ TLS + scram-sha-256 (:5432)    │ mini-dify.service (Go binary + go:embed)     │
                │ Qdrant API Key (:16333)        │   └─ 127.0.0.1:8080 (MemoryMax, LimitNOFILE) │
                │ (ufw: dev IP/CIDR ONLY)        │                      │                       │
                └───────────────────────────────>│ postgresql.service (:5432, MemoryMax)        │
                                                 │   ├─ minidify_prod (127.0.0.1 ONLY)          │
                                                 │   └─ minidify_dev  (hostssl, dev IP/CIDR)    │
                                                 │                                              │
                                                 │ qdrant-prod.service (127.0.0.1 ONLY)         │
                                                 │   └─ HTTP :6333 / gRPC :6334 (<PROD_KEY>)    │
                                                 │ qdrant-dev.service  (LAN, dev IP/CIDR ONLY)  │
                                                 │   └─ HTTP :16333 / gRPC :16334 (<DEV_KEY>)   │
                                                 └──────────────────────────────────────────────┘
```

### 7.1 Process & Network Controls

* **Dual Native Qdrant Isolation:** Because Qdrant OSS uses one global static `service.api_key` per process (no per-collection ACLs) and binds both HTTP and gRPC ports, production and development run as **two separate `systemd` units** with distinct storage paths, keys, and non-overlapping ports:
  * `qdrant-prod.service`: `host: 127.0.0.1` *(unreachable from LAN)*, HTTP `6333`, gRPC `6334`, `/var/lib/qdrant-prod`, `<PROD_KEY>`.
  * `qdrant-dev.service`: `host: <UBUNTU_LAN_IP>`, HTTP `16333`, gRPC `16334` *(avoids `:6334` collision)*, `/var/lib/qdrant-dev`, `<DEV_KEY>`.
* **`systemd` Resource Guardrails:** Set `MemoryMax` and `LimitNOFILE=65536` on `mini-dify.service`, `postgresql.service`, and `qdrant-prod.service`, with `Restart=on-failure` and `EnvironmentFile=/etc/mini-dify/prod.env` (`chmod 0600`).
* **`ufw` (Default Deny Incoming):**
  * `80/tcp`, `443/tcp`: Internal LAN engineering subnet (`<LAN_SUBNET>`).
  * `5432/tcp` (PostgreSQL) & `16333/tcp` (dev Qdrant HTTP; `16334/tcp` if gRPC): **Only** the developer's DHCP-reserved static IP or narrow trusted dev CIDR.
  * `22/tcp` (SSH): Admin/dev IP only.
* **PostgreSQL (`postgresql.conf` & `pg_hba.conf`):** Enable `ssl = on` and `listen_addresses = 'localhost,<UBUNTU_LAN_IP>'`:
  * `host    minidify_prod  minidify_prod  127.0.0.1/32        scram-sha-256`
  * `hostssl minidify_dev   minidify_dev   <DEV_IP_OR_CIDR>    scram-sha-256`
* **Reverse Proxy Rules:**
  * **Static SPA (`/` and `/assets/*`):** Enable Gzip/Brotli compression, immutable cache headers on hashed assets, and SPA fallback to `index.html`.
  * **Nginx (SSE paths):** `proxy_buffering off;`, `proxy_cache off;`, `gzip off;`, `proxy_http_version 1.1;`, `proxy_set_header Connection "";`, `proxy_read_timeout 300s;`.
  * **Caddy (SSE paths):** Apply `encode zstd gzip` only to non-SSE routes; configure `reverse_proxy 127.0.0.1:8080 { flush_interval -1 }` on streaming endpoints.
* **Hard Concurrency Rule — Zero Network I/O Inside DB Transactions:** Never hold a `pgx.Tx` across LLM, embedding, Qdrant, or MCP HTTP calls. Always perform: short PG read → release conn → external network I/O → short PG write. Bound Markdown indexing via an in-process semaphore (`INDEXING_MAX_CONCURRENCY = 2`, `<= 32` chunks/embedding batch) and active runs via `MAX_CONCURRENT_RUNS = 50`.

---

## 8. 50-User Bottleneck Forecast & 3-Stage Scaling Roadmap

### 8.1 50-User Bottleneck Forecast ("Now vs. Skip")

| Priority | Bottleneck | Trigger Condition | Phase 1? | Low-Cost Quick Win / Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **P0** | **PG Pool Starvation** | Holding `pgx.Tx` across 15–60s LLM/MCP I/O under 15+ concurrent users. | **NOW** | Zero network I/O inside DB tx + `DB_POOL_MAX_CONNS = 25`. |
| **P0** | **Upstream LLM/MCP Stalls** | Hung provider or dead remote MCP stalls goroutines and SSE. | **NOW** | Per-provider circuit breaker, `15s/60s` MCP timeouts, `30s` TTFT/idle watchdog, `15s` keepalive. |
| **P0** | **SPA Load & SSE Buffering** | Large Vue bundle over VPN/LAN or proxy-buffered streaming tokens. | **NOW** | Nginx/Caddy Gzip/Brotli + immutable `/assets/*`; `gzip off` / `flush_interval -1` on SSE. |
| **P1** | **Concurrent `5MB` Indexing** | 3–5 concurrent Markdown uploads spiking heap/embedding `429`s. | **NOW** | Buffered channel semaphore (`INDEXING_MAX_CONCURRENCY = 2`) + `<= 32`-chunk batches. |
| **P1** | **Run Trace & Log Bloat** | Huge MCP outputs or slow `OFFSET` queries on `execution_runs`. | **NOW** | `64KB` UTF-8 step truncation + UUIDv7 cursor pagination. |
| **P2** | **Qdrant Search / RAM** | `< 100k` chunks (~600MB RAM for 1536-dim float32, lean payload). | **SKIP** | Native Qdrant serves 50 users in `< 10ms` on one host. |
| **P2** | **Go SSE Goroutine / CPU** | 50 concurrent SSE streams (`< 50MB` RAM, `< 2%` CPU). | **SKIP** | Single Go binary handles thousands of SSE connections easily. |
| **P2** | **External Broker / Cache** | `< 100` uploads/day, `< 1,000` runs/day. | **SKIP** | Avoid Kafka/Redis ops overhead; use PG + in-process semaphore + boot sweeper. |

### 8.2 Trigger-Based 3-Stage Scaling Roadmap

| Stage | Trigger Condition | What Changes | What Stays **UNTOUCHED** | Main Engineering Challenge |
| :--- | :--- | :--- | :--- | :--- |
| **Stage 1: 50 Users** *(Phase 1 MVP)* | 20–50 engineers; `< 20` concurrent SSE; `< 100k` chunks; single LAN Ubuntu host. | Single Go binary (`go:embed`) + native PG 16 + isolated `qdrant-prod`/`qdrant-dev` (`systemd`) + Nginx/Caddy + in-process semaphore (`N=2`) & boot sweeper. | Baseline L0–L5 Modular Monolith, 14-table schema, 7-event SSE, unified `runtime`. | Isolating slow external LLM/MCP I/O from local DB pool and host memory. |
| **Stage 2: ~500 Users** *(Org-Wide)* | `> 50` concurrent SSE, `> 10k` runs/day, `execution_runs > 5M` rows, or indexing CPU `> 60%`. | 1) Split PG 16 & Qdrant to dedicated host (`.env` swap only). 2) Extract indexing to a separate `cmd/worker` binary using **PostgreSQL `FOR UPDATE SKIP LOCKED`** *(still zero Kafka/Redis)*. 3) Add monthly partitioning / 90-day archival on `execution_runs`/`run_steps` & Qdrant `int8` quantization. 4) Layer OIDC/SSO + team RBAC in L4 middleware. | **All L2 domain packages**, L3 unified `runtime`, 7-event SSE schema, Qdrant `{prefix}chunks_dim_{dim}` + Point ID=chunk UUID, Vue 3 SPA, `arch_test.go`. | Zero-downtime DB cutover and layering RBAC/SSO without breaking existing Service API keys & attribution. |
| **Stage 3: 2,000+ Users** *(Enterprise HA)* | `> 200` concurrent SSE, zero-downtime HA SLA, `> 5M` chunks, or org-wide TPM/RPM quotas. | 1) N stateless Go API replicas behind L7 LB + autoscaled `cmd/worker` pool. 2) Add Redis **only** for shared cross-replica circuit breakers & distributed TPM/RPM quotas. 3) Add PG Read Replica (logs/chat reads) + sharded Qdrant cluster + OpenTelemetry hooks in `runtime`. | **L0–L5 dependency graph**, L2 boundaries, L3 `StepExecutor` / `AgentRunner` / `DAGRunner`, REST envelope, UUIDv7 cursor API, 7-event SSE. | Distributed state coordination (shared breakers, quotas) and graceful SSE draining during rolling deploys. |

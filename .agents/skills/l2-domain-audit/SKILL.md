---
name: l2-domain-audit
description: >-
  Run a pre-commit architecture, persistence, and security audit on changes to
  backend L2 domain packages and L4 API handlers. Activate before committing or
  finalizing work in backend/internal/{provider,mcp,knowledge,agent,workflow,runlog,workspace,api}.
---

# L2/L4 Domain Architecture & Security Audit SOP

Run this checklist before committing or finalizing any backend L2 or L4 change. Every check MUST pass before reporting the change ready.

## Steps

1. **Run Automated Guardrails**
   - Execute `go test ./...` from `backend/` (confirming `backend/internal/arch_test.go` passes).
   - Verify zero violations of the L0–L5 downward-only import DAG (no L2↔L2, no L1↔L1, no L4→L1), `json:"-"` tags on all `*_ciphertext`/`key_hash` fields, and zero `os.Getenv`/`os.LookupEnv`/`syscall.Getenv` calls outside `internal/config`.

2. **Audit L4 Response Centralization, DTOs & Secret Hygiene**
   - Confirm every feature handler calls shared response/error helpers in `internal/api/response.go` with ZERO duplicated envelope structs, status mappers, or error writers.
   - Confirm the envelope `Data` field uses `json:"data"` WITHOUT `omitempty` (`"data": null` on empty/error responses).
   - Confirm every list/array field on every API Response DTO is initialized as a non-nil slice so empty lists serialize as `[]` (NEVER `null`).
   - Confirm zero L2 storage structs are marshaled directly in L4, all stored secrets use v1 AES-256-GCM (`platform/crypto`), config secrets use `SecretString`, URL userinfo/`Authorization` headers are stripped from wrapped errors, and 5xx responses log full causes + `request_id` via `slog` while returning only a generic client message.

3. **Audit PostgreSQL, Qdrant & Concurrency Rules**
   - Confirm ZERO network I/O (LLM, embedding, Qdrant, MCP HTTP) executes inside any `pgx.Tx` or held DB connection.
   - Confirm raw parameterized `pgx` SQL with `RETURNING` (zero ORM), bounded OFFSET or UUIDv7 cursor pagination, `1 <= top_k <= 20` clamps, and zero B-tree indexes on large `TEXT` columns.
   - Confirm delete paths enforce both L5-wired `ReferenceChecker` and SQLSTATE `23503`/`23505` → `apperr.CodeConflict` plus `RowsAffected() == 0` → `apperr.CodeNotFound`.
   - Confirm KB/document deletes run Qdrant-first (`wait=true`) and RAG hydration filters `AND d.status = 'ready'`.

4. **Audit Scope, HTTP Contracts, SSE & Go Hygiene**
   - Confirm zero unrequested files, speculative abstractions, or Phase 1 Non-Goals were introduced.
   - Confirm physical route split (`/chat` read-only, `/service` Bearer key, `/admin` constant-time `ADMIN_TOKEN`), `apperr.Code*` constants (zero raw code strings), `http.MaxBytesReader`, `DisallowUnknownFields()` on strict-write paths, validated `X-Request-ID` / mandatory `X-Operator-ID`, SSE `WriteTimeout = 0` + exclusive `done`/`error` termination, and zero `init()` side effects or mutable package globals.

5. **Output Audit Verdict**
   - Present a concise Pass/Fail checklist covering Steps 1–4 with exact `file:line` references for any violation.
   - Block commit until every failure is fixed and `go test ./...` passes cleanly.

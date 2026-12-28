---
name: module-api-contract
description: >-
  Draft or update a Mini-Dify module HTTP/SSE API contract under
  specs/contracts/<module>-api.md before writing implementation code.
  Activate whenever starting a new L2/L4 module or changing endpoint contracts.
---

# Module API Contract SOP

Follow this procedure whenever drafting or updating `specs/contracts/<module>-api.md` for a Mini-Dify module. You MUST complete and get human approval on the contract before writing implementation code.

## Steps

1. **Read Only the Targeted Spec Sections**
   - Read the relevant module entries in `specs/00-product-boundaries.md`, `specs/01-architecture.md`, and `specs/02-database-schema.md`.
   - Read `.agents/rules/backend-go.md` and `.agents/rules/frontend-vue.md` to ensure every contract rule aligns with Go DTO and Vue/TS client constraints.

2. **Lock Route Isolation, Auth & Action/Verb Endpoints**
   - Assign every endpoint strictly under `/api/v1/chat/*` (read-only, zero mutations), `/api/v1/service/*` (Bearer Service API key), or `/api/v1/admin/*` (`ADMIN_TOKEN` constant-time compare + mandatory `X-Operator-ID` on writes and runs).
   - Explicitly document non-CRUD action/verb endpoints where required by the domain (e.g., `POST /api/v1/admin/providers/{id}/test-connection`, `POST /api/v1/admin/mcp-servers/{id}/test-connection`, `POST /api/v1/admin/kbs/{id}/reconcile`) along with their exact timeout ceilings (such as `CONNECTIVITY_TEST_TIMEOUT = 10s`), idempotency posture, and request/response DTOs.
   - Document `X-Request-ID` and `X-Operator-ID` header requirements for every route.

3. **Define Strict Request/Response DTOs, Envelopes & Error Matrix**
   - Define exact JSON Request and Response DTOs (MUST NEVER expose `*_ciphertext`, `key_hash`, or raw storage fields; expose only safe derived metadata such as `has_api_key`, `api_key_hint`, `key_prefix`; return plaintext Service API keys strictly once on creation).
   - Specify the unified REST envelope (`code`, `message`, `data`, `request_id`) with explicit `"data": null` on empty or error responses (NO `omitempty` on `data`).
   - Specify the **empty-list `[]` rule**: every list/array field in every API Response DTO MUST serialize as `[]` and MUST NEVER serialize as `null` (enforced via non-nil slice initialization in Go DTO mappers).
   - Specify pagination mode per list endpoint: OFFSET (`page >= 1`, `page_size` `1..100`, `page * page_size <= 10000`) for config tables, or UUIDv7 cursor (`cursor`, `limit` `1..100`, `{ items, next_cursor, has_more }`) for `messages` and `execution_runs`.
   - Map every validation, auth, conflict, not-found, timeout, and upstream failure strictly to `internal/apperr` constants (`CodeOK` + 9 semantic error codes) with ZERO raw invented codes.

4. **Define Runtime, SSE & Data Consistency Rules**
   - For streaming endpoints, specify the exact subset of the locked 7 SSE events (`token`, `tool_call_start`, `tool_call_result`, `step_snapshot`, `citations`, `done`, `error`), `15s` keepalive, and mutually exclusive `done`/`error` termination.
   - For delete endpoints on referenced resources, document both the L5-wired `ReferenceChecker` check and PostgreSQL `ON DELETE RESTRICT` (`23503`) → `409 CONFLICT`.
   - For KB/document routes, document Qdrant-first (`wait=true`) deletion, `<= 5MB` `.md`/`.txt` upload caps, `UNIQUE (kb_id, content_sha256)` → `409 CONFLICT`, `top_k` `1..20` bounds, and `d.status = 'ready'` hydration.

5. **Gate Against Non-Goals & Pause for Sign-Off**
   - Verify ZERO Phase 1 Non-Goals (`specs/00-product-boundaries.md`) leaked into the contract.
   - Write the contract to `specs/contracts/<module>-api.md` with sections: `1. Scope & Routes`, `2. Auth & Headers`, `3. Endpoints & DTOs` (including verb endpoints), `4. Error & Status Matrix`, `5. Consistency, Timeouts & SSE`, and `6. Open Decisions` (2–3 concrete trade-off options if any decision remains).
   - Pause and request human approval before starting implementation.

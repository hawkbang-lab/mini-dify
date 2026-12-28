# Mini-Dify — Provider Module API Contract (Phase 1)

> **Status:** Draft — Awaiting Human Sign-Off before L2/L4 implementation
> **Companions:** [`specs/00-product-boundaries.md`](../00-product-boundaries.md) · [`specs/01-architecture.md`](../01-architecture.md) · [`specs/02-database-schema.md`](../02-database-schema.md)
> **Rules:** [`.agents/rules/backend-go.md`](../../.agents/rules/backend-go.md) · [`.agents/rules/frontend-vue.md`](../../.agents/rules/frontend-vue.md)
> **Layer Ownership:** L2 `backend/internal/provider` (`model.go`, `repo.go`, `service.go`, `client.go`) · L4 `backend/internal/api` (DTO mappers & HTTP handlers) · L5 `backend/cmd/server/main.go` (`ReferenceChecker` wiring)

---

## 1. Scope & Routes

### 1.1 Scope

This contract defines the complete Phase 1 HTTP REST surface for the **`provider`** module:

- CRUD lifecycle for **`model_providers`** and **`models`** (PostgreSQL 16 Domain 1, 2 tables).
- Write-only encrypted credential storage (`api_key_ciphertext` via v1 AES-256-GCM in `platform/crypto`).
- On-demand live upstream connectivity and optional model probing (`test-connection`).

### 1.2 Route Isolation Posture

- **100% of routes live under `/api/v1/admin/*`** (protected by `ADMIN_TOKEN`).
- **Zero routes** are mounted under `/api/v1/chat/*` (read-only chat console) or `/api/v1/service/*` (programmatic execution API).

### 1.3 Complete Route Inventory (11 Endpoints)

| # | Method | Path | Purpose | Success Status |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `GET` | `/api/v1/admin/providers` | List model providers (OFFSET paginated) | `200 OK` |
| 2 | `POST` | `/api/v1/admin/providers` | Create a model provider | `201 Created` |
| 3 | `GET` | `/api/v1/admin/providers/{id}` | Get a model provider by UUID | `200 OK` |
| 4 | `PATCH` | `/api/v1/admin/providers/{id}` | Partially update a provider / rotate or clear API key | `200 OK` |
| 5 | `DELETE` | `/api/v1/admin/providers/{id}` | Delete a model provider (`ON DELETE RESTRICT` guarded) | `200 OK` |
| 6 | `POST` | `/api/v1/admin/providers/{id}/test-connection` | **Action:** Live upstream connectivity & optional model probe (`CONNECTIVITY_TEST_TIMEOUT = 10s`) | `200 OK` |
| 7 | `GET` | `/api/v1/admin/models` | List models (OFFSET paginated, filterable) | `200 OK` |
| 8 | `POST` | `/api/v1/admin/models` | Register a model under a provider | `201 Created` |
| 9 | `GET` | `/api/v1/admin/models/{id}` | Get a model by UUID | `200 OK` |
| 10 | `PATCH` | `/api/v1/admin/models/{id}` | Partially update a model's mutable fields | `200 OK` |
| 11 | `DELETE` | `/api/v1/admin/models/{id}` | Delete a model (`ReferenceChecker` + `ON DELETE RESTRICT` guarded) | `200 OK` |

### 1.4 Phase 1 Non-Goals Exclusion Gate

Verified zero leakage of Phase 1 non-goals (`specs/00-product-boundaries.md`):

- **No** RBAC, SSO, or per-user credential isolation.
- **No** automatic upstream model sync/cron jobs or Marketplace model catalogs.
- **No** per-provider TPM/RPM quotas or billing/rate-limit enforcement (deferred to Stage 3).
- **No** PostgreSQL `settings` table for workspace default provider/model.
- **No** mutation routes under `/api/v1/chat/*` and **no** plaintext API key readback endpoint.

---

## 2. Auth & Headers

### 2.1 Authentication

Every endpoint in this contract requires:

```text
Authorization: Bearer <ADMIN_TOKEN>
```

The L4 middleware compares the bearer token against `cfg.AdminToken` using constant-time comparison (`crypto/subtle.ConstantTimeCompare`). Missing, malformed, or mismatched credentials immediately return `401 UNAUTHORIZED` (`apperr.CodeUnauthorized`) with `"data": null`.

### 2.2 Header Contract

| Header | Requirement | Validation Regex / Rule | Missing Behavior | Invalid Format | Propagation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Authorization` | **Required** (all 11 routes) | `Bearer <ADMIN_TOKEN>` (constant-time compare) | `401 UNAUTHORIZED` | `401 UNAUTHORIZED` | Never logged or wrapped in errors |
| `X-Request-ID` | Optional (all 11 routes) | `^[a-zA-Z0-9._-]{1,64}$` | Server auto-generates UUIDv7 | `400 INVALID_ARGUMENT` | Echoed in response header `X-Request-ID`, JSON `request_id`, and `slog` |
| `X-Operator-ID` | **Mandatory** on `POST`, `PATCH`, `DELETE` (incl. `test-connection`); Optional on `GET` | `^[a-zA-Z0-9._@-]{1,64}$` *(allows `@` for corporate emails)* | `400 INVALID_ARGUMENT` on writes/actions; allowed if omitted on `GET` | `400 INVALID_ARGUMENT` | Persisted to `updated_by` on create/update; logged via `slog` on all mutations and `test-connection` |
| `Content-Type` | **Required** on `POST`/`PATCH` with non-empty body *(optional when body is empty on `test-connection`)* | `application/json` (media type) | `400 INVALID_ARGUMENT` | `400 INVALID_ARGUMENT` | — |

### 2.3 Request Body Safety

- Request bodies are strictly bounded with `http.MaxBytesReader` at **`65536` bytes (`64 KiB`)**. Exceeding this limit returns `400 INVALID_ARGUMENT`.
- All JSON write decoders enforce `encoding/json` `DisallowUnknownFields()` and reject trailing non-whitespace tokens after the root object.

---

## 3. Endpoints & DTOs

### 3.1 Shared Envelope, Empty-List & Pagination Rules

#### Unified REST Envelope

All 11 endpoints return the centralized envelope produced by `internal/api/response.go` (mirrored in `frontend/src/types/api.ts`):

```json
{
  "code": "OK",
  "message": "ok",
  "data": {},
  "request_id": "01941234-5678-7000-8000-000000000001"
}
```

- The Go envelope field MUST be `Data any` with tag `` `json:"data"` `` (**NO `omitempty`**).
- Empty success responses (`DELETE`) and **all** error responses MUST serialize explicitly with `"data": null`.

#### Empty-List `[]` Rule

Every array/list field in every API Response DTO (`items`, `sample_model_keys`) **MUST** be initialized as a non-nil slice (`make([]T, 0)` / `[]T{}`) in L4 DTO mappers. Empty lists MUST serialize as `[]` and **MUST NEVER** serialize as `null`.

#### OFFSET Pagination (Config Tables)

Both `GET /api/v1/admin/providers` and `GET /api/v1/admin/models` use **OFFSET pagination**:

| Query Param | Type | Default | Bounds / Rule |
| :--- | :--- | :--- | :--- |
| `page` | `int` | `1` | `page >= 1` |
| `page_size` | `int` | `20` | `1 <= page_size <= 100` |
| *(cross-field)* | — | — | **`page * page_size <= 10000`** *(violation → `400 INVALID_ARGUMENT`)* |

- Deterministic sort order: `ORDER BY created_at DESC, id DESC`.
- Paginated `data` shape:

```json
{
  "items": [],
  "page": 1,
  "page_size": 20,
  "total": 0
}
```

#### Strict Secret Protection & `api_key_hint` Derivation

- L2 `model_providers` storage struct field `APIKeyCiphertext` MUST carry `` `json:"-"` `` (enforced by `backend/internal/arch_test.go`).
- Handlers MUST map L2 structs to dedicated DTOs and **MUST NEVER** expose `api_key`, `api_key_ciphertext`, nonce bytes, or encryption version metadata.
- Response DTOs expose only safe derived fields:
  - `has_api_key`: `true` if `len(api_key_ciphertext) > 0`, otherwise `false`.
  - `api_key_hint`:
    - `null` when no key is stored.
    - `"...<last 4 chars>"` when plaintext key length is `>= 8` (e.g., `"...4a9f"`).
    - `"****"` when plaintext key length is `1..7` (avoids revealing most or all of a short local token).
- Plaintext `api_key` values containing control characters (including `\r`, `\n`, or ASCII `< 0x20` / `0x7f`) are rejected with `400 INVALID_ARGUMENT`.

---

### 3.2 Shared Response DTOs

#### `ProviderResponse`

```json
{
  "id": "01941234-5678-7000-8000-000000000010",
  "name": "internal-vllm",
  "provider_type": "openai_compatible",
  "base_url": "http://10.0.0.12:8000/v1",
  "has_api_key": true,
  "api_key_hint": "...4a9f",
  "is_enabled": true,
  "circuit_state": "closed",
  "updated_by": "alice@company.internal",
  "created_at": "2026-12-28T12:00:00Z",
  "updated_at": "2026-12-28T12:00:00Z"
}
```

| Field | JSON Type | Source | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `string` (UUID) | `model_providers.id` | Primary key |
| `name` | `string` | `model_providers.name` | Unique workspace name |
| `provider_type` | `string` | `model_providers.provider_type` | `"openai_compatible"` in Phase 1 (see Section 6.2) |
| `base_url` | `string` | `model_providers.base_url` | Normalized (no trailing `/`) |
| `has_api_key` | `bool` | Derived | `len(api_key_ciphertext) > 0` |
| `api_key_hint` | `string \| null` | `model_providers.api_key_hint` | `"...<last4>"`, `"****"`, or `null` |
| `is_enabled` | `bool` | `model_providers.is_enabled` | Soft-disable flag |
| `circuit_state` | `string` | **Non-DB derived** (in-memory) | `"closed" \| "open" \| "half_open"` from `internal/provider` circuit breaker |
| `updated_by` | `string` | `model_providers.updated_by` | Sanitized `X-Operator-ID` |
| `created_at` | `string` | `model_providers.created_at` | RFC 3339 UTC |
| `updated_at` | `string` | `model_providers.updated_at` | RFC 3339 UTC |

#### `ModelResponse`

```json
{
  "id": "01941234-5678-7000-8000-000000000020",
  "provider_id": "01941234-5678-7000-8000-000000000010",
  "provider_name": "internal-vllm",
  "model_key": "qwen2.5-32b-instruct",
  "display_name": "Qwen 2.5 32B Instruct",
  "model_type": "llm",
  "embedding_dim": null,
  "context_window": 32768,
  "supports_tools": true,
  "is_enabled": true,
  "updated_by": "alice@company.internal",
  "created_at": "2026-12-28T12:05:00Z",
  "updated_at": "2026-12-28T12:05:00Z"
}
```

| Field | JSON Type | Source | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `string` (UUID) | `models.id` | Primary key |
| `provider_id` | `string` (UUID) | `models.provider_id` | Immutable FK → `model_providers.id` |
| `provider_name` | `string` | **Non-DB joined** | Read-only label joined from `model_providers.name` |
| `model_key` | `string` | `models.model_key` | Upstream model identifier |
| `display_name` | `string` | `models.display_name` | UI display label |
| `model_type` | `string` | `models.model_type` | Immutable: `"llm" \| "embedding"` |
| `embedding_dim` | `int \| null` | `models.embedding_dim` | Immutable: `> 0` iff `model_type == "embedding"`, else `null` |
| `context_window` | `int \| null` | `models.context_window` | Optional token window (`> 0` if set) |
| `supports_tools` | `bool` | `models.supports_tools` | Always `false` when `model_type == "embedding"` |
| `is_enabled` | `bool` | `models.is_enabled` | Soft-disable flag |
| `updated_by` | `string` | `models.updated_by` | Sanitized `X-Operator-ID` |
| `created_at` | `string` | `models.created_at` | RFC 3339 UTC |
| `updated_at` | `string` | `models.updated_at` | RFC 3339 UTC |

#### `TestConnectionResponse`

```json
{
  "ok": true,
  "probe_mode": "models_list",
  "provider_id": "01941234-5678-7000-8000-000000000010",
  "model_id": null,
  "upstream_status": 200,
  "latency_ms": 142,
  "discovered_model_count": 3,
  "sample_model_keys": [
    "qwen2.5-32b-instruct",
    "bge-m3",
    "deepseek-r1-distill-32b"
  ],
  "observed_embedding_dim": null,
  "dimension_matched": null,
  "error_code": null,
  "error_message": null
}
```

| Field | JSON Type | Notes |
| :--- | :--- | :--- |
| `ok` | `bool` | `true` iff probe succeeded (and embedding dimension matched when `probe_mode == "embedding"`) |
| `probe_mode` | `string` | `"models_list" \| "llm" \| "embedding"` |
| `provider_id` | `string` (UUID) | Target provider ID |
| `model_id` | `string \| null` | Probed model ID, or `null` for `models_list` |
| `upstream_status` | `int \| null` | Upstream HTTP status code, or `null` on dial/DNS/timeout error |
| `latency_ms` | `int` | End-to-end probe duration in milliseconds |
| `discovered_model_count` | `int \| null` | Total models returned (only for `models_list`), else `null` |
| `sample_model_keys` | `string[]` | Up to 20 sorted sample keys for `models_list`; **always `[]` when empty or other modes, NEVER `null`** |
| `observed_embedding_dim` | `int \| null` | Vector length returned (only for `embedding`), else `null` |
| `dimension_matched` | `bool \| null` | `observed_embedding_dim == model.embedding_dim` (only for `embedding`), else `null` |
| `error_code` | `string \| null` | Strictly `null`, `"UPSTREAM_LLM_ERROR"`, or `"KB_EMBEDDING_MISMATCH"` (`internal/apperr` constants only) |
| `error_message` | `string \| null` | Sanitized diagnostic string (`<= 256` chars; secrets, URL userinfo, and raw headers stripped) |

---

### 3.3 Provider CRUD Endpoints

#### `GET /api/v1/admin/providers`

- **Query Parameters:**
  - `provider_type` *(optional `string`)*: Must be a valid enum value (`"openai_compatible"`). Invalid value → `400 INVALID_ARGUMENT`.
  - `is_enabled` *(optional `bool`)*: `true` or `false`. Invalid value → `400 INVALID_ARGUMENT`.
  - `page` *(optional `int`, default `1`)*, `page_size` *(optional `int`, default `20`, `1..100`, `page * page_size <= 10000`)*.
- **Response (`200 OK`):**

```json
{
  "code": "OK",
  "message": "ok",
  "data": {
    "items": [],
    "page": 1,
    "page_size": 20,
    "total": 0
  },
  "request_id": "01941234-5678-7000-8000-000000000001"
}
```

#### `POST /api/v1/admin/providers`

- **Headers:** `Authorization`, `X-Operator-ID` *(required)*, `Content-Type: application/json`.
- **Request (`CreateProviderRequest`):**

```json
{
  "name": "internal-vllm",
  "provider_type": "openai_compatible",
  "base_url": "http://10.0.0.12:8000/v1",
  "api_key": "sk-internal-example-4a9f",
  "is_enabled": true
}
```

| Field | Required | Validation Rules |
| :--- | :--- | :--- |
| `name` | Yes | Trimmed `string`, length `1..128`, unique (`23505` → `409 CONFLICT`) |
| `provider_type` | Yes | Must be `"openai_compatible"` (see Section 6.2) |
| `base_url` | Yes | Valid `http://` or `https://` URL with non-empty host, `<= 2048` chars, **no userinfo** (`user:pass@`), trailing `/` stripped during normalization. Loopback and LAN private IPs are allowed (local vLLM/Ollama). |
| `api_key` | No | `string`, `<= 4096` chars, no control characters (`< 0x20`, `0x7f`). Omitted or `""` stores `api_key_ciphertext = NULL`, `api_key_hint = NULL`. |
| `is_enabled` | No | `bool`, defaults to `true`. |

- **Response (`201 Created`):** Envelope with `data: ProviderResponse`.

#### `GET /api/v1/admin/providers/{id}`

- **Path Param:** `id` (valid UUID; invalid format → `400 INVALID_ARGUMENT`).
- **Response (`200 OK`):** Envelope with `data: ProviderResponse` (`404 NOT_FOUND` if missing).

#### `PATCH /api/v1/admin/providers/{id}`

- **Headers:** `Authorization`, `X-Operator-ID` *(required)*, `Content-Type: application/json`.
- **Path Param:** `id` (valid UUID).
- **Request (`UpdateProviderRequest`):** At least one field MUST be present (empty `{}` → `400 INVALID_ARGUMENT`).

```json
{
  "base_url": "http://10.0.0.12:8001/v1",
  "api_key": "sk-rotated-example-9b2c",
  "is_enabled": true
}
```

| Field | Validation / Semantics |
| :--- | :--- |
| `name` | Optional trimmed `string`, length `1..128`, unique (`23505` → `409 CONFLICT`). |
| `provider_type` | Optional, must be `"openai_compatible"`. |
| `base_url` | Optional, same URL rules as create (no userinfo, trailing `/` normalized off). |
| `api_key` | Optional non-empty `string`, `<= 4096` chars, no control chars. Rotates stored ciphertext & `api_key_hint`. Explicit `""` → `400 INVALID_ARGUMENT` *(prevents accidental wipe)*. |
| `clear_api_key` | Optional `bool`. When `true`, sets `api_key_ciphertext = NULL` and `api_key_hint = NULL`. Mutually exclusive with `api_key` (`400 INVALID_ARGUMENT` if both provided). |
| `is_enabled` | Optional `bool`. Allowed even when child models are referenced by agents/KBs/workflows. |

- **Side Effect:** On successful update, resets this provider's in-memory circuit breaker to `closed`.
- **Response (`200 OK`):** Envelope with `data: ProviderResponse`.

#### `DELETE /api/v1/admin/providers/{id}`

- **Headers:** `Authorization`, `X-Operator-ID` *(required)*.
- **Path Param:** `id` (valid UUID).
- **Delete Guard:** PostgreSQL `models.provider_id REFERENCES model_providers(id) ON DELETE RESTRICT` (`23503`) → `409 CONFLICT`.
- **Side Effect:** On success, evicts this provider's in-memory circuit breaker entry.
- **Response (`200 OK`):**

```json
{
  "code": "OK",
  "message": "ok",
  "data": null,
  "request_id": "01941234-5678-7000-8000-000000000002"
}
```

---

### 3.4 Action/Verb Endpoint — `POST /api/v1/admin/providers/{id}/test-connection`

- **Headers:** `Authorization`, `X-Operator-ID` *(required)*; `Content-Type: application/json` only if body is non-empty.
- **Path Param:** `id` (valid UUID; missing provider → `404 NOT_FOUND`).
- **Timeout Ceiling:** Strictly bounded by `CONNECTIVITY_TEST_TIMEOUT` (`10s` default via `internal/config`), **`0` retries**.
- **Idempotency Posture:** Non-mutating against PostgreSQL (short read + decrypt, connection released **before** outbound HTTP probe). Triggers one live outbound HTTP request; bypasses an `open` circuit breaker so admins can verify recovery, resets breaker to `closed` on `ok: true`, and does **not** trip the breaker on failure. Permitted even when `provider.is_enabled == false`.
- **Request Body (`TestConnectionRequest`, optional — empty body or `{}` allowed):**

```json
{
  "model_id": "01941234-5678-7000-8000-000000000020"
}
```

| Field | Required | Validation Rules |
| :--- | :--- | :--- |
| `model_id` | No | Valid UUID if provided. Must exist (`404 NOT_FOUND` if missing) and belong to provider `{id}` (`400 INVALID_ARGUMENT` if owned by another provider). |

- **Probe Modes:**
  1. **No `model_id` (`probe_mode: "models_list"`):** `GET {base_url}/models` (with `Authorization: Bearer <key>` if stored). Parses model IDs, sets `discovered_model_count`, and caps `sample_model_keys` at 20 sorted entries (`[]` if none).
  2. **`llm` model (`probe_mode: "llm"`):** `POST {base_url}/chat/completions` with `{ "model": "<model_key>", "messages": [{ "role": "user", "content": "ping" }], "max_tokens": 1, "stream": false }`.
  3. **`embedding` model (`probe_mode: "embedding"`):** `POST {base_url}/embeddings` with `{ "model": "<model_key>", "input": "ping" }`. Verifies returned vector length matches `model.embedding_dim`. A mismatch sets `ok: false`, `observed_embedding_dim`, `dimension_matched: false`, and `error_code: "KB_EMBEDDING_MISMATCH"`.
- **Response (`200 OK`):** Always returns `200 OK` with `TestConnectionResponse` for both successful probes and sanitized upstream diagnostic failures *(see Section 6.1)*.
  - **Critical Auth Rule:** An upstream provider HTTP `401` MUST NEVER be returned as Mini-Dify HTTP `401 UNAUTHORIZED` (prevents frontend from confusing upstream bad keys with an expired `ADMIN_TOKEN`). It is returned inside `TestConnectionResponse` with `ok: false`, `upstream_status: 401`, `error_code: "UPSTREAM_LLM_ERROR"`.

---

### 3.5 Model CRUD Endpoints

#### `GET /api/v1/admin/models`

- **Query Parameters:**
  - `provider_id` *(optional UUID)*: Filter by owning provider (`B-tree (provider_id)`).
  - `model_type` *(optional `string`)*: `"llm"` or `"embedding"` (`B-tree (model_type, is_enabled)`).
  - `is_enabled` *(optional `bool`)*: `true` or `false`.
  - `page` *(optional `int`, default `1`)*, `page_size` *(optional `int`, default `20`, `1..100`, `page * page_size <= 10000`)*.
- **Response (`200 OK`):** Envelope with OFFSET-paginated `{ "items": ModelResponse[], "page", "page_size", "total" }` (`items` is `[]` when empty).

#### `POST /api/v1/admin/models`

- **Headers:** `Authorization`, `X-Operator-ID` *(required)*, `Content-Type: application/json`.
- **Request (`CreateModelRequest`):**

```json
{
  "provider_id": "01941234-5678-7000-8000-000000000010",
  "model_key": "bge-m3",
  "display_name": "BGE-M3 Embeddings",
  "model_type": "embedding",
  "embedding_dim": 1024,
  "context_window": 8192,
  "supports_tools": false,
  "is_enabled": true
}
```

| Field | Required | Validation Rules |
| :--- | :--- | :--- |
| `provider_id` | Yes | Valid UUID of an existing row in `model_providers` (`404 NOT_FOUND` if missing). |
| `model_key` | Yes | Trimmed `string`, length `1..128`. Unique per `(provider_id, model_key, model_type)` (`23505` → `409 CONFLICT`). |
| `display_name` | Yes | Trimmed `string`, length `1..128`. |
| `model_type` | Yes | Must be `"llm"` or `"embedding"`. |
| `embedding_dim` | Conditional | **Required `> 0`** when `model_type == "embedding"`; **MUST be `null` or omitted** when `model_type == "llm"` *(matches table `CHECK`)*. |
| `context_window` | No | Nullable `int`; if non-null, must be `> 0`. |
| `supports_tools` | No | `bool`. Defaults to `true` for `"llm"`, `false` for `"embedding"`. Setting `true` on `"embedding"` → `400 INVALID_ARGUMENT`. |
| `is_enabled` | No | `bool`, defaults to `true`. |

- **Response (`201 Created`):** Envelope with `data: ModelResponse`.

#### `GET /api/v1/admin/models/{id}`

- **Path Param:** `id` (valid UUID).
- **Response (`200 OK`):** Envelope with `data: ModelResponse` (`404 NOT_FOUND` if missing).

#### `PATCH /api/v1/admin/models/{id}`

- **Headers:** `Authorization`, `X-Operator-ID` *(required)*, `Content-Type: application/json`.
- **Path Param:** `id` (valid UUID).
- **Immutable Fields:** `provider_id`, `model_type`, and `embedding_dim` are **strictly immutable** and omitted from `UpdateModelRequest` (sending them is rejected by `DisallowUnknownFields()` → `400 INVALID_ARGUMENT`).
- **Request (`UpdateModelRequest`):** At least one field MUST be present (empty `{}` → `400 INVALID_ARGUMENT`).

```json
{
  "display_name": "Qwen 2.5 32B (Prod)",
  "context_window": 65536,
  "supports_tools": true,
  "is_enabled": true
}
```

| Field | Validation / Semantics |
| :--- | :--- |
| `model_key` | Optional trimmed `string`, length `1..128`; unique per `(provider_id, model_key, model_type)` (`23505` → `409 CONFLICT`). |
| `display_name` | Optional trimmed `string`, length `1..128`. |
| `context_window` | Optional nullable `int`; if non-null, must be `> 0`. |
| `supports_tools` | Optional `bool`; rejected with `400 INVALID_ARGUMENT` if `true` on an `"embedding"` model. |
| `is_enabled` | Optional `bool`. Allowed even when referenced by active agents/KBs/workflows. |

- **Response (`200 OK`):** Envelope with `data: ModelResponse`.

#### `DELETE /api/v1/admin/models/{id}`

- **Headers:** `Authorization`, `X-Operator-ID` *(required)*.
- **Path Param:** `id` (valid UUID).
- **Delete Guard (Dual Layer):**
  1. L5-wired `ReferenceChecker` checks `agents.model_id`, `knowledge_bases.embedding_model_id`, and GIN-indexed `workflows.referenced_model_ids`.
  2. PostgreSQL `ON DELETE RESTRICT` (`23503`) backstops concurrent agent/KB creation.
  - Any active reference returns `409 CONFLICT` with `"data": null`.
- **Response (`200 OK`):** Envelope with `"data": null`.

---

## 4. Error & Status Matrix

All responses use **only** typed constants from `internal/apperr` (mirrored in `frontend/src/types/api.ts`). Hardcoded or newly invented error code strings are strictly forbidden. Every HTTP error response returns `"data": null`.

| `internal/apperr` Constant | Code String | HTTP Status | `provider` Module Trigger Conditions |
| :--- | :--- | :--- | :--- |
| `CodeOK` | `"OK"` | `200` / `201` | Successful REST response (`201` on `POST` creates; `200` on reads, `PATCH`, `DELETE`, `test-connection`). |
| `CodeInvalidArgument` | `"INVALID_ARGUMENT"` | `400` | Invalid UUID path/query param; invalid `X-Request-ID`; missing/invalid `X-Operator-ID` on writes or `test-connection`; invalid `Content-Type`; malformed JSON or unknown fields (`DisallowUnknownFields`); body `> 64 KiB`; empty `PATCH {}`; invalid pagination (`page < 1`, `page_size` outside `1..100`, `page * page_size > 10000`); invalid filter value; invalid `base_url` (non-`http(s)`, missing host, userinfo present, `> 2048` chars); invalid `provider_type` or `model_type`; `embedding_dim` set on `llm` or missing/`<= 0` on `embedding`; `supports_tools: true` on `embedding`; `context_window <= 0`; `api_key: ""` on `PATCH`; `api_key` + `clear_api_key: true` together; control chars in `api_key`; `test-connection` `model_id` owned by a different provider. |
| `CodeUnauthorized` | `"UNAUTHORIZED"` | `401` | Missing, malformed, or invalid `ADMIN_TOKEN` Bearer credential *(never emitted for upstream provider `401` during `test-connection`)*. |
| `CodeNotFound` | `"NOT_FOUND"` | `404` | Provider `{id}` or model `{id}` does not exist (`RowsAffected() == 0`); `POST /models` referencing non-existent `provider_id`; `test-connection` referencing non-existent `model_id`. |
| `CodeConflict` | `"CONFLICT"` | `409` | Duplicate `model_providers.name` (`23505`); duplicate `models (provider_id, model_key, model_type)` (`23505`); `DELETE /providers/{id}` with child `models` (`23503`); `DELETE /models/{id}` referenced by `agents.model_id`, `knowledge_bases.embedding_model_id`, or `workflows.referenced_model_ids` (`ReferenceChecker` / `23503`). |
| `CodeKBEmbeddingMismatch` | `"KB_EMBEDDING_MISMATCH"` | `422` *(or in `TestConnectionResponse.error_code`)* | Returned as diagnostic `error_code` inside `TestConnectionResponse` (`200 OK`, `ok: false`, `dimension_matched: false`) when an embedding probe returns a vector length different from `model.embedding_dim`. |
| `CodeUpstreamLLMError` | `"UPSTREAM_LLM_ERROR"` | `502` *(or in `TestConnectionResponse.error_code`)* | Returned as diagnostic `error_code` inside `TestConnectionResponse` (`200 OK`, `ok: false`) when the upstream probe fails, times out, returns non-2xx, or returns malformed JSON. *(Runtime LLM calls via L3 return `502`.)* |
| `CodeInternalError` | `"INTERNAL_ERROR"` | `500` | Unexpected PostgreSQL, AES-256-GCM crypto, or server error. **5xx sanitization:** full cause + `request_id` logged via `slog`; client receives generic message only (never SQL, `pgx` errors, secrets, or stack traces). |

> **Unused `internal/apperr` Constants in This Module:** `CodeMCPToolTimeout` (`"MCP_TOOL_TIMEOUT"`) and `CodeAgentLoopLimit` (`"AGENT_LOOP_LIMIT"`) are not emitted by any `provider` REST endpoint. Together with the 8 constants above, this accounts for all 10 locked constants (`CodeOK` + 9 semantic error codes).

---

## 5. Consistency, Timeouts & SSE

### 5.1 SSE Posture

- **Zero SSE endpoints** are exposed by the `provider` HTTP surface; all 11 routes are synchronous JSON REST.
- Streaming LLM invocations occur inside L3 (`internal/runtime`) via `internal/provider`'s Go client, governed by `LLM_TTFT_TIMEOUT = 30s`, `LLM_CHUNK_IDLE_TIMEOUT = 30s`, and the classified pre-first-byte retry matrix in [`specs/01-architecture.md`](../01-architecture.md).

### 5.2 Timeouts & Retries

| Operation | Timeout Source | Default | Retries |
| :--- | :--- | :--- | :--- |
| `POST /api/v1/admin/providers/{id}/test-connection` | `CONNECTIVITY_TEST_TIMEOUT` (`internal/config`) | `10s` | **`0`** (immediate diagnostic result) |
| All CRUD PostgreSQL queries | Request `context.Context` / `pgxpool` | — | `0` (parameterized SQL) |

### 5.3 Zero Network I/O Inside `pgx.Tx`

`test-connection` strictly follows the repository concurrency invariant:

1. Short PostgreSQL read of `model_providers` (and optional `models` row) + in-memory AES-256-GCM decryption.
2. **Release DB connection** (no open transaction).
3. Perform outbound HTTP probe bounded by `CONNECTIVITY_TEST_TIMEOUT`.
4. Update in-memory circuit breaker if `ok: true`, then serialize `TestConnectionResponse`.

### 5.4 Delete Consistency & Reference Protection

- `DELETE /api/v1/admin/providers/{id}` relies on PostgreSQL `ON DELETE RESTRICT` (`models.provider_id`, `23503` → `409 CONFLICT`).
- `DELETE /api/v1/admin/models/{id}` runs the L5-wired `ReferenceChecker` (covering `agents.model_id`, `knowledge_bases.embedding_model_id`, and GIN-indexed `workflows.referenced_model_ids`) **and** keeps PostgreSQL `ON DELETE RESTRICT` (`23503`) as a race-safe backstop.

### 5.5 In-Memory Circuit Breaker Interaction

The per-provider circuit breaker in `internal/provider` (`5` consecutive qualifying network/`5xx` failures → `open` for `30s` → `half_open` single probe) interacts with this API as follows:

- `GET /providers` and `GET /providers/{id}` expose the live `circuit_state` (`"closed" | "open" | "half_open"`).
- `PATCH /providers/{id}` resets the provider's circuit breaker to `closed` (handles rotated keys or updated URLs immediately).
- `DELETE /providers/{id}` evicts the provider's circuit breaker entry.
- `POST /providers/{id}/test-connection` **bypasses** an `open` breaker so operators can verify recovery, resets it to `closed` when `ok: true`, and does **not** increment failure count when `ok: false`.

### 5.6 Soft-Disable (`is_enabled = false`) Semantics

- Setting `is_enabled = false` on a provider or model is permitted even when referenced by agents, knowledge bases, or workflows.
- Admin pickers query `?is_enabled=true` to exclude disabled entries from new bindings.
- Runtime execution (`internal/runtime`) rejects runs referencing a disabled provider or model without mutating historical `execution_runs` or `messages`.

### 5.7 Security & Secret Hygiene

- Stored secrets use v1 AES-256-GCM envelope format (`0x01 || nonce(12B) || ciphertext || tag(16B)`) via `internal/platform/crypto`, remaining compatible with the `cmd/server` boot-time decryption canary.
- `provider/client.go` strips URL userinfo and `Authorization` headers before wrapping or logging upstream errors.
- `model_providers.api_key_ciphertext` carries `json:"-"` (verified by `backend/internal/arch_test.go`).

---

## 6. Open Decisions

Please confirm or adjust the following 3 choices before L2/L4 implementation begins:

### 6.1 `test-connection` HTTP Status on Upstream Failure

| Option | Behavior | Trade-off |
| :--- | :--- | :--- |
| **Option A *(Recommended)*** | Return **`200 OK`** with `TestConnectionResponse` (`ok: false`, `upstream_status`, `latency_ms`, `observed_embedding_dim`, `error_code`, `error_message`). | Preserves the `"data": null` error-envelope invariant while giving the Admin UI structured diagnostics for timeouts, upstream `401`s, and embedding dimension mismatches in one response. |
| **Option B** | Return HTTP **`502 UPSTREAM_LLM_ERROR`** (or `422 KB_EMBEDDING_MISMATCH`) with `"data": null`. | Strictly maps probe failures to non-2xx HTTP status codes, but drops `latency_ms`, `upstream_status`, and `observed_embedding_dim` from the UI unless moved out of `data`. |

### 6.2 Phase 1 `provider_type` Enum Values

| Option | Allowed Values | Trade-off |
| :--- | :--- | :--- |
| **Option A *(Recommended)*** | Single canonical value: **`"openai_compatible"`**. | Zero dead branches in `provider/client.go` and zero misleading provider-specific flags; `model_providers.provider_type` stays `TEXT NOT NULL` in PostgreSQL so new adapters (e.g., Anthropic native) can be added in Phase 2 without DDL changes. |
| **Option B** | Preset labels: `["openai", "openai_compatible", "ollama", "vllm"]` (all routed through the OpenAI-compatible client). | Gives slightly friendlier badges in the Admin UI, but risks confusing admins into expecting vendor-native protocol features. |

### 6.3 Saved-Only vs. Unsaved Dry-Run Connectivity Test

| Option | Endpoints | Trade-off |
| :--- | :--- | :--- |
| **Option A *(Recommended)*** | Saved providers only: **`POST /api/v1/admin/providers/{id}/test-connection`**. | Matches `module-api-contract` SOP and avoids adding a stateless outbound proxy endpoint that accepts arbitrary URLs and raw plaintext API keys in every probe request. |
| **Option B** | Also add `POST /api/v1/admin/providers/test-connection` accepting `{ provider_type, base_url, api_key }` for testing unsaved form drafts. | Improves initial form UX by one click before saving, but adds a second DTO, extra SSRF/logging review surface, and dry-run logic to maintain. |

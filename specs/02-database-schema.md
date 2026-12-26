# Mini-Dify — Phase 1 Database & Vector Schema

## 1. Scope & Inventory

This specification defines the complete Phase 1 persistence layer for **Mini-Dify**, companion to [`specs/00-product-boundaries.md`](./00-product-boundaries.md) (immutable Part 1.3 scope snapshot) and [`specs/01-architecture.md`](./01-architecture.md).

* **PostgreSQL 16 Table Count:** **EXACTLY 14 core tables** grouped into 5 logical domains.
* **Explicit Exclusions:** Zero `settings` table (defaults live strictly in `internal/config` env vars), zero RBAC/user/role tables, zero Marketplace tables, and zero secondary Qdrant Point-ID mapping tables.

| Domain | L2 Package(s) | Count | Tables |
| :--- | :--- | :--- | :--- |
| Model Registry | `provider` | **2** | `model_providers`, `models` |
| Remote MCP Tools | `mcp` | **2** | `mcp_servers`, `mcp_tools` |
| Classic Knowledge Base | `knowledge` | **3** | `knowledge_bases`, `documents`, `document_chunks` |
| Orchestration & Access | `agent`, `workflow`, `workspace` | **3** | `agents`, `workflows`, `api_keys` |
| Runtime, Debugging & Attribution | `runlog` | **4** | `conversations`, `messages`, `execution_runs`, `run_steps` |
| **Total** | | **14** | |

---

## 2. Shared PostgreSQL 16 Conventions & JSONB Contracts

| Convention | Contract |
| :--- | :--- |
| **Primary Keys (`UUID` / `UUIDv7`)** | Native PostgreSQL `UUID` on all tables. High-write/time-ordered tables (`document_chunks`, `conversations`, `messages`, `execution_runs`, `run_steps`) generate **UUIDv7** in Go to eliminate B-tree page splits and enable index-only cursor pagination. |
| **Versioned Secret Encryption** | `model_providers.api_key_ciphertext` and `mcp_servers.auth_token_ciphertext` are `BYTEA` using AES-256-GCM with a 1-byte version prefix: `0x01 \|\| nonce (12B) \|\| ciphertext \|\| tag (16B)` (future key rotation without schema changes). |
| **API Key Hashing** | `api_keys.key_hash` stores a `CHAR(64)` SHA-256 hex digest (plaintext returned once on create). All `*_ciphertext` and `key_hash` fields carry `json:"-"` in Go L2 models. |
| **Strict Write / Permissive Read JSONB** | Owned `workflows.definition_json` requires `schema_version = 1` + `encoding/json` `DisallowUnknownFields()` on all write/import paths in `workflow/codec.go`, backed by committed golden round-trip fixtures (`testdata/*.json`). Historical audit JSONB (`messages.citations_json`, `run_steps.input_json`/`output_json`) decodes permissively on read so older records never break UI rendering. |
| **Opaque MCP Tool Schemas** | `mcp_tools.input_schema` is stored strictly as opaque `json.RawMessage` (validated as a JSON object only on sync — never decoded into rigid Go structs) to preserve JSON Schema Draft 2020-12 (`$defs`, `$ref`, `anyOf`/`oneOf`). Before LLM invocation, `provider/client.go` applies an OpenAI-compatibility adapter injecting `"type": "object"` / `"properties": {}` when omitted. |
| **Safe IDs & Payload Caps** | `execution_runs.request_id` is `TEXT` (`<= 64` chars, never `UUID`, preventing `22P02` cast errors). `documents.byte_size` enforces a hard `5MB` (`5,242,880` bytes) cap. `run_steps` `input_json`/`output_json` payloads are UTF-8 truncated at `64KB` with `io_truncated = true`. |
| **No Redundant Collection Column** | `knowledge_bases` does **not** store `qdrant_collection`; collection names are resolved dynamically from `cfg.QdrantCollectionPrefix` + `embedding_dim`. |
| **`409 CONFLICT` Reference Protection** | Active config scalar FKs enforce `ON DELETE RESTRICT` (`models.provider_id`, `knowledge_bases.embedding_model_id`, `agents.model_id`). Multi-reference UUID arrays (`agents.kb_ids`, `agents.mcp_server_ids`, `workflows.referenced_*_ids`) carry **GIN indexes** queried via narrow `ReferenceChecker` ports wired in `cmd/server/main.go`. Historical audit rows (`conversations`, `execution_runs`) use `ON DELETE SET NULL` or polymorphic `target_id` + `target_name_snapshot` so deleting test agents/workflows is never blocked by logs. |

---

## 3. Complete PostgreSQL 16 Schema (14 Core Tables)

### 3.1 Domain 1: Model Registry (`provider` — 2 Tables)

#### `model_providers`
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` |
| `name` | `TEXT UNIQUE NOT NULL` |
| `provider_type` | `TEXT NOT NULL` |
| `base_url` | `TEXT NOT NULL` |
| `api_key_ciphertext` | `BYTEA` *(nullable for local; v1 AES-256-GCM envelope)* |
| `api_key_hint` | `TEXT` *(safe display suffix, e.g., `...4a9f`)* |
| `is_enabled` | `BOOL NOT NULL DEFAULT true` |
| `updated_by` | `TEXT NOT NULL` *(sanitized `X-Operator-ID`, `<= 64` chars)* |
| `created_at`, `updated_at` | `TIMESTAMPTZ NOT NULL` |
| **Indexes** | `UNIQUE (name)` |

#### `models`
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` |
| `provider_id` | `UUID NOT NULL REFERENCES model_providers(id) ON DELETE RESTRICT` |
| `model_key` | `TEXT NOT NULL` |
| `display_name` | `TEXT NOT NULL` |
| `model_type` | `TEXT NOT NULL CHECK (model_type IN ('llm', 'embedding'))` |
| `embedding_dim` | `INT` *(required `> 0` iff `model_type = 'embedding'`, enforced by table `CHECK`)* |
| `context_window` | `INT` |
| `supports_tools` | `BOOL NOT NULL DEFAULT true` |
| `is_enabled` | `BOOL NOT NULL DEFAULT true` |
| `updated_by` | `TEXT NOT NULL` |
| `created_at`, `updated_at` | `TIMESTAMPTZ NOT NULL` |
| **Indexes** | `UNIQUE (provider_id, model_key, model_type)`, B-tree `(provider_id)`, B-tree `(model_type, is_enabled)` |

### 3.2 Domain 2: Remote MCP Tools (`mcp` — 2 Tables)

#### `mcp_servers`
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` |
| `name` | `TEXT UNIQUE NOT NULL` |
| `transport` | `TEXT NOT NULL CHECK (transport IN ('http', 'sse'))` |
| `endpoint_url` | `TEXT NOT NULL` |
| `auth_type` | `TEXT NOT NULL CHECK (auth_type IN ('none', 'bearer', 'header'))` |
| `auth_header_name` | `TEXT` |
| `auth_token_ciphertext` | `BYTEA` *(nullable; v1 AES-256-GCM envelope)* |
| `timeout_seconds` | `INT NOT NULL DEFAULT 15 CHECK (timeout_seconds BETWEEN 1 AND 60)` |
| `is_enabled` | `BOOL NOT NULL DEFAULT true` |
| `last_synced_at` | `TIMESTAMPTZ` |
| `updated_by` | `TEXT NOT NULL` |
| `created_at`, `updated_at` | `TIMESTAMPTZ NOT NULL` |
| **Indexes / Delete Guard** | `UNIQUE (name)`; delete guarded by `ReferenceChecker` against `agents.mcp_server_ids` and `workflows.referenced_mcp_server_ids` (`409 CONFLICT`) |

#### `mcp_tools`
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` |
| `server_id` | `UUID NOT NULL REFERENCES mcp_servers(id) ON DELETE CASCADE` |
| `tool_name` | `TEXT NOT NULL` |
| `description` | `TEXT NOT NULL DEFAULT ''` |
| `input_schema` | `JSONB NOT NULL DEFAULT '{}'::jsonb` *(opaque `json.RawMessage` in Go)* |
| `is_enabled` | `BOOL NOT NULL DEFAULT true` |
| `discovered_at` | `TIMESTAMPTZ NOT NULL` |
| **Indexes** | `UNIQUE (server_id, tool_name)`, B-tree `(server_id, is_enabled)` |

### 3.3 Domain 3: Classic Knowledge Base (`knowledge` — 3 Tables)

#### `knowledge_bases`
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` |
| `name` | `TEXT UNIQUE NOT NULL` |
| `description` | `TEXT NOT NULL DEFAULT ''` |
| `embedding_model_id` | `UUID NOT NULL REFERENCES models(id) ON DELETE RESTRICT` |
| `embedding_dim` | `INT NOT NULL CHECK (embedding_dim > 0)` *(no `qdrant_collection` column)* |
| `chunk_size` | `INT NOT NULL DEFAULT 800 CHECK (chunk_size BETWEEN 100 AND 4000)` |
| `chunk_overlap` | `INT NOT NULL DEFAULT 100 CHECK (chunk_overlap >= 0 AND chunk_overlap < chunk_size)` |
| `default_top_k` | `INT NOT NULL DEFAULT 5 CHECK (default_top_k BETWEEN 1 AND 20)` |
| `updated_by` | `TEXT NOT NULL` |
| `created_at`, `updated_at` | `TIMESTAMPTZ NOT NULL` |
| **Indexes / Delete Guard** | `UNIQUE (name)`, B-tree `(embedding_model_id)`; delete guarded by `ReferenceChecker` against `agents.kb_ids` and `workflows.referenced_kb_ids` (`409 CONFLICT`) |

#### `documents`
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` |
| `kb_id` | `UUID NOT NULL REFERENCES knowledge_bases(id) ON DELETE CASCADE` |
| `title` | `TEXT NOT NULL` |
| `source_type` | `TEXT NOT NULL CHECK (source_type IN ('md', 'txt'))` |
| `content_sha256` | `CHAR(64) NOT NULL` |
| `byte_size` | `INT NOT NULL CHECK (byte_size BETWEEN 1 AND 5242880)` *(hard `5MB` cap)* |
| `raw_content` | `TEXT NOT NULL` *(**NO B-tree index**)* |
| `status` | `TEXT NOT NULL CHECK (status IN ('pending', 'indexing', 'ready', 'failed'))` |
| `chunk_count` | `INT NOT NULL DEFAULT 0` |
| `error_code` | `TEXT` *(nullable semantic error code from `internal/apperr`)* |
| `error_message` | `TEXT` |
| `uploaded_by` | `TEXT NOT NULL` |
| `created_at`, `updated_at` | `TIMESTAMPTZ NOT NULL` |
| **Indexes / Constraints** | `UNIQUE (kb_id, content_sha256)` *(prevents duplicate uploads into same KB → `409 CONFLICT`)*, B-tree `(kb_id, created_at DESC)`, B-tree `(kb_id, status)` |

#### `document_chunks` *(High-Growth)*
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` *(**UUIDv7**; reused directly as Qdrant Point ID)* |
| `kb_id` | `UUID NOT NULL REFERENCES knowledge_bases(id) ON DELETE CASCADE` |
| `doc_id` | `UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE` |
| `chunk_index` | `INT NOT NULL CHECK (chunk_index >= 0)` |
| `heading_path` | `TEXT NOT NULL DEFAULT ''` |
| `content` | `TEXT NOT NULL` *(**NO B-tree index**)* |
| `token_count` | `INT NOT NULL DEFAULT 0` |
| `char_count` | `INT NOT NULL DEFAULT 0` |
| `created_at` | `TIMESTAMPTZ NOT NULL` |
| **Indexes** | `UNIQUE (doc_id, chunk_index)`, B-tree `(kb_id, created_at DESC)` |

### 3.4 Domain 4: Orchestration & Access (`agent`, `workflow`, `workspace` — 3 Tables)

#### `agents`
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` |
| `name` | `TEXT UNIQUE NOT NULL` |
| `description` | `TEXT NOT NULL DEFAULT ''` |
| `model_id` | `UUID NOT NULL REFERENCES models(id) ON DELETE RESTRICT` |
| `system_prompt` | `TEXT NOT NULL DEFAULT ''` *(**NO B-tree index**)* |
| `temperature` | `REAL NOT NULL DEFAULT 0.7 CHECK (temperature BETWEEN 0.0 AND 2.0)` |
| `max_iterations` | `INT NOT NULL DEFAULT 5 CHECK (max_iterations BETWEEN 1 AND 15)` |
| `rag_top_k` | `INT NOT NULL DEFAULT 5 CHECK (rag_top_k BETWEEN 1 AND 20)` |
| `kb_ids` | `UUID[] NOT NULL DEFAULT '{}'` |
| `mcp_server_ids` | `UUID[] NOT NULL DEFAULT '{}'` |
| `is_published` | `BOOL NOT NULL DEFAULT true` |
| `updated_by` | `TEXT NOT NULL` |
| `created_at`, `updated_at` | `TIMESTAMPTZ NOT NULL` |
| **Indexes** | `UNIQUE (name)`, B-tree `(model_id)`, B-tree `(is_published)`, **GIN `(kb_ids)`**, **GIN `(mcp_server_ids)`** |

#### `workflows`
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` |
| `name` | `TEXT UNIQUE NOT NULL` |
| `description` | `TEXT NOT NULL DEFAULT ''` |
| `schema_version` | `SMALLINT NOT NULL DEFAULT 1` *(explicit JSONB DAG version for migration & export portability)* |
| `definition_json` | `JSONB NOT NULL` *(strict `DisallowUnknownFields()` write validation)* |
| `referenced_model_ids` | `UUID[] NOT NULL DEFAULT '{}'` *(extracted from `definition_json` on save)* |
| `referenced_kb_ids` | `UUID[] NOT NULL DEFAULT '{}'` |
| `referenced_mcp_server_ids` | `UUID[] NOT NULL DEFAULT '{}'` |
| `is_published` | `BOOL NOT NULL DEFAULT true` |
| `updated_by` | `TEXT NOT NULL` |
| `created_at`, `updated_at` | `TIMESTAMPTZ NOT NULL` |
| **Indexes** | `UNIQUE (name)`, **GIN `(referenced_model_ids)`**, **GIN `(referenced_kb_ids)`**, **GIN `(referenced_mcp_server_ids)`** |

#### `api_keys`
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` |
| `name` | `TEXT UNIQUE NOT NULL` |
| `key_prefix` | `TEXT NOT NULL` *(safe display prefix, e.g., `mdfy_live_a1b2`)* |
| `key_hash` | `CHAR(64) UNIQUE NOT NULL` *(SHA-256 hex digest)* |
| `is_active` | `BOOL NOT NULL DEFAULT true` |
| `last_used_at` | `TIMESTAMPTZ` |
| `created_by` | `TEXT NOT NULL` |
| `created_at` | `TIMESTAMPTZ NOT NULL` |
| `revoked_at` | `TIMESTAMPTZ` |
| **Indexes** | `UNIQUE (name)`, `UNIQUE (key_hash)` *(hot Bearer lookup)*, B-tree `(is_active)` |

### 3.5 Domain 5: Runtime, Debugging & Attribution (`runlog` — 4 Tables)

#### `conversations`
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` *(**UUIDv7**)* |
| `agent_id` | `UUID REFERENCES agents(id) ON DELETE SET NULL` |
| `agent_name_snapshot` | `TEXT NOT NULL` |
| `title` | `TEXT NOT NULL DEFAULT ''` |
| `operator_id` | `TEXT NOT NULL CHECK (char_length(operator_id) <= 64)` |
| `created_at`, `updated_at` | `TIMESTAMPTZ NOT NULL` |
| **Indexes** | B-tree `(operator_id, updated_at DESC)`, B-tree `(agent_id, created_at DESC)` |

#### `messages` *(High-Growth)*
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` *(**UUIDv7**; cursor key)* |
| `conversation_id` | `UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE` |
| `run_id` | `UUID REFERENCES execution_runs(id) ON DELETE SET NULL` |
| `role` | `TEXT NOT NULL CHECK (role IN ('user', 'assistant'))` |
| `content` | `TEXT NOT NULL` *(**NO B-tree index**)* |
| `citations_json` | `JSONB` *(permissive historical read)* |
| `created_at` | `TIMESTAMPTZ NOT NULL` |
| **Indexes** | B-tree `(conversation_id, id DESC)`, B-tree `(created_at DESC)` |

#### `execution_runs` *(High-Growth)*
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` *(**UUIDv7**; cursor key)* |
| `request_id` | `TEXT NOT NULL CHECK (char_length(request_id) <= 64)` *(never `UUID`, avoids `22P02`)* |
| `source` | `TEXT NOT NULL CHECK (source IN ('chat', 'service_api', 'admin_test'))` |
| `target_type` | `TEXT NOT NULL CHECK (target_type IN ('agent', 'workflow'))` |
| `target_id` | `UUID NOT NULL` *(polymorphic; does not block config delete)* |
| `target_name_snapshot` | `TEXT NOT NULL` |
| `conversation_id` | `UUID REFERENCES conversations(id) ON DELETE SET NULL` |
| `operator_id` | `TEXT NOT NULL CHECK (char_length(operator_id) <= 64)` |
| `status` | `TEXT NOT NULL CHECK (status IN ('running', 'completed', 'failed', 'cancelled'))` |
| `error_code` | `TEXT` |
| `warning_code` | `TEXT` *(e.g., `AGENT_LOOP_LIMIT`)* |
| `error_message` | `TEXT` |
| `input_summary` | `TEXT NOT NULL DEFAULT ''` |
| `output_summary` | `TEXT NOT NULL DEFAULT ''` |
| `prompt_tokens`, `completion_tokens`, `total_tokens` | `INT NOT NULL DEFAULT 0` |
| `latency_ms` | `INT NOT NULL DEFAULT 0` |
| `started_at` | `TIMESTAMPTZ NOT NULL` |
| `finished_at` | `TIMESTAMPTZ` |
| **Indexes** | B-tree `(target_type, target_id, id DESC)`, B-tree `(operator_id, id DESC)`, B-tree `(status, id DESC)`, B-tree `(request_id)`, B-tree `(started_at DESC)` |

#### `run_steps` *(High-Growth)*
| Column / Constraint | Type & Rules |
| :--- | :--- |
| `id` | `UUID PRIMARY KEY` *(**UUIDv7**)* |
| `run_id` | `UUID NOT NULL REFERENCES execution_runs(id) ON DELETE CASCADE` |
| `step_index` | `INT NOT NULL CHECK (step_index >= 0)` |
| `node_id` | `TEXT NOT NULL` |
| `node_type` | `TEXT NOT NULL CHECK (node_type IN ('start', 'kb_retrieve', 'llm', 'mcp_tool', 'synthesis', 'end'))` |
| `status` | `TEXT NOT NULL CHECK (status IN ('running', 'completed', 'failed', 'cancelled'))` |
| `input_json` | `JSONB` *(capped at `64KB` UTF-8; permissive historical read)* |
| `output_json` | `JSONB` *(capped at `64KB` UTF-8; permissive historical read)* |
| `io_truncated` | `BOOL NOT NULL DEFAULT false` |
| `error_code` | `TEXT` |
| `error_message` | `TEXT` |
| `prompt_tokens`, `completion_tokens` | `INT NOT NULL DEFAULT 0` |
| `latency_ms` | `INT NOT NULL DEFAULT 0` |
| `started_at` | `TIMESTAMPTZ NOT NULL` |
| `finished_at` | `TIMESTAMPTZ` |
| **Indexes** | `UNIQUE (run_id, step_index)`, B-tree `(started_at DESC)` |

---

## 4. AI-Executable Database & Vector Performance Rules

| Rule | Enforcement Point | Rationale |
| :--- | :--- | :--- |
| **Mandatory RAG `top_k` Bounds (`1..20`)** | DB `CHECK` (`knowledge_bases.default_top_k`, `agents.rag_top_k`), `workflow/codec.go`, API DTOs, and runtime Qdrant clamp. | **NEVER** allow unbounded vector search; prevents Qdrant RAM spikes and context overflows. |
| **No B-Tree Indexes on Large `TEXT`** | Strictly forbidden on `document_chunks.content`, `documents.raw_content`, `agents.system_prompt`, and `messages.content`. | Prevents PostgreSQL `8191`-byte tuple limit crashes (`SQLSTATE 54000`) and write amplification. Use `GIN(to_tsvector(...))` if full-text search is added later. |
| **Dual Pagination SQL Patterns** | Config tables: `LIMIT $1 OFFSET $2` with `page * page_size <= 10000`. High-growth tables (`messages`, `execution_runs`): UUIDv7 cursor `WHERE id < $1 ORDER BY id DESC LIMIT $2` (fetch `limit + 1`). | Guarantees O(1) seek performance on logs and conversations as rows accumulate. |
| **Zero Network I/O Inside `pgx.Tx`** | Code-level invariant across L2/L3 (`DB_POOL_MAX_CONNS = 25`). | Never hold a DB transaction open across LLM, embedding, Qdrant, or MCP HTTP calls. |
| **Bounded Payloads** | `MAX_UPLOAD_BYTES = 5242880` (`5MB` doc cap) + `64KB` UTF-8 step I/O truncation (`io_truncated = true`). | Protects WAL, TOAST tables, and Admin inspector response sizes. |

### 4.1 High-Growth Tables & Archival Posture (4 Flagged Tables)

| Table | Required Composite / Time Indexes | Stage 2 / Stage 3 Archival Strategy |
| :--- | :--- | :--- |
| `messages` | `(conversation_id, id DESC)`, `(created_at DESC)` | Batch-purge or archive conversations inactive `> 180` days (`ON DELETE CASCADE`). |
| `execution_runs` | `(target_type, target_id, id DESC)`, `(operator_id, id DESC)`, `(status, id DESC)`, `(started_at DESC)` | Primary retention anchor: batch `DELETE` (5k rows/batch) where `started_at < now() - interval '90 days'`, or monthly declarative partitioning in Stage 2. |
| `run_steps` | `(run_id, step_index)`, `(started_at DESC)` | Reclaimed automatically via `ON DELETE CASCADE` when parent `execution_runs` rows are purged; bounded by `64KB` I/O cap. |
| `document_chunks` | `(doc_id, chunk_index)`, `(kb_id, created_at DESC)` | Bounded by active KBs; deleted via Qdrant-first (`wait=true`) sweep followed by PG cascade delete. |

---

## 5. Native Qdrant Collection & Payload Design

* **Dynamic Collection Naming:** `{QDRANT_COLLECTION_PREFIX}chunks_dim_{dim}` (e.g., `dev_chunks_dim_1536`, `prod_chunks_dim_1536`, `prod_chunks_dim_768`). Isolated across `qdrant-prod.service` (`127.0.0.1:6333`/gRPC `6334`) and `qdrant-dev.service` (`<UBUNTU_LAN_IP>:16333`/gRPC `16334`).
* **Lazy Idempotent Provisioning:** On first KB creation or ingestion for a given `embedding_dim`, `platform/qdrant` ensures the collection exists (`vectors: { size: dim, distance: "Cosine" }`) and creates payload indexes once.
* **Zero Secondary Mapping Table:** Qdrant **Point ID = `document_chunks.id`** (UUID string) directly.
* **Lean Payload (RAM Conservation):** Full Markdown chunk text is **NOT** stored in Qdrant. Retrieval returns `<= 20` Point IDs + citation headers, then hydrates text from PostgreSQL in one primary-key batch query.

| Component / Field | Type | Indexed in Qdrant? | Role |
| :--- | :--- | :--- | :--- |
| **Point ID** | `UUID` (`document_chunks.id`) | Primary ID | Direct 1:1 link to PostgreSQL; zero mapping table. |
| **Vector** | `float32[dim]` | HNSW (`Cosine`) | Dense embedding from KB's locked `embedding_model_id`. |
| `payload.kb_id` | `keyword` (UUID string) | **Yes** (`keyword`) | Mandatory filter on every RAG query & KB delete/reconcile sweep. |
| `payload.doc_id` | `keyword` (UUID string) | **Yes** (`keyword`) | Fast deletion/cleanup filter on document delete or failed re-index. |
| `payload.chunk_id` | `keyword` (UUID string) | **Yes** (`keyword`) | Explicit traceability matching `document_chunks.id`. |
| `payload.doc_title` | `string` | No *(stored only)* | Citation label emitted directly in SSE `citations` event. |
| `payload.heading_path` | `string` | No *(stored only)* | Markdown heading breadcrumb (e.g., `# Deploy > ## Systemd`) for citations. |

---

## 6. Data-Layer Consistency, Ghost-Vector Defense & Recovery Rules

| Operation / Scenario | Exact Protocol |
| :--- | :--- |
| **Document / KB Delete** *(Qdrant-First, `wait=true`)* | 1) Call Qdrant `DeletePointsByFilter` (`doc_id` or `kb_id`) with **`wait=true`** (`<= 2` transient retries). 2) Only after Qdrant confirms commit, execute PostgreSQL `DELETE` (`ON DELETE CASCADE`). If Qdrant fails, abort and keep PG intact so the operator can retry cleanly. |
| **Document Ingestion** *(PG-First, Idempotent)* | 1) Check `UNIQUE (kb_id, content_sha256)` (`409 CONFLICT` on duplicate). 2) Insert `documents` row (`status = 'indexing'`) and `document_chunks` (deterministic UUIDv7 IDs). 3) Batch-upsert vectors (`<= 32` chunks/batch) to Qdrant using `document_chunks.id`. 4) Flip `documents.status = 'ready'`. On failure: best-effort Qdrant `DeletePointsByFilter(doc_id, wait=true)` and update `status = 'failed'` with `error_code` + `error_message`. |
| **Read-Path Ghost & Partial-Index Filter** | Hydrate Qdrant hits strictly via: `SELECT c.id, c.content, c.heading_path, d.title FROM document_chunks c JOIN documents d ON d.id = c.doc_id WHERE c.id = ANY($1) AND d.status = 'ready'`. Blocks partially indexed chunks from leaking into RAG answers and discards any orphan Point IDs missing in PG (emitting `slog.Warn("ghost_vector_detected")`). |
| **Boot-Time Recovery Sweeper** *(runs in `cmd/server`)* | On startup (before serving traffic): 1) Reset stale `documents.status = 'indexing'` → `status = 'failed'` (`error_code = 'INTERNAL_ERROR'`, *"interrupted by restart; re-index"*) and fire async Qdrant `DeletePointsByFilter(doc_id, wait=true)` cleanup. 2) Mark orphaned `execution_runs.status = 'running'` → `status = 'failed'`. |
| **On-Demand Orphan Reconciliation** | Expose Admin endpoint `POST /api/v1/admin/kbs/{id}/reconcile`: scrolls Qdrant points filtered by `kb_id`, diffs Point IDs against live `document_chunks` joined with `documents.status = 'ready'`, deletes orphan points with **`wait=true`**, and returns `{ scanned_points, deleted_orphans }`. |

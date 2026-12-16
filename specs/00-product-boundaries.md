# Mini-Dify — Phase 1 Product Boundaries

## 1. Product Positioning

**Mini-Dify** is a lightweight, self-hosted internal AI application platform enabling engineering teams to centrally manage model providers, configure Markdown-backed RAG and remote MCP-powered agents or minimal JSON workflows on one unified runtime, and consume them safely via a read-only streaming chat console and REST APIs.

---

## 2. Hard Constraints

* **Team:** 1 developer (with AI assistance)
* **Target Scale:** 20–50 internal engineering users
* **Deployment:** Single-host Docker Compose
* **Timeline:** 1-week MVP sprint
* **Architecture Posture:** Stack-agnostic contract — no programming languages, web frameworks, LLM SDKs, or storage/vector engines are selected in this document (deferred to the architecture phase).

---

## 3. Phase 1 Scope Matrix (Build / Downgrade / Non-Goals)

| Capability Group (Baseline Modules) | Bucket | Phase 1 Scope & Rationale |
| :--- | :--- | :--- |
| **Model Providers**<br>*(Integrations → Model Providers)* | **MUST BUILD** | Unified workspace-level registry for external or local LLMs and embedding models with encrypted credentials. |
| **Core Agent Configuration & Unified Runtime**<br>*(Orchestrate → Agent)* | **MUST BUILD** | Lightweight agent config (model + system prompt + KB + MCP tools) executing on a single unified LLM/MCP execution path shared with workflows, guarded by a hard max reasoning-iteration cap (no isolated sandboxes). |
| **Remote MCP Tool Integration**<br>*(Integrations → Tools [MCP client])* | **MUST BUILD** | Connect to remote HTTP/SSE MCP endpoints for tool discovery and execution with strict per-tool-call timeouts, replacing custom OpenAPI wrappers and plugin runtimes. |
| **Read-Only Streaming Chat Console & Service API**<br>*(Publish → Web App, Overview/API)* | **MUST BUILD** | Dedicated read-only Streaming Chat view separated from the Admin config console for safe daily consumption, plus key-authenticated REST endpoints; no hosted public sharing links. |
| **JSON-Defined DAG Workflows**<br>*(Orchestrate → Workflow & Chatflow)* | **DOWNGRADE** | Minimal JSON-defined DAGs sharing the unified LLM/MCP execution path, with step-by-step input/output inspection for workflow debugging; no visual drag-and-drop canvas, cron/webhook triggers, or loops. |
| **Markdown-Aware Classic Knowledge Base**<br>*(Knowledge → Classic Knowledge Base)* | **DOWNGRADE** | TXT and Markdown ingestion only (no PDF parsing, Knowledge Pipelines, rerankers, or external KB connectors) using Markdown-aware chunking (preserving headings and fenced code blocks) with source citations attached to RAG answers. |
| **Execution Logs & Basic Attribution**<br>*(Monitor → Logs, Dashboard)* | **DOWNGRADE** | Persistent per-run logs (inputs, outputs, step traces, latency, token usage, errors) plus a lightweight operator identifier logged on runs and config edits, exposed via a searchable log view and simple counters rather than a full analytics dashboard. |
| **Minimal Workspace & JSON Portability**<br>*(Workspace → Manage Members, Personal Settings, Export and Import)* | **DOWNGRADE** | Single internal Admin config console with zero RBAC/SSO/multi-user roles, minimal settings, and raw JSON export/import of agent and workflow configs rather than full Dify DSL parity. |
| **Visual Canvas, Legacy Basic Apps & UI Polish**<br>*(Orchestrate → Visual Editor, Basic Apps, App Toolkit, Go to Anything)* | **CUT (Non-Goal)** | Drag-and-drop graph builder, separate legacy Chatbot/Completion engines, optional UX add-ons (TTS/STT, follow-ups), and command palettes. |
| **Sandboxed Agents, Local MCP, PDF & Agent KB**<br>*(Orchestrate → Agent Sandboxes; Integrations → Local stdio MCP; Knowledge → Agent Knowledge Base, PDF Parsing)* | **CUT (Non-Goal)** | Isolated execution sandboxes, local `stdio` MCP subprocess management, PDF/Office document parsing, and agentic RAG (auto-indexing, multimodal/research retrieval, golden-question tuning). |
| **Ecosystem, Custom Extensions & Public Sharing**<br>*(Publish → Public Web App Links, MCP Server, Marketplace; Integrations → OpenAPI Wrappers, Plugin Runtime, Custom Endpoint)* | **CUT (Non-Goal)** | Public shareable web apps, exposing apps as MCP servers, template Marketplaces, custom OpenAPI/plugin runtimes, and custom HTTP extension hooks. |
| **Advanced LLMOps & Enterprise Governance**<br>*(Monitor → Annotation System, Third-Party Tracing; Publish → IP Access Control; Knowledge → Request Rate Limit, Storage & Document Quotas, File Security Scan; Workspace → RBAC/SSO)* | **CUT (Non-Goal)** | Human-in-the-loop Q&A overrides, external observability/tracing platform connectors, RBAC/SSO, IP allowlists, rate limits, quotas, and antivirus file scanning. |

---

## 4. Red-Team Risks & Phase 1 Mitigations / Deferrals

| Perspective | Risk / Blind Spot | Phase 1 Mitigation | Explicitly Deferred |
| :--- | :--- | :--- | :--- |
| **Senior Backend Architect** | **Shared-Credential Blast Radius & Zero Attribution:** Everyone sharing one Admin account risks accidental config edits and unattributed external tool calls. | Separate a read-only Streaming Chat view from the Admin config console, and log a lightweight operator identifier on runs and config edits. | Full RBAC, SSO integration, and per-user credential or secret isolation. |
| **Senior Backend Architect** | **MCP Transport Fragility & Unbounded Agent Loops:** Hanging tool calls, crashed local subprocesses, or infinite reasoning loops can stall the single Docker host. | Support remote HTTP/SSE MCP endpoints only, enforce strict per-tool-call timeouts, and enforce a hard max reasoning-iteration cap. | Local `stdio` MCP subprocess management, isolated execution sandboxes, and multi-host worker isolation. |
| **Solo Full-Stack Developer** | **Hidden Dual-Engine Scope Creep:** Building separate DAG and streaming Agent runtimes doubles runtime and UI state-machine complexity in a 7-day sprint. | Share one unified underlying LLM/MCP execution path between Agents and minimal JSON-defined DAGs. | Advanced DAG control flow (loops, parallel fan-out, cron/webhook triggers, human-in-the-loop pauses) and visual canvas state sync. |
| **Solo Full-Stack Developer** | **MCP Spec Edge Cases & Error UX:** Transport variants, dynamic schemas, and malformed tool errors can consume sprint time inside a streaming UI. | Scope MCP to remote HTTP/SSE tool discovery and invocation, surfacing structured timeout/tool errors cleanly in streaming chat and run logs. | Non-tool MCP primitives (resources, prompts, sampling), OpenAPI/Swagger wrappers, and plugin runtimes. |
| **Internal Engineer** | **Raw JSON DAGs Lose to Plain Code:** Editing and debugging raw JSON workflows in a web form is slower and more brittle than writing a short script. | Provide step-by-step input/output inspection for workflow testing alongside raw JSON export/import for external versioning. | Drag-and-drop visual node editor, schema-aware IDE autocomplete, and native Git/PR synchronization. |
| **Internal Engineer** | **Fragile RAG Quality & Friction to Consume Shared Agents:** Naive fixed-size chunking breaks code/headings, PDFs are excluded, and sharing requires entering Admin mode. | Upgrade to Markdown-aware chunking (preserving headings and fenced code blocks), attach source citations to RAG answers, and expose a dedicated read-only Chat view. | PDF/Office parsing, hybrid search/reranker tuning, Agent Knowledge Base, and public external sharing links. |

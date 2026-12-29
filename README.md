# Mini-Dify

> Companion repository for the Medium series **Building Mini-Dify from Scratch to Production** using Spec-Driven Development (SDD) with Gemini & Antigravity.

## Current Milestone: `part-1.5` (Phase 1 Complete — Zero Application Code)

If you are looking at this repository at the `part-1.5` tag, **the absence of application code is intentional.**

In Spec-Driven Development, we lock *what* we are building, *how* it fits together, and *what rules AI agents must obey* before generating any Go or Vue code. Phase 1 completes three Git-tagged foundations:

- **`part-1.3`** — Immutable product boundaries ([`specs/00-product-boundaries.md`](./specs/00-product-boundaries.md))
- **`part-1.4`** — L0–L5 architecture, fault-tolerant runtime/HTTP/SSE contracts, and 14-table PostgreSQL + dual-Qdrant schema ([`specs/01-architecture.md`](./specs/01-architecture.md), [`specs/02-database-schema.md`](./specs/02-database-schema.md))
- **`part-1.5`** — Tool-agnostic [`AGENTS.md`](./AGENTS.md), path-scoped [`.agents/rules/`](./.agents/rules/), task-triggered [`.agents/skills/`](./.agents/skills/), and the first module contract ([`specs/contracts/provider-api.md`](./specs/contracts/provider-api.md))

## Project Constraints & Locked Phase 1 Stack

- **Team:** 1 developer (with AI assistance)
- **Target Scale:** 20–50 internal engineering users
- **Deployment:** Single LAN Ubuntu host (Zero-Docker native Linux via `systemd` + `go:embed`, ADR-004; amends Part 1.3 Docker Compose)
- **Timeline:** 1-week MVP sprint
- **Locked Stack:** Go Modular Monolith (L0–L5) + `go:embed`, Vue 3 + TypeScript + Vite + pure Tailwind CSS SPA, PostgreSQL 16 (`pgx`) + isolated native Qdrant (`prod`/`dev`)

### Locked Phase 1 Highlights
- **Core MVP (`MUST BUILD`):** Unified Model Providers, Lightweight Agent Configuration & Unified Runtime, Remote HTTP/SSE MCP Tool Integration, and a Read-Only Streaming Chat Console + Service API.
- **Pragmatic Scope (`DOWNGRADE`):** Minimal JSON-defined DAG workflows with step-by-step I/O inspection, TXT/Markdown-aware RAG with citations, and basic run logs with lightweight operator attribution (zero RBAC).
- **Explicit Non-Goals (`CUT`):** Visual drag-and-drop canvas, multi-tenant RBAC/SSO, PDF parsing, local `stdio` MCP subprocesses, isolated execution sandboxes, Marketplace, and enterprise governance quotas.

See [`specs/00-product-boundaries.md`](./specs/00-product-boundaries.md), [`specs/01-architecture.md`](./specs/01-architecture.md), and [`specs/02-database-schema.md`](./specs/02-database-schema.md) for the full contracts.

## Repository Structure

```text
mini-dify/
├── .gitignore
├── AGENTS.md                                      # Tool-agnostic Agent Constitution & spec routing (Part 1.5)
├── README.md
├── .agents/
│   ├── rules/
│   │   ├── backend-go.md                          # Path-scoped Go / net/http / pgx / PG rules (backend/**)
│   │   └── frontend-vue.md                        # Path-scoped Vue 3 / TS / Tailwind rules (frontend/**)
│   └── skills/
│       ├── l2-domain-audit/
│       │   └── SKILL.md                           # Pre-commit L2/L4 architecture & security audit SOP
│       └── module-api-contract/
│           └── SKILL.md                           # Module HTTP/SSE API contract drafting SOP
└── specs/
    ├── 00-product-boundaries.md                   # Immutable Phase 1 MVP scope snapshot (Part 1.3)
    ├── 01-architecture.md                         # ADRs, L0–L5 layers, runtime, HTTP/SSE, LAN ops (Part 1.4)
    ├── 02-database-schema.md                      # 14-table PostgreSQL 16 + dual-Qdrant schema (Part 1.4)
    └── contracts/
        └── provider-api.md                        # Phase 1 provider module HTTP API contract (Part 1.5)
```

## How to Reuse These AI Guardrails

This repository uses a lightweight, 3-tier guardrail layout anchored in [`AGENTS.md`](./AGENTS.md) and [`.agents/`](./.agents/):

1. **Root Constitution ([`AGENTS.md`](./AGENTS.md)):** Always-on red lines, behavioral directives, and a targeted spec-routing table compatible with `AGENTS.md`-aware coding agents (Antigravity, Codex, Cursor, etc.).
2. **Path-Scoped Rules ([`.agents/rules/`](./.agents/rules/)):** Glob-triggered rules ([`backend-go.md`](./.agents/rules/backend-go.md) for `backend/**`, [`frontend-vue.md`](./.agents/rules/frontend-vue.md) for `frontend/**`) that enforce stack constraints without bloating unrelated prompts.
3. **Task-Triggered Skills ([`.agents/skills/`](./.agents/skills/)):** On-demand SOPs — [`module-api-contract/SKILL.md`](./.agents/skills/module-api-contract/SKILL.md) before implementing a module, and [`l2-domain-audit/SKILL.md`](./.agents/skills/l2-domain-audit/SKILL.md) before committing L2/L4 changes.

To adapt this setup for your own project, copy `AGENTS.md` and `.agents/` into your repo root, replace the red lines and routing targets with your own `specs/`, and update the rule `globs` to match your source folders.

## Series Progress & Git Tags

Each article in the series has a dedicated Git tag so you can inspect the exact repository state at any step:

| Part | Topic | Git Tag | Article |
| :--- | :--- | :--- | :--- |
| **Part 1.1** | You Are the Architect, AI Is the Execution Team: How I Stopped Vibe Coding with Spec-Driven Development | — | [Read on Medium](https://levelup.gitconnected.com/you-are-the-architect-ai-is-the-execution-team-how-i-stopped-vibe-coding-with-spec-driven-30db31cee840) |
| **Part 1.2** | Why Vibe Coding Collapses at 5,000 Lines: Spec-Driven Development in Practice | — | [Read on Medium](https://medium.com/gitconnected/why-vibe-coding-collapses-at-5-000-lines-spec-driven-development-in-practice-8936dda96dd3) |
| **Part 1.3** | Stop Prompting Code First: AI-Assisted Product Scoping | [`part-1.3`](https://github.com/hawkbang-lab/mini-dify/tree/part-1.3) | [Read on Medium](https://medium.com/gitconnected/stop-prompting-code-first-a-step-by-step-guide-to-ai-assisted-product-scoping-91989717d495) |
| **Part 1.4** | L0–L5 Architecture, Fault-Tolerant Runtime/HTTP/SSE Contracts & 14-Table PostgreSQL + Dual-Qdrant Schema | [`part-1.4`](https://github.com/hawkbang-lab/mini-dify/tree/part-1.4) | [Read on Medium](https://medium.com/gitconnected/why-i-ditched-python-and-docker-for-a-native-go-vue-3-stack-to-build-an-ai-platform-a6e9f9664ea4)|
| **Part 1.5** | Tool-Agnostic `AGENTS.md`, Path-Scoped `.agents/rules/`, Task-Triggered `.agents/skills/` & `provider-api.md` Contract | [`part-1.5`](https://github.com/hawkbang-lab/mini-dify/tree/part-1.5) | *Coming soon* |

## Inspect This Snapshot Locally

```bash
git clone https://github.com/hawkbang-lab/mini-dify.git
cd mini-dify
git checkout part-1.5  # Or part-1.3 / part-1.4
```

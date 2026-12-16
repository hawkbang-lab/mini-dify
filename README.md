# Mini-Dify

> Companion repository for the Medium series **Building Mini-Dify from Scratch to Production** using Spec-Driven Development (SDD) with Gemini & Antigravity.

## Current Milestone: `part-1.3` (Zero Code — Spec Locked)

If you are looking at this repository at the `part-1.3` tag, **the absence of application code is intentional.**

In Spec-Driven Development, we lock down *what* we are building — and ruthlessly define what we are *not* building — before choosing a programming language, framework, or database schema. This snapshot contains our first Git-tracked engineering contract: [`specs/00-product-boundaries.md`](./specs/00-product-boundaries.md).

## Project Constraints (Phase 1 MVP)

Mini-Dify is a lightweight, self-hosted internal AI orchestration platform scoped under four hard constraints:

- **Team:** 1 developer (with AI assistance)
- **Target Scale:** 20–50 internal engineering users
- **Deployment:** Single-host Docker Compose
- **Timeline:** 1-week MVP sprint

### Locked Phase 1 Highlights
- **Core MVP (`MUST BUILD`):** Unified Model Providers, Lightweight Agent Configuration & Unified Runtime, Remote HTTP/SSE MCP Tool Integration, and a Read-Only Streaming Chat Console + Service API.
- **Pragmatic Scope (`DOWNGRADE`):** Minimal JSON-defined DAG workflows with step-by-step I/O inspection, TXT/Markdown-aware RAG with citations, and basic run logs with lightweight operator attribution (zero RBAC).
- **Explicit Non-Goals (`CUT`):** Visual drag-and-drop canvas, multi-tenant RBAC/SSO, PDF parsing, local `stdio` MCP subprocesses, isolated execution sandboxes, Marketplace, and enterprise governance quotas.

See [`specs/00-product-boundaries.md`](./specs/00-product-boundaries.md) for the complete scope matrix and multi-persona red-team mitigations.

## Repository Structure

```text
mini-dify/
├── .gitignore
├── README.md
└── specs/
    └── 00-product-boundaries.md   # Stack-agnostic Phase 1 MVP contract (Part 1.3)
```

## Series Roadmap & Git Snapshots

Each article in the series has a dedicated Git tag so you can inspect the exact repository state at any step:

| Part | Topic | Git Tag | Article |
| :--- | :--- | :--- | :--- |
| **Part 1.1** | You Are the Architect, AI Is the Execution Team: How I Stopped Vibe Coding with Spec-Driven Development | — | [Read on Medium](https://levelup.gitconnected.com/you-are-the-architect-ai-is-the-execution-team-how-i-stopped-vibe-coding-with-spec-driven-30db31cee840) |
| **Part 1.2** | Why Vibe Coding Collapses at 5,000 Lines: Spec-Driven Development in Practice | — | [Read on Medium](https://medium.com/gitconnected/why-vibe-coding-collapses-at-5-000-lines-spec-driven-development-in-practice-8936dda96dd3) |
| **Part 1.3** | Stop Prompting Code First: AI-Assisted Product Scoping | [`part-1.3`](https://github.com/hawkbang-lab/mini-dify.git) | [Read on Medium](https://medium.com/gitconnected/stop-prompting-code-first-a-step-by-step-guide-to-ai-assisted-product-scoping-91989717d495) |

## Inspect This Snapshot Locally

```bash
git clone https://github.com/hawkbang-lab/mini-dify.git
cd mini-dify
git checkout part-1.3
```
# Codefence Go rewrite — specification pack

This directory is a **spec-driven development (SDD)** bootstrap for a **new Go repository**. It does **not** change the TypeScript implementation in this repo. Copy or move these documents into the new Go repo (recommended path: `specs/`) and implement against them.

**Source of truth for current behavior:** TypeScript `src/` plus existing feature docs under [`docs/features/`](../features/). Specs here translate that behavior into Go requirements, add **binary size / startup NFRs**, and introduce an **MCP server** for AI agent queries.

## Why Go

| Goal | Rationale |
| ---- | --------- |
| Faster cold start | Agents and hooks invoke `codefence` frequently; Node + npm install add latency. |
| Smaller deployable | Single static (or mostly-static) binary per OS/arch; no Node runtime required. |
| Better scan throughput | Concurrent file I/O and CPU-bound regex/entropy without event-loop overhead. |
| Long-lived agent process | MCP stdio server stays warm; agents call tools instead of spawning a full CLI each time. |

## Spec index (implementation order)

| # | Document | Status | Scope |
| - | -------- | ------ | ----- |
| 00 | [00-product-vision.md](00-product-vision.md) | proposed | Goals, non-goals, SDD process |
| 01 | [01-architecture.md](01-architecture.md) | proposed | Packages, boundaries, data flow |
| 02 | [02-nfr-size-startup.md](02-nfr-size-startup.md) | proposed | Binary size, startup, memory budgets |
| 03 | [03-cli-and-commands.md](03-cli-and-commands.md) | proposed | CLI parity with TS `codefence` |
| 04 | [04-scan-orchestrator.md](04-scan-orchestrator.md) | proposed | Aspects, context, exit codes |
| 05 | [05-finding-model.md](05-finding-model.md) | proposed | Unified finding schema |
| 06 | [06-secure-coding-rules.md](06-secure-coding-rules.md) | proposed | Built-in `code` line rules |
| 07 | [07-secret-engine.md](07-secret-engine.md) | proposed | Semgrep-subset YAML + entropy |
| 08 | [08-deps-scanning.md](08-deps-scanning.md) | proposed | OSV provider, cache, HTTP |
| 09 | [09-deps-extractors.md](09-deps-extractors.md) | proposed | Multi-ecosystem extraction matrix |
| 10 | [10-config-and-env.md](10-config-and-env.md) | proposed | `codefence-config.yml` + env |
| 11 | [11-output-formats.md](11-output-formats.md) | proposed | table / NDJSON |
| 12 | [12-hooks.md](12-hooks.md) | proposed | pre-commit, background-scan |
| 13 | [13-install-ai.md](13-install-ai.md) | proposed | Assistant guardrail install |
| 14 | [14-mcp-server.md](14-mcp-server.md) | proposed | **MCP tools for AI agents** |
| 15 | [15-testing-and-acceptance.md](15-testing-and-acceptance.md) | proposed | Tests, fixtures, gates |
| 16 | [16-repo-bootstrap.md](16-repo-bootstrap.md) | proposed | New Go repo layout + move checklist |
| — | [FEATURE_TEMPLATE.md](FEATURE_TEMPLATE.md) | template | New feature specs in the Go repo |

## SDD workflow (Go repo)

1. **Spec first** — Every user-visible behavior lives in a feature spec (use `FEATURE_TEMPLATE.md`).
2. **Acceptance tests from specs** — Write failing tests / golden fixtures that encode the Behavior and Examples sections.
3. **Implement the smallest slice** that turns those tests green.
4. **Do not expand scope** beyond the open checklist for that feature.
5. **Update the spec status** (`proposed` → `partial` → `implemented`) only when the checklist is complete.

Recommended slice order for greenfield:

1. CLI skeleton + config merge + exit codes (`03`, `10`)
2. Finding model + table/NDJSON output (`05`, `11`)
3. Scan orchestrator + git/path scoping (`04`)
4. Secure-coding rules (`06`)
5. Secret engine + builtin rules (`07`)
6. Deps extractors + OSV (`09`, `08`)
7. Hooks + install (`12`, `13`)
8. MCP server (`14`) — can start after scan library API exists
9. Harden NFRs (`02`) continuously; gate releases on budgets

## Relationship to TypeScript codefence

| Topic | Policy |
| ----- | ------ |
| Behavioral parity | CLI flags, aspect model, finding fields, config keys, and secret/deps semantics should match TS unless a Go spec explicitly documents a deliberate change. |
| Distribution | Go binary is a **separate** product/repo; npm `codefence` may continue independently until a migration decision. |
| Shared assets | Port builtin secret YAML, AI templates, and example fixtures; keep rule IDs stable for agent docs. |
| This folder | Authored in the TS repo for convenience; **intended to move** into the Go repo as the living specs. |

## Provenance

Derived from:

- [`README.md`](../../README.md), [`CONTRIBUTING.md`](../../CONTRIBUTING.md), [`AGENTS.md`](../../AGENTS.md)
- [`docs/AI-ASSISTANTS.md`](../AI-ASSISTANTS.md), [`docs/HOOKS.md`](../HOOKS.md), [`docs/dependency-support.md`](../dependency-support.md)
- Feature specs under [`docs/features/`](../features/)
- Implementation under [`src/`](../../src/), especially `cli.ts`, `scan/`, `rules/`, `hooks/`, `install/`

MCP transport/tools requirements align with the [Model Context Protocol](https://modelcontextprotocol.io/) (stdio primary; Streamable HTTP optional later).

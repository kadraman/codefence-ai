---
title: "Codefence Go — Product Vision"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-17
issue: "TBD"
scope: "product|process"
---

## Summary

Build **Codefence Go**: a security-guardrail CLI and library rewritten in Go for **fast startup**, **small binaries**, and first-class **MCP tool access** so AI coding agents can query scans without paying Node cold-start costs. Behavior should match the TypeScript Codefence product (secrets, secure-coding rules, OSV dependency scanning, hooks, AI install) unless a Go spec documents an intentional change.

## Problem Statement

1. TypeScript Codefence requires Node 18+ and npm install paths; agent loops run `codefence scan --staged` repeatedly and feel startup latency.
2. Embedding or shipping Codefence into non-JS repos forces a Node dependency.
3. Agents today shell out to CLI text; they lack a structured, discoverable tool surface for targeted queries (`scan`, `get_findings`, `query_by_path`, `deps_lookup`).

## Goals

1. **Parity** with TS scan aspects `code` and `deps`, CLI commands, config precedence, and finding schema.
2. **Minimal binary size** and **sub-100ms** help/startup budgets (see [02-nfr-size-startup.md](02-nfr-size-startup.md)).
3. **MCP server** (`codefence mcp`) exposing tools for AI agents (see [14-mcp-server.md](14-mcp-server.md)).
4. **Spec-driven development**: no feature merges without an accepted spec and passing acceptance tests.
5. Cross-platform: linux/darwin/windows, amd64/arm64.

## Non-Goals (v1)

1. Replacing Semgrep, CodeQL, or full SAST platforms.
2. Hosting a remote multi-tenant vulnerability database (OSV remains the default remote provider).
3. Aider-style full repo symbol ranking / general code navigation index (out of scope; MCP is security-scan oriented).
4. Custom vuln providers beyond a stub/config surface (match TS: custom provider flagged but not fully supported until specified).
5. Changing rule IDs or NDJSON field names in ways that break existing agent guardrail docs without a migration section.

## Success Metrics

| Metric | Target |
| ------ | ------ |
| `codefence --help` cold start (linux amd64, warm FS) | ≤ 50 ms p95 |
| `codefence scan --staged` empty repo (no findings, git available) | ≤ 150 ms p95 excluding network |
| Release binary size (linux amd64, stripped) | ≤ 12 MiB |
| MCP `initialize` + `tools/list` after process start | ≤ 80 ms p95 |
| Parity suite vs TS fixtures | 100% of committed golden cases pass |

## SDD Process Requirements

1. Every feature has a markdown spec using [FEATURE_TEMPLATE.md](FEATURE_TEMPLATE.md).
2. Specs include Behavior, CLI/MCP surface, Config, Examples, Testing Strategy, and Checklist.
3. Implementation PRs must link the spec and tick checklist items.
4. Status values: `proposed` | `partial` | `implemented` | `deferred` | `rejected`.
5. Open Questions must be resolved or explicitly deferred before marking `implemented`.

## References

- TypeScript Codefence README and `docs/features/*`
- [01-architecture.md](01-architecture.md)
- [14-mcp-server.md](14-mcp-server.md)

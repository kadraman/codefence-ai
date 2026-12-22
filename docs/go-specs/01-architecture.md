---
title: "Codefence Go — Architecture"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-17
issue: "TBD"
scope: "architecture"
---

## Summary

Codefence Go is a modular CLI: a thin command layer over a **scan library**, with shared finding/output packages, and an MCP adapter that reuses the same library API. Dependencies stay minimal to protect startup time and binary size.

## Problem Statement

A monolithic main package would couple CLI flags, OSV HTTP, YAML rules, and MCP protocol, making size budgets and testing harder. The TypeScript layout (`cli` → `scan/runner` → aspects) should be preserved as Go packages with clear boundaries.

## Proposed Solution

### Package layout (Go module)

```text
cmd/codefence/          # main: CLI + mcp entry
internal/cli/           # argv parsing, help, command dispatch
internal/config/        # codefence-config.yml + env merge
internal/git/           # staged/unstaged changed files
internal/scan/          # orchestrator, context, aspects registry
internal/scan/code/     # secure-coding + secret wiring
internal/scan/secret/   # YAML rules, entropy, remote cache
internal/scan/deps/     # extractors, OSV client, deps cache
internal/rules/         # built-in secure-coding rules
internal/findings/      # Finding type, severity, confidence
internal/output/        # table + NDJSON writers
internal/hooks/         # pre-commit, background, worker, debounce
internal/install/       # AI assistant file merge
internal/mcp/           # MCP JSON-RPC stdio server + tools
internal/cache/         # .codefence/cache helpers
pkg/codefence/          # optional public library API (stable subset)
rules/secret/           # embedded builtin.yml (go:embed)
templates/ai/           # embedded install templates (go:embed)
```

### Layering rules

1. `cmd/codefence` may import `internal/*` only.
2. `internal/mcp` and `internal/cli` both call `internal/scan` — neither owns scan logic.
3. `internal/scan/deps` owns HTTP to OSV; no network in secret matching or secure-coding rules.
4. Embed assets with `go:embed`; do not read from npm package paths.
5. Prefer stdlib (`net/http`, `encoding/json`, `regexp`, `os/exec`) over large frameworks.
6. YAML: one small dependency (e.g. `gopkg.in/yaml.v3`) justified in [02-nfr-size-startup.md](02-nfr-size-startup.md).
7. No CGO in default release builds (`CGO_ENABLED=0`).

### Data flow

```mermaid
flowchart TD
  CLI[cli_or_mcp] --> Parse[config_merge]
  Parse --> Ctx[build_ScanContext]
  Ctx --> Resolve[resolve_aspects]
  Resolve --> Code[code_aspect]
  Resolve --> Deps[deps_aspect]
  Code --> Rules[secure_coding]
  Code --> Secret[secret_engine]
  Deps --> Extract[manifest_extractors]
  Deps --> OSV[osv_client_cache]
  Rules --> Findings[Finding_list]
  Secret --> Findings
  OSV --> Findings
  Findings --> Out[table_or_ndjson]
  Findings --> MCPOut[mcp_tool_result]
```

### Aspect model (parity)

| Aspect ID | Label | Role |
| --------- | ----- | ---- |
| `code` | Code / secrets | Secure-coding line rules + secret engine |
| `deps` | Dependencies | Manifest extraction + OSV vulnerability query |

Default aspects: `[code]`. Auto-add `deps` when dependency manifests are in scope unless the user set `--only` or `--skip deps` (match TS `resolveAspects`). Skipping other aspects (e.g. `--skip code`) does not suppress that auto-inclusion.

### Process models

| Mode | Process lifetime | Use |
| ---- | ---------------- | --- |
| CLI one-shot | Short | Hooks, CI, scripts |
| MCP stdio | Long-lived subprocess | AI agents (Cursor, Claude, Copilot agents) |

Both modes must share identical scan semantics and config precedence.

### Error and exit policy

| Situation | CLI exit | MCP tool result |
| --------- | -------- | --------------- |
| Findings in a run aspect | `1` | Structured findings + `ok: false` / `failedAspects` |
| Config / flag error | `2` (Go convention; document vs TS `1`) | `isError: true` |
| Provider network failure | Non-zero; warn + fail deps aspect (parity with TS policy) | Tool error with retryable flag |
| Help / success no findings | `0` | `ok: true`, empty findings |

**Deliberate Go change:** use exit code `2` for usage/config errors when distinguishable; document in migration notes. Finding failures remain `1`.

### Security boundaries

1. MCP and CLI never exfiltrate file contents beyond finding evidence snippets already present in TS output.
2. Remote secret-rule downloads require checksum verification before cache activation.
3. OSV queries send package coordinates only, not source file bodies.
4. Background worker must not listen on a network port in v1 (MCP stdio only unless Streamable HTTP is explicitly enabled later).

## Implementation Checklist

- [ ] Package layout documented and created in Go repo
- [ ] Shared library API usable from CLI and MCP
- [ ] No CGO in release builds
- [ ] Dependency allowlist reviewed against size budget

## References

- TS: `src/cli.ts`, `src/scan/runner.ts`, `src/scan/types.ts`
- [02-nfr-size-startup.md](02-nfr-size-startup.md)
- [14-mcp-server.md](14-mcp-server.md)

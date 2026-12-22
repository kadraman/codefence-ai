---
title: "Codefence Go — MCP Server for AI Agent Queries"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-18
issue: "TBD"
scope: "mcp|agents"
---

## Summary

Add `codefence mcp`: a **Model Context Protocol** server (stdio transport) that exposes security-scan tools so AI agents can invoke structured operations (`scan`, `get_findings`, `query_by_path`, `deps_lookup`, and supporting tools) without shelling out to the CLI for every query. The server reuses the same scan library as the CLI.

## Problem Statement

Agent loops that repeatedly spawn `codefence scan` pay process startup and must parse human/NDJSON text from a shell. MCP provides discoverable tools with JSON schemas, long-lived process reuse (amortizes startup — see [02-nfr-size-startup.md](02-nfr-size-startup.md)), and safer structured results for tool-calling models.

## Proposed Solution

### Transport (v1)

1. **Primary:** MCP **stdio** — newline-delimited JSON-RPC 2.0 on stdin/stdout; logs on **stderr only**.
2. **Not in v1:** Streamable HTTP (may be a later feature spec).
3. Protocol alignment: MCP specification revisions **2024-11-05** minimum; prefer compatibility with **2025-06-18** tools shape (`name`, `description`, `inputSchema`, optional `outputSchema` / annotations).
4. On `initialize`, declare capability: `{ "tools": {} }` (listChanged optional false for v1).

### Process model

```text
Agent host  --spawns-->  codefence mcp --cwd <repo>
                stdin/stdout JSON-RPC
                stderr logs
```

1. Working directory defaults to cwd; `--cwd` overrides repo root for all tools.
2. Config load uses same precedence as CLI relative to that cwd.
3. Compiled secret rules and HTTP clients persist for the process lifetime.
4. In-memory **last scan result** store powers `get_findings` / `query_by_path` as **read-only** views. Only `scan` runs a scan and replaces the store. Callers that need fresh data invoke `scan` first (optionally with `paths` for a path-scoped run), then call the query tools.

### Tools (v1 required)

#### 1. `scan`

Run a full guardrail scan (same semantics as `codefence scan`).

**Input schema (JSON Schema):**

```json
{
  "type": "object",
  "properties": {
    "staged": { "type": "boolean", "default": false },
    "paths": { "type": "array", "items": { "type": "string" } },
    "only": { "type": "array", "items": { "type": "string", "enum": ["code", "deps"] } },
    "skip": { "type": "array", "items": { "type": "string", "enum": ["code", "deps"] } },
    "depsScope": { "type": "string", "enum": ["changed", "tree"] },
    "secretMinConfidence": { "type": "string", "enum": ["low", "medium", "high"] },
    "refreshDeps": { "type": "boolean", "default": false }
  },
  "additionalProperties": false
}
```

**Result (structured content + text summary):**

```json
{
  "ok": true,
  "exitCode": 0,
  "aspects": [{ "aspect": "code", "status": "ok", "exitCode": 0 }],
  "findings": [],
  "findingCount": 0,
  "durationMs": 42
}
```

`ok` is false when any aspect failed; `findings` uses [05-finding-model.md](05-finding-model.md). Successful `scan` **replaces** the in-memory result store.

**CLI parity:** `staged` defaults to `false`, matching `codefence scan` (unstaged/working-tree changes unless `--staged`). Pass `"staged": true` for the equivalent of `codefence scan --staged` / `pre-commit`. When `paths` is set, path scoping wins (same as CLI `--paths`); `staged` is ignored for file discovery in that case.

#### 2. `get_findings`

Return findings from the last scan store (filtered). Does **not** run a scan — call `scan` first when the store is empty or stale.

```json
{
  "type": "object",
  "properties": {
    "kind": { "type": "string", "enum": ["code", "secret", "dependency"] },
    "severityMin": { "type": "string", "enum": ["critical", "high", "medium", "low"] },
    "ruleId": { "type": "string" },
    "limit": { "type": "integer", "minimum": 1, "maximum": 500, "default": 100 },
    "offset": { "type": "integer", "minimum": 0, "default": 0 }
  }
}
```

Result includes `findings`, `total`, `fromCache` booleans.

If the store is empty, return `findings: []`, `total: 0`, `fromCache: false`. Otherwise filter the store and set `fromCache: true`.

#### 3. `query_by_path`

Filter findings (and optional lightweight file risk summary) for one path or prefix from the last scan store. Does **not** run a scan — for a path-scoped refresh, call `scan` with `"paths": ["<path>"]` first, then `query_by_path`.

```json
{
  "type": "object",
  "required": ["path"],
  "properties": {
    "path": { "type": "string", "description": "Repo-relative file or directory prefix" },
    "includeChildren": { "type": "boolean", "default": true }
  }
}
```

Result (illustrative; `countsBySeverity` / `countsByKind` **must** equal the returned `findings`):

```json
{
  "path": "src/api",
  "findings": [
    {
      "ruleId": "secret-github-token",
      "message": "Hard-coded GitHub token",
      "filePath": "src/api/client.go",
      "line": 42,
      "severity": "high",
      "kind": "secret",
      "confidence": "high"
    }
  ],
  "countsBySeverity": { "critical": 0, "high": 1, "medium": 0, "low": 0 },
  "countsByKind": { "secret": 1, "code": 0, "dependency": 0 }
}
```

If the store is empty, return empty `findings` and zero counts for the path.

#### 4. `deps_lookup`

Query vulnerability info for explicit package coordinates (uses OSV client + cache; does not require a prior full scan).

```json
{
  "type": "object",
  "required": ["packages"],
  "properties": {
    "packages": {
      "type": "array",
      "minItems": 1,
      "maxItems": 100,
      "items": {
        "type": "object",
        "required": ["ecosystem", "name", "version"],
        "properties": {
          "ecosystem": { "type": "string" },
          "name": { "type": "string" },
          "version": { "type": "string" }
        }
      }
    },
    "refresh": { "type": "boolean", "default": false }
  }
}
```

Result: array of advisories / findings-shaped objects per coordinate, plus `cacheHits`.

#### 5. `get_status` (supporting)

Return server health: version, cwd, config loaded, last scan timestamp, aspect defaults, NFR-friendly readiness.

#### 6. `list_rules` (supporting)

Summarize active secret rule IDs + builtin secure-coding rule IDs (no full regex bodies by default — avoid leaking huge schemas into model context). Optional `includePatterns: false` default.

### Tool annotations (when protocol supports)

Annotations are **static** per registered tool (not dependent on call arguments). Mutating work lives only on `scan`; query tools stay read-only so `readOnlyHint` is honest.

| Tool | readOnlyHint | destructiveHint | idempotentHint |
| ---- | ------------ | --------------- | -------------- |
| `scan` | false | false | false |
| `get_findings` | true | false | true |
| `query_by_path` | true | false | true |
| `deps_lookup` | true | false | true |
| `get_status` | true | false | true |
| `list_rules` | true | false | true |

### Error handling

1. Unknown tool / invalid args → JSON-RPC error.
2. Scan/provider failures → tool result with `isError: true` and message; include retryable hint for network timeouts.
3. Never write non-MCP bytes to stdout.

### Security

1. Tools operate only on `--cwd` filesystem; reject absolute paths that escape cwd (after clean/abs resolve).
2. Do not return full file contents — findings evidence only.
3. Rate-limit: optional max concurrent tool calls = 1 scan at a time (mutex); queue or reject overlapping `scan` with clear error.
4. `deps_lookup` still sends only coordinates to OSV.

### Host integration examples

**Cursor / MCP config (illustrative):**

```json
{
  "mcpServers": {
    "codefence": {
      "command": "codefence",
      "args": ["mcp", "--cwd", "/path/to/repo"]
    }
  }
}
```

**Agent guidance (install templates):** prefer MCP tools when available; fall back to CLI `scan --staged`.

### CLI surface

```bash
codefence mcp
codefence mcp --cwd /repo
codefence mcp --log-level debug
```

### Out of scope (v1)

1. MCP resources/prompts subscriptions beyond tools.
2. General codebase symbol index / repo map.
3. Remote multi-tenant MCP.
4. Authentication for stdio (unnecessary for local subprocess).

## Implementation Plan

1. Hand-rolled stdio JSON-RPC loop in `internal/mcp` (prefer over heavy SDK if binary impact > ~2 MiB).
2. Register tools with JSON Schema; implement handlers calling `internal/scan`.
3. In-memory session store for last findings.
4. Integration tests using a recorded JSON-RPC script (initialize → tools/list → tools/call).
5. Update AI templates ([13-install-ai.md](13-install-ai.md)).

## Testing Strategy

### Unit

1. Path escape rejection.
2. Finding filters for `get_findings` / `query_by_path`.
3. Mutex rejects concurrent scans.

### Integration

1. Full initialize + list + scan on fixture repo.
2. `get_findings` returns prior scan without second git walk when cached.
3. `deps_lookup` against mock OSV.
4. stdout contains only valid MCP messages (fuzz logging to stderr).

### NFR

1. Measure B6 from [02-nfr-size-startup.md](02-nfr-size-startup.md): process start through `initialize` **and** `tools/list` (same metric as [00-product-vision.md](00-product-vision.md)).

## Migration Path

1. Ship MCP alongside CLI in the same binary.
2. Document host config snippets in Go README + AI-ASSISTANTS port.
3. Keep CLI guardrail loop for hosts without MCP.

## Implementation Checklist

- [ ] `codefence mcp` stdio server
- [ ] Tools: `scan`, `get_findings`, `query_by_path`, `deps_lookup`, `get_status`, `list_rules`
- [ ] JSON Schema inputs validated
- [ ] Path confinement to cwd
- [ ] Scan mutex
- [ ] In-memory last-scan store
- [ ] Integration JSON-RPC tests
- [ ] MCP `initialize` + `tools/list` ≤ 80 ms p95 budget (B6) wired in CI
- [ ] Templates mention MCP

## Future Enhancements

1. Streamable HTTP transport for remote agents.
2. MCP resources for last NDJSON report.
3. Progress notifications during long OSV queries.
4. Optional allowlist management tools.

## Open Questions

1. Exact MCP protocol version string to negotiate first — resolve during implementation against target hosts (Cursor/Claude).
2. Empty git file set (no staged/unstaged changes): document fallback to empty findings + warning on stderr (parity with CLI), including when agents omit `staged` / `paths`.

## References

- https://modelcontextprotocol.io/specification/2025-06-18/server/tools
- https://modelcontextprotocol.io/specification/2025-03-26/basic/transports
- [00-product-vision.md](00-product-vision.md)
- [02-nfr-size-startup.md](02-nfr-size-startup.md)
- [04-scan-orchestrator.md](04-scan-orchestrator.md)

---
title: "Codefence Go — Dependency Vulnerability Scanning (OSV)"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-17
issue: "TBD"
scope: "scan|deps"
---

## Summary

Implement the `deps` aspect: when manifests are in scope, extract package coordinates, query OSV (default), cache results under `.codefence/cache/deps/`, and emit `vulnerable-dependency` findings. Match TypeScript behavior from the OSV feature spec and `src/scan/deps/*`.

## Problem Statement

Vulnerable or hallucinated packages can enter projects via AI suggestions. Local full vuln DBs are impractical; OSV batch query is the default intelligence source.

## Proposed Solution

### Behavior

1. Trigger when manifests in scan scope (or `--deps-scope tree` discovery).
2. Extract `(ecosystem, name, version)` coordinates (see [09-deps-extractors.md](09-deps-extractors.md)).
3. Query provider:
   - Default: OSV API (`querybatch`), batch size **100**
   - Enrichment concurrency **8**
   - Retries with short backoff (parity `[0, 300]ms`)
   - Timeout from `--deps-timeout` (default `15s`)
4. Cache by provider + coordinate set; honor `--deps-refresh` and TTL (default `24h`).
5. Map advisories to unified findings with severity, advisory/CVE IDs, fixed version, remediation.
6. Fail aspect when any vuln finding exists.
7. HTTP/2: support `auto|on|off` using Go `http.Client` / HTTP2 transport configuration (document mapping from undici semantics).

### Provider model

| Provider | v1 |
| -------- | -- |
| `osv` | Required, default |
| `custom` | Config surface + clear “not supported” error unless endpoint speaks OSV-compatible API (document choice: OSV-compatible custom URL allowed via `--deps-provider-url` with `osv`) |

### CLI / env

See [03-cli-and-commands.md](03-cli-and-commands.md) and [10-config-and-env.md](10-config-and-env.md).

### Network policy

1. No query when zero coordinates extracted (warn if manifests present but unpinned).
2. On provider failure: fail deps aspect with actionable error (parity — do not silently pass).
3. MCP `deps_lookup` may query a single coordinate without full scan (see MCP spec) but still uses same client/cache.

## Testing Strategy

1. Mock OSV HTTP server for batch/query.
2. Cache hit avoids network.
3. Timeout and retry tests.
4. Severity mapping unit tests.

## Implementation Checklist

- [ ] OSV client with batching + concurrency limits
- [ ] Disk cache with TTL
- [ ] HTTP/2 option behavior documented + tested
- [ ] Findings use stable rule ID and fields
- [ ] Tree vs changed scope wired

## Open Questions (carry from TS)

1. Gradle/Maven BOM resolution — deferred (match TS).
2. `go.sum` extraction — trigger-only until specified.

## References

- [`docs/features/vulnerable-dependency-scanning-osv.md`](../features/vulnerable-dependency-scanning-osv.md)
- [`docs/dependency-support.md`](../dependency-support.md)
- `src/scan/deps/provider.ts`, `httpClient.ts`

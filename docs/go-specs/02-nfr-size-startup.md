---
title: "Codefence Go — NFR: Binary Size and Startup Time"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-18
issue: "TBD"
scope: "nfr|build|cli|mcp"
---

## Summary

Codefence Go must be **small and fast to start** so agent loops, pre-commit hooks, and MCP subprocess launch stay responsive. This spec defines measurable budgets, build flags, dependency policy, and continuous regression gates.

## Problem Statement

Node-based Codefence pays interpreter + module resolution cost on every invocation. A Go port that pulls heavy frameworks (full web stacks, large protobuf stacks, unnecessary AWS SDKs) would erase the benefit. Startup and size are first-class product requirements, not afterthoughts.

## Proposed Solution

### Hard budgets (v1 release gate)

Measured on GitHub Actions `ubuntu-latest`, linux amd64, release binary built with:

```bash
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o codefence ./cmd/codefence
```

| Budget | Metric | Limit |
| ------ | ------ | ----- |
| B1 | Stripped binary size on disk | ≤ **12 MiB** |
| B2 | `codefence version` wall time (cold process, warm disk) | ≤ **30 ms** p95 over 50 runs |
| B3 | `codefence --help` wall time | ≤ **50 ms** p95 |
| B4 | `codefence scan --staged` on empty git repo (no network aspects triggered) | ≤ **150 ms** p95 |
| B5 | RSS after `version` exits (max RSS) | ≤ **40 MiB** |
| B6 | MCP: time from process start through successful `initialize` **and** `tools/list` responses | ≤ **80 ms** p95 |
| B7 | Dependency count (direct `require` in go.mod, non-test) | ≤ **8** packages |

Optional stretch (not blocking v1): UPX or similar compression is **disallowed** by default (AV false positives); prefer linker stripping and dead-code elimination.

### Soft budgets (track, warn in CI)

| Metric | Warn threshold |
| ------ | -------------- |
| Binary size | > 10 MiB |
| Empty staged scan | > 100 ms p95 |
| Direct dependencies | > 5 |

### Build and distribution requirements

1. Default release: `CGO_ENABLED=0`, `-trimpath`, `-ldflags="-s -w"`.
2. Publish artifacts: `codefence_${version}_${os}_${arch}` (+ `.sha256`) for linux/darwin/windows × amd64/arm64.
3. Optional Homebrew / Scoop / apt later; not required for v1.
4. Embed only required assets (builtin secret rules, AI templates). Do not embed example fixtures in the release binary.
5. Version via `ldflags` `-X` (commit, version, build time) without importing large version libraries.

### Dependency allowlist (v1)

Allowed with justification:

| Dependency | Purpose |
| ---------- | ------- |
| `gopkg.in/yaml.v3` (or equivalent small YAML) | Config + Semgrep-style secret rules |
| MCP SDK **or** thin hand-rolled JSON-RPC | Prefer hand-rolled stdio JSON-RPC if SDK exceeds ~2 MiB binary impact |

Disallowed unless a new NFR exception spec is accepted:

1. Full OpenTelemetry / large observability SDKs
2. ORMs, gRPC stacks, Kubernetes clients
3. Embedded browsers / WASM runtimes
4. REPL or TUI frameworks for the default binary

### Startup design requirements

1. **Lazy init:** do not load secret rules, parse full config trees, or open HTTP clients until the invoked command needs them.
2. `version` / `--help` / `mcp` `initialize` + `tools/list` path must avoid git and filesystem walks beyond cwd resolution (tool schemas must be cheap to list; no scan or network work).
3. Compile regexes for builtin rules once per process (important for MCP long-lived mode); CLI one-shot may compile on demand.
4. Prefer `bufio` and bounded readers; enforce lockfile read cap **10 MiB** (parity with TS `MAX_LOCKFILE_BYTES`).
5. OSV HTTP client created once per process; reuse connections in MCP mode.
6. Do not start background goroutine pools until scan starts.

### Benchmark harness

Ship `internal/bench` or `scripts/bench-startup.sh` that:

1. Builds the release binary.
2. Records size bytes.
3. Runs timed loops for `version`, `--help`, empty `scan --staged`, and MCP `initialize` → `tools/list` (same sequence as [00-product-vision.md](00-product-vision.md); do not gate on `initialize` alone).
4. Writes JSON report to CI artifacts.
5. Fails the job if hard budgets are exceeded.

### Agent-facing implications

1. Document that **MCP mode** is preferred for multi-query agent sessions (amortizes process start).
2. CLI remains the default for hooks/CI where one-shot is fine given B3/B4.
3. AI install templates should mention `codefence mcp` when the host supports MCP servers.

## Testing Strategy

1. CI job `nfr-startup` on every PR that touches `go.mod`, `cmd/`, or build scripts.
2. Size budget failure blocks merge to `main`.
3. Microbenchmarks for secret regex set and entropy on a fixed fixture corpus (`go test -bench`).

## Implementation Checklist

- [ ] Release build flags documented in README
- [ ] Bench script + CI gate for B1–B7
- [ ] Lazy-init verified for help/version paths
- [ ] Dependency allowlist enforced in CODEOWNERS / PR template note
- [ ] MCP `initialize` + `tools/list` budget (B6) measured

## Future Enhancements

1. Split `codefence` vs `codefence-mcp` binaries only if size demands it (prefer single binary first).
2. Profile-guided optimization if budgets slip.

## References

- TS note on startup vs heavy deps: `docs/features/implemented/semgrep-compatible-secret-engine.md` Additional Notes
- [01-architecture.md](01-architecture.md)
- [14-mcp-server.md](14-mcp-server.md)

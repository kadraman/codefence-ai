---
title: "Codefence Go — Testing and Acceptance"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-17
issue: "TBD"
scope: "testing"
---

## Summary

Define the test pyramid and release acceptance gates for Codefence Go: unit tests, fixture parity with TypeScript examples, CLI integration, MCP JSON-RPC scripts, and NFR budgets.

## Problem Statement

Spec-driven development fails without executable acceptance criteria. Cross-language parity requires shared fixtures and explicit gates.

## Proposed Solution

### Test layers

| Layer | Location | Covers |
| ----- | -------- | ------ |
| Unit | `*_test.go` beside packages | parsers, rules, entropy, aspect resolve, config merge |
| Fixture / golden | `testdata/**` | secrets, deps locks, NDJSON goldens |
| CLI integration | `tests/cli` or `cmd/codefence` test harness | argv, exit codes, streams |
| MCP integration | `internal/mcp` scripted RPC | initialize, tools/list, tools/call |
| NFR | `scripts/bench-startup.sh` | size + latency budgets |

### Required validation commands (Go repo)

```bash
go test ./...
go test -race ./...          # CI required on linux
go vet ./...
./scripts/bench-startup.sh   # fails on budget breach
go run ./cmd/codefence scan --staged   # dogfood when in a git repo
```

### Parity with TypeScript fixtures

1. Copy (or git-subtree) relevant files from this repo’s `examples/` and secret fixtures into Go `testdata/`.
2. Maintain a manifest `testdata/PARITY.md` listing source paths from the TS repo.
3. When TS fixtures change, update Go goldens via an explicit PR — do not silently drift.

### Acceptance for “feature complete”

A feature spec may move to `implemented` only when:

1. Behavior checklist is fully ticked.
2. Unit + integration tests listed in that spec pass in CI.
3. No NFR hard-budget regression introduced by the feature (or exception spec filed).
4. User docs updated in the Go repo.

### Definition of done for v1 product

1. Specs 03–14 marked implemented (or explicitly deferred with issue links).
2. Hard budgets B1–B7 green on CI.
3. MCP tools listed in [14-mcp-server.md](14-mcp-server.md) all tested.
4. Ecosystem extractor matrix complete per [09-deps-extractors.md](09-deps-extractors.md).

## Implementation Checklist

- [ ] CI workflow with test, vet, race, NFR
- [ ] testdata parity manifest
- [ ] MCP scripted tests
- [ ] CONTRIBUTING test instructions

## References

- TS `tests/**`, `examples/**`
- [02-nfr-size-startup.md](02-nfr-size-startup.md)
- [14-mcp-server.md](14-mcp-server.md)

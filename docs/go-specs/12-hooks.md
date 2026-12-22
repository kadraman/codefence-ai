---
title: "Codefence Go — Hooks and Background Scanning"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-17
issue: "TBD"
scope: "hooks"
---

## Summary

Provide Git pre-commit and IDE background scanning flows equivalent to TypeScript Codefence, adapted to a Go binary (no Node `.cjs` requirement). Cache findings under `.codefence/cache/code/` with debounce behavior documented in [`docs/HOOKS.md`](../HOOKS.md).

## Problem Statement

Hooks must block bad commits and warm caches without depending on Node once the Go binary is the distribution channel.

## Proposed Solution

### Commands

| Command | Role |
| ------- | ---- |
| `codefence pre-commit` | Run `scan --staged`; exit non-zero blocks commit |
| `codefence background-scan` | Accept file path via flag, stdin JSON, or env; debounce; spawn worker |
| `codefence scan-worker` | Perform scan and write code cache |
| `codefence install-hooks` | Install Git hook + optional Cursor/Kiro hooks.json |

### Install artifacts (Go adaptation)

| Path | Purpose |
| ---- | ------- |
| `.git/hooks/pre-commit` | Portable script invoking `codefence pre-commit` (PATH lookup) |
| `.cursor/hooks.json` | `afterFileEdit` → `codefence background-scan` (create if missing; never overwrite) |
| `.kiro/hooks.json` | Same |

**Deliberate change from TS:** hooks call the Go binary directly instead of `node …/*.cjs`. Document PATH requirements (binary on PATH or absolute path config).

### Debounce behavior (parity)

1. First save of a file: scan immediately.
2. Further saves within debounce window (default **2s**): reset timer; one follow-up after edits stop.
3. Do not re-queue the same target immediately after a scan just ran.
4. Persist debounce state in `.codefence/debounce.json`.

### Cache

1. Worker writes per-file findings to `.codefence/cache/code/`.
2. Pre-commit may report cache hit rate; full staged scan still runs in v1 (parity with current TS behavior unless a future spec changes it).

### CLI examples

```bash
codefence install-hooks --dry-run
codefence background-scan --file src/main.go
echo '{"file_path":"src/main.go"}' | codefence background-scan
codefence pre-commit
```

## Testing Strategy

1. Temp git repo: failing scan blocks simulated pre-commit exit code.
2. Debounce unit tests with fake clock.
3. install-hooks dry-run does not write; real run is idempotent for hooks.json.

## Implementation Checklist

- [ ] pre-commit / background-scan / scan-worker parity
- [ ] Go-oriented hook scripts
- [ ] Debounce + cache paths stable
- [ ] Docs port of HOOKS.md

## References

- [`docs/HOOKS.md`](../HOOKS.md)
- `src/hooks/*`, `hooks/**`

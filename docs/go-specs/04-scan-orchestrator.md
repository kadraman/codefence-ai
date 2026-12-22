---
title: "Codefence Go — Scan Orchestrator"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-18
issue: "TBD"
scope: "scan"
---

## Summary

Implement a scan orchestrator that builds a `ScanContext`, resolves aspects (`code`, `deps`), runs them, aggregates exit codes, and emits status messages. Behavior must match TypeScript `src/scan/runner.ts` and related helpers.

## Problem Statement

Without a single orchestrator, CLI and MCP would diverge on file scoping, aspect auto-enable, and exit semantics — breaking agent guardrails that assume `codefence scan --staged` meaning.

## Proposed Solution

### Behavior

1. Resolve working directory (`cwd`).
2. Build file list:
   - If `--paths` provided: expand directories to files; set `explicitPaths=true` (bypass demo ignore lists).
   - Else: git changed files (`--staged` → staged; otherwise unstaged/working tree changes per TS `git.ts`).
3. Apply `git_ignored_prefixes` from config for git-based scans (not for explicit `--paths`).
4. If `--deps-scope tree`: discover all manifests under repo or `--paths` roots (skip `node_modules`, `.git`, vendor-like heavy dirs — parity with `discoverManifests.ts`).
5. Resolve aspects (parity with TS `resolveAspects` / `applyManifestTriggeredDeps`):
   - Start from `--only` or env/config/`defaultAspects` (default `[code]`).
   - Apply `--skip` (filter selected aspects out of the list).
   - **Auto-add `deps`** when dependency manifests are in scope (or `--deps-scope tree`), **unless**:
     - the user specified `--only`, **or**
     - the user specified `--skip deps`.
   - Auto-add runs **after** the `--skip` filter. Implementations **must** re-check `--skip deps` in this step; otherwise `deps` is re-added after the user explicitly skipped it. Skipping other aspects alone (e.g. `--skip code`) does **not** suppress auto-inclusion.
6. Run aspects **sequentially** in registry order (`code` then `deps` when both present).
7. Aggregate: any aspect `failed` → process exit `1`.
8. Support quiet/verbose/format controls when printing.

### Types (conceptual)

```go
type AspectID string // "code" | "deps"

type ScanContext struct {
    CWD              string
    Files            []string
    Staged           bool
    ExplicitPaths    bool
    DepsManifestPaths []string // nil unless tree scope
    Options          ScanOptions
}

type AspectOutcome struct {
    Aspect   AspectID
    Status   string // ok | skipped | failed
    ExitCode int
    Message  string
}
```

### CLI surface

Orchestrator is invoked by `codefence scan`, `pre-commit`, hooks workers, and MCP `scan` tool — same `RunScan(ctx, opts)` API.

### Examples

```bash
# code only on staged files
codefence scan --staged --skip deps

# force deps tree discovery
codefence scan --only deps --deps-scope tree
```

## Implementation Plan

### Areas

- `internal/scan` — runner, types, aspect registry
- `internal/git` — changed files
- `internal/scan/deps` — manifest discovery for tree scope

### Step-by-step

1. Port `ScanOptions` / context construction.
2. Port aspect resolution including auto-deps (must honor `--skip deps` so auto-add cannot re-include a skipped aspect).
3. Register `code` and `deps` aspects.
4. Expose `RunScan` for CLI/MCP.
5. Status logging parity (`writeScanStatus` / `writeScanLog` semantics).

### Backward Compatibility

Parity with TS. Document any git porcelain differences if Go uses different git invocations — prefer calling `git` CLI for fidelity.

## Testing Strategy

1. Unit tests for aspect resolution matrix (`only`, `skip deps` vs `skip code`, manifest present/absent, tree scope). Assert `--skip deps` never yields `deps` after auto-add.
2. Temp git repos for staged/unstaged selection.
3. Tree discovery skips `node_modules`.

## Implementation Checklist

- [ ] Context build matches TS scoping rules
- [ ] Aspect auto-deps behavior covered by tests (including `--skip deps` suppresses re-add; `--skip code` does not)
- [ ] Shared `RunScan` used by CLI and MCP
- [ ] Exit code aggregation correct

## References

- `src/scan/runner.ts`, `src/scan/types.ts`, `src/git.ts`, `src/manifests.ts`
- [08-deps-scanning.md](08-deps-scanning.md)
- [06-secure-coding-rules.md](06-secure-coding-rules.md)

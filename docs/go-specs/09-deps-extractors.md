---
title: "Codefence Go — Multi-Ecosystem Dependency Extractors"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-17
issue: "TBD"
scope: "scan|deps"
---

## Summary

Port manifest triggers and version extraction for all ecosystems shipped in TypeScript Codefence. Prefer lockfiles over ranged manifests using the same merge precedence rules. Enforce a **10 MiB** lockfile read cap with warning.

## Problem Statement

OSV queries need exact versions. Extractors must be faithful to TS to avoid false negatives/positives vs the npm package users already trust.

## Proposed Solution

### Trigger vs extraction

Match [`docs/dependency-support.md`](../dependency-support.md):

1. **Trigger** — file change / tree discovery can enable `deps`.
2. **Extraction** — produce coordinates for OSV.

### Ecosystem matrix (v1 required)

| Ecosystem | OSV ecosystem | Manifests (extract) | Notes |
| --------- | ------------- | ------------------- | ----- |
| Node.js | `npm` | `package.json` (exact pins), `package-lock.json` v2/v3, `yarn.lock` Classic, `pnpm-lock.yaml` | Lock prefer: pnpm → npm → yarn; Yarn Berry warn/empty |
| Python | `PyPI` | `requirements.txt`, `Pipfile`, `pyproject.toml`, `Pipfile.lock`, `poetry.lock`, `uv.lock` | Prefer Pipfile.lock over Pipfile; uv → poetry → pyproject |
| Go | `Go` | `go.mod` | `go.sum` trigger-only |
| Rust | `crates.io` | `Cargo.toml`, `Cargo.lock` | Lock wins |
| Ruby | `RubyGems` | `Gemfile`, `Gemfile.lock` | Lock wins |
| PHP | `Packagist` | `composer.json`, `composer.lock` | Lock wins |
| JVM | `Maven` | `pom.xml`, `build.gradle`, `build.gradle.kts` | No BOM resolution in v1 |
| .NET | `NuGet` | `*.csproj`, `packages.config`, `*.sln`→csproj, `packages.lock.json` | Lock preferred |
| Swift | `SwiftURL` | `Package.swift`, `Package.resolved` | Exact pins; lock preferred |

### Shared rules

1. Skip version ranges unless a lockfile in scope supplies resolved versions.
2. Warn when only ranged manifest is in scope but lockfile exists on disk.
3. `MAX_LOCKFILE_BYTES = 10 MiB`.
4. Basename/dispatch table equivalent to `BASENAME_EXTRACTORS` / extension matchers.

### Implementation notes for Go

1. Prefer pure Go parsers; for TOML use a small TOML library only if stdlib insufficient — count against dependency budget.
2. YAML lockfiles (pnpm, etc.) share the YAML dependency with config/secrets if possible.
3. Keep extractors in separate files for reviewability (`internal/scan/deps/extract/...`).

## Testing Strategy

1. Port fixtures from `examples/deps/**` and `tests/fixtures/locks/**`.
2. Table tests per extractor: exact pins, ranges skipped, lock preference, size cap.
3. Golden coordinate lists committed as JSON.

## Implementation Checklist

- [ ] All ecosystems in matrix extract correctly
- [ ] Merge precedence tests per ecosystem
- [ ] Size cap warnings
- [ ] Discovery skip dirs parity

## References

- [`docs/features/implemented/multi-ecosystem-manifest-extraction.md`](../features/implemented/multi-ecosystem-manifest-extraction.md)
- [`docs/features/implemented/lockfile-aware-dependency-extraction.md`](../features/implemented/lockfile-aware-dependency-extraction.md)
- `src/scan/deps/extract/*`, `src/manifests.ts`

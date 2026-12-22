---
title: "Codefence Go — Secure-Coding Rules"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-17
issue: "TBD"
scope: "scan|rules"
---

## Summary

Port the built-in secure-coding line rules that run as part of the `code` aspect alongside the secret engine. Initial rule set matches TypeScript `src/rules/index.ts`.

## Problem Statement

AI assistants may introduce `eval`, `shell: true`, or `http://` endpoints. These lightweight checks catch common insecure patterns without a full SAST engine.

## Proposed Solution

### Behavior

1. For each scannable file in the `code` aspect, scan line-by-line (and optional sliding window when a rule defines `windowSize` / windowed test).
2. Emit `Finding` with `kind: code`.
3. Any finding fails the `code` aspect (exit 1).

### Built-in rules (v1 parity)

| ID | Severity | Detection | Message intent |
| -- | -------- | --------- | -------------- |
| `no-eval` | high | `\beval\s*\(` or `\bnew\s+Function\s*\(` | Avoid eval/new Function |
| `no-shell-true` | medium | `shell\s*:\s*true` | Avoid shell-enabled child_process |
| `no-insecure-http` | medium | `http://` not followed by localhost/127.0.0.1 | Prefer HTTPS |

### File filtering

Reuse TS scannable extensions / ignore logic from `scanner.ts` and `ignorePaths.ts` (source and config-like files; skip binaries and known heavy dirs).

### CLI surface

No dedicated flags; controlled via `--only code` / `--skip code` and path scoping.

### Extensibility (v1)

Rules may be hardcoded in Go (compiled regex) for speed. YAML-defined secure-coding rules are **out of scope** for v1 (secrets already use YAML).

## Testing Strategy

1. Unit tests per rule with positive/negative lines.
2. Fixture files under `testdata/code/`.

## Implementation Checklist

- [ ] Three rules with identical IDs and severities
- [ ] Wired into `code` aspect before/with secrets
- [ ] Windowed-rule API reserved if needed for future rules

## References

- `src/rules/index.ts`, `src/scanner.ts`
- [07-secret-engine.md](07-secret-engine.md)

---
title: "Codefence Go — AI Assistant Install"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-17
issue: "TBD"
scope: "install|docs"
---

## Summary

Port `codefence install` to merge non-destructive AI guardrail instructions for Cursor, Claude Code, and GitHub Copilot, and update templates to mention the Go binary and MCP server where appropriate.

## Problem Statement

Assistants must automatically run local scans. Overwriting user instructions is unacceptable; marker-based merge is required.

## Proposed Solution

### Behavior (parity)

| Target | If missing | If exists |
| ------ | ---------- | --------- |
| `AGENTS.md` | Create with guardrails section | Update only between `<!-- codefence-guardrails:start -->` and `<!-- codefence-guardrails:end -->` |
| `.claude/CLAUDE.md` | Same | Same |
| `.github/copilot-instructions.md` | Same | Same |
| `.cursor/rules/codefence-guardrails.mdc` | Write rule file | Update only this file |
| `.gitignore` | Add `.codefence/` | Append if missing |

Support `--dry-run`.

### Template content updates (Go-specific)

Guardrail text should instruct agents to:

1. Prefer `codefence scan --staged` until exit 0 (unchanged loop).
2. When MCP is configured, prefer MCP tools (`scan`, `get_findings`, …) over shelling out repeatedly.
3. Not tell users to run scans unless the binary is missing.

Keep marker names stable so TS-installed repos can be re-installed by Go without duplication.

### Embed

Ship templates via `go:embed` from `templates/ai/*` (ported from this repo).

## Testing Strategy

1. Merge tests: existing user content outside markers preserved.
2. Idempotent double install.
3. dry-run writes nothing.

## Implementation Checklist

- [ ] Marker merge parity
- [ ] Templates updated for Go + MCP
- [ ] `.gitignore` handling
- [ ] Docs port of AI-ASSISTANTS.md

## References

- [`docs/AI-ASSISTANTS.md`](../AI-ASSISTANTS.md)
- `src/install/assistantRules.ts`, `templates/ai/*`

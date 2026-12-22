---
title: "Codefence Go — CLI and Commands"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-17
issue: "TBD"
scope: "cli"
---

## Summary

Provide a `codefence` CLI with command and flag parity to the TypeScript product, plus a new `mcp` command for the agent server. Parsing may use a minimal hand-rolled argv parser (preferred for size) or a small stdlib-friendly library — not a heavy CLI framework.

## Problem Statement

Agents, hooks, and docs already document TypeScript commands (`scan`, `pre-commit`, `background-scan`, `scan-worker`, `install`, `install-hooks`). Go must accept the same invocations so templates and muscle memory transfer.

## Proposed Solution

### Commands

| Command | Behavior | TS reference |
| ------- | -------- | ------------ |
| `scan` | Run guardrail aspects | `src/cli.ts`, `parseOptions.ts` |
| `pre-commit` | Equivalent to `scan --staged` for Git hook | `hooks/preCommit.ts` |
| `background-scan` | Debounced IDE on-save queue | `hooks/backgroundScanner.ts` |
| `scan-worker` | Internal detached worker | `hooks/scanWorker.ts` |
| `install` | Merge AI guardrail files (`--dry-run`) | `install/assistantRules.ts` |
| `install-hooks` | Install Git + IDE hooks (`--dry-run`) | `hooks/installHooks.ts` |
| `mcp` | **New:** MCP stdio server | [14-mcp-server.md](14-mcp-server.md) |
| `version` | Print version/commit | Go addition |
| `check-deps` | Removed; print redirect to `scan` (parity) | TS removed command |

Global:

- `-h` / `--help` on root and subcommands
- Unknown command → usage + non-zero exit

### `scan` flags (parity)

```
--staged
--paths <files...>
--only <aspects>          # comma-separated: code,deps
--skip <aspects>
--format <table|json>
--quiet
--verbose
--deps-provider <osv|custom>
--deps-provider-url <url>
--deps-refresh
--deps-cache-ttl <dur>
--deps-timeout <dur>
--deps-http2 <auto|on|off>
--deps-scope <changed|tree>
--secret-rules <path...>
--secret-default-rules <on|off>
--secret-default-rules-version <v>
--secret-rules-update-url <url>
--secret-rules-refresh
--secret-rules-cache-ttl <dur>
--secret-entropy-threshold <n>
--secret-min-length <n>
--secret-min-confidence <low|medium|high>
```

Duration parsing: accept forms like `24h`, `30m`, `15s` (parity with TS `parseDurationMs`).

### `mcp` flags

```
--cwd <path>              # default: process cwd
--transport stdio         # v1 only stdio; reject others with clear error
--log-level <error|warn|info|debug>   # stderr only
```

### Precedence

**CLI flags > `CODEFENCE_*` env > `codefence-config.yml` > builtins**

Document identically to TS README / example config.

### Help text

Help must list aspects, ignored path prefixes note, and env var mirror list (parity with `printScanHelp`).

### Examples

```bash
codefence scan --staged
codefence scan --staged --only deps
codefence scan --only deps --deps-scope tree
codefence scan --paths src/app.go --secret-rules .codefence/rules
codefence mcp
codefence install --dry-run
codefence install-hooks
```

## Implementation Plan

1. Implement command dispatch in `cmd/codefence` + `internal/cli`.
2. Port flag parsing semantics from `parseOptions.ts` (including `--flag=value` and multi `--paths`).
3. Wire each command to library packages.
4. Golden-test help output for stability (allow version line drift).

## Testing Strategy

1. Table-driven parse tests for every flag and error path.
2. Integration: `scan --help` exit 0; unknown flag exit 2.
3. Parity fixtures comparing NDJSON from Go vs committed goldens from TS examples.

## Implementation Checklist

- [ ] All TS commands supported
- [ ] `mcp` command added
- [ ] Flag/env/config precedence matches
- [ ] Help text complete
- [ ] Parse tests cover happy + error paths

## References

- `src/cli.ts`, `src/scan/parseOptions.ts`
- [10-config-and-env.md](10-config-and-env.md)
- [14-mcp-server.md](14-mcp-server.md)

---
title: "Codefence Go — Finding Model and Severity"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-18
issue: "TBD"
scope: "scan|output"
---

## Summary

Define a unified `Finding` schema shared by secure-coding, secrets, and dependency aspects, including severity and confidence enums used by the library API, table rendering, and MCP tools. CLI `--format json` NDJSON uses a separate **wire projection** documented in [11-output-formats.md](11-output-formats.md).

## Problem Statement

Agents and CI parsers depend on stable field names. Divergent Go structs would break `--format json` consumers and MCP clients.

## Proposed Solution

### Finding schema (parity with `src/types.ts`)

| Field | Type | Required | Notes |
| ----- | ---- | -------- | ----- |
| `ruleId` | string | yes | Stable IDs (`no-eval`, `secret-github-token`, `vulnerable-dependency`, …) |
| `message` | string | yes | Human-readable |
| `filePath` | string | yes | Repo-relative when possible |
| `line` | int | yes | 1-based |
| `severity` | enum | yes | `critical` \| `high` \| `medium` \| `low` |
| `confidence` | enum | no | `low` \| `medium` \| `high` (secrets) |
| `evidence` | string | no | Redacted/truncated snippet |
| `remediation` | string | no | Guidance |
| `kind` | enum | no | `code` \| `secret` \| `dependency` |
| `detectionMethod` | enum | no | `rule` \| `entropy` \| `rule+entropy` |
| `packageName` | string | no | deps |
| `packageVersion` | string | no | deps |
| `advisoryId` | string | no | deps |
| `cveId` | string | no | deps |
| `fixedVersion` | string | no | deps |

### Severity mapping (secrets YAML)

| Rule YAML / Semgrep | Unified |
| ------------------- | ------- |
| `critical` / `high` / `medium` / `low` | as-is |
| `ERROR` | `critical` |
| `WARNING` | `medium` |
| `INFO` | `low` |

Entropy-only (no rule match), relative to threshold `T`:

| Condition | Severity |
| --------- | -------- |
| entropy ≥ T + 1.0 | `critical` |
| entropy ≥ T + 0.6 | `high` |
| else | `medium` |

### Deps finding rule ID

Constant: `vulnerable-dependency` (parity with `DEPS_FINDING_RULE_ID`).

### Serialization surfaces

| Surface | Field names | Spec |
| ------- | ----------- | ---- |
| Internal `Finding` / Go JSON tags for MCP | CamelCase as in the table above (`filePath`, `packageName`, `fixedVersion`, `cveId`, …) | this doc |
| CLI `--format json` NDJSON | TS wire keys (`filename`, `location`, `package`, `version`, `fixed`, `cve`, …) | [11-output-formats.md](11-output-formats.md) |

Do **not** treat this Finding schema as the CLI NDJSON contract. Renaming wire keys requires a versioned migration in [11](11-output-formats.md) (see product-vision NDJSON stability non-goal).

## Implementation Checklist

- [ ] Exported `findings.Finding` with JSON tags matching this schema (MCP / library)
- [ ] Severity helpers shared by secret + deps
- [ ] Golden **CLI** NDJSON fixtures use the wire shape in [11-output-formats.md](11-output-formats.md), not these Finding names

## References

- `src/types.ts`, `src/severity.ts`
- [11-output-formats.md](11-output-formats.md)
- Secret severity table in TS feature spec

---
title: "Codefence Go — Output Formats"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-18
issue: "TBD"
scope: "scan|output"
---

## Summary

Support `table` and `json` (NDJSON) output formats with quiet/verbose controls matching TypeScript `src/scan/output.ts`. CLI `--format json` must preserve the **existing NDJSON wire shape** emitted by TS `printJson` (not the internal Finding field names).

## Problem Statement

Humans need readable tables in terminals; agents and CI need machine-parseable streams. Mixing progress onto stdout breaks JSON consumers. The internal Finding model ([05-finding-model.md](05-finding-model.md)) uses names like `filePath` / `packageName`, but TS NDJSON already ships different keys (`filename` / `package`, …). Treating the Finding schema as the CLI JSON contract would silently break parsers that claim CLI parity.

## Proposed Solution

### Formats

| Format | Findings destination | Progress / aspect status | Supplemental detail |
| ------ | -------------------- | ------------------------ | ------------------- |
| `table` (default) | **stderr** colored tables | **stdout** | **stderr** |
| `json` | **NDJSON** on **stdout** (one object/line) | **stderr** when not quiet | **stderr** |

Quiet defaults on for `--format json` unless `--verbose`. Key **order** need not match TS; key **names and value shapes** must.

### Compatibility decision (v1)

| Surface | Schema | Rationale |
| ------- | ------ | --------- |
| CLI `--format json` (NDJSON) | **TS wire shape** below (parity with `printJson`) | Existing agent/CI consumers; [00-product-vision.md](00-product-vision.md) forbids breaking NDJSON names without a migration |
| Internal `Finding` / library API | [05-finding-model.md](05-finding-model.md) (`filePath`, `packageName`, …) | Matches `src/types.ts` |
| MCP tool results | Finding schema ([05](05-finding-model.md)) | New surface; no TS NDJSON consumers |

**Do not** emit Finding camelCase names on CLI stdout in v1. A later rename to Finding-shaped NDJSON requires an explicit versioned migration (e.g. `--format json-v2` or a `schemaVersion` field) before it becomes the default.

### NDJSON finding object (CLI wire contract)

Parity with TS `printJson` in `src/scan/output.ts`. One JSON object per finding line:

| Wire field | Type | Notes / Finding source |
| ---------- | ---- | ---------------------- |
| `category` | string | **Exact values only:** `"code"` (secure-coding **and** secret findings from the `code` aspect) or `"dependency"` (deps aspect). Do **not** emit `"deps"` or `"secret"` as `category`. |
| `severity` | string | Finding `severity` |
| `package` | string \| null | Finding `packageName` |
| `version` | string \| null | Finding `packageVersion` |
| `fixed` | string \| null | `">= " + fixedVersion` when set; else `null` (not raw `fixedVersion`) |
| `cve` | string \| null | Finding `cveId` |
| `filename` | string | Repo-relative path from Finding `filePath` |
| `location` | object \| null | `{ "line": <int> }` when `line > 0`; else `null` (not a bare `line` int) |
| `ruleId` | string | Finding `ruleId` |
| `advisoryId` | string \| null | Finding `advisoryId` |
| `message` | string | Finding `message` |
| `confidence` | string \| null | Finding `confidence` |
| `evidence` | string \| null | Finding `evidence` |
| `remediation` | string \| null | Finding `remediation` |
| `kind` | string \| null | Finding `kind` — use this for secret vs dependency vs code classification (`"secret"` \| `"dependency"` \| `"code"`); not `category` |
| `detectionMethod` | string \| null | Finding `detectionMethod` |

**Not emitted on the wire:** `filePath`, `line`, `packageName`, `packageVersion`, `fixedVersion`, `cveId`.

`category` mirrors TS `UnifiedCategory` (`aspectId === "code" ? "code" : "dependency"`). Secret findings share `category: "code"` with secure-coding findings; consumers that need the distinction must read `kind`.

### NDJSON warning object

Parity with TS `printJsonWarnings`:

| Wire field | Type | Notes |
| ---------- | ---- | ----- |
| `category` | string | Always `"warning"` |
| `aspect` | string | `"code"` \| `"deps"` |
| `code` | string | Warning code |
| `message` | string | |
| `filename` | string | Repo-relative manifest path |
| `remediation` | string | |

### Table aggregation

Dependency findings may aggregate per `package@version` rows (parity with TS deps table aggregation). Table column labels remain human-facing (`Filename`, `Line`, `Package`, …) and are independent of the NDJSON wire keys.

### Quiet / verbose

| Mode | Behavior |
| ---- | -------- |
| `--format json` | quiet progress unless `--verbose` |
| `--quiet` | suppress human progress |
| `--verbose` | force progress on stderr |

### MCP

MCP tools do **not** use table mode or CLI NDJSON projection; they return Finding-shaped JSON in tool results ([05-finding-model.md](05-finding-model.md)).

## Testing Strategy

1. Golden NDJSON for a fixed fixture scan — assert **wire** keys (`filename`, `location`, `package`, `version`, `fixed`, `cve`), not Finding names.
2. Assert no progress lines on stdout in JSON mode.
3. Quiet/verbose matrix.
4. Mapping unit test: Finding → wire object matches TS `printJson` for code and deps findings (including `fixed` formatting and `location` object). Assert secret findings emit `category: "code"` with `kind: "secret"` (never `category: "secret"` or `"deps"`).

## Implementation Checklist

- [ ] Stream destinations match TS
- [ ] CLI NDJSON field parity with `printJson` (compatibility shape)
- [ ] Explicit Finding → wire mapper (no accidental Finding JSON tags on stdout)
- [ ] Color tables degrade when not a TTY

## Future Enhancements

1. Optional Finding-shaped CLI JSON only behind a versioned format flag / `schemaVersion`, with a documented migration — not the v1 default.

## References

- `src/scan/output.ts` (`printJson`, `printJsonWarnings`)
- [05-finding-model.md](05-finding-model.md)
- [00-product-vision.md](00-product-vision.md) (NDJSON stability non-goal)

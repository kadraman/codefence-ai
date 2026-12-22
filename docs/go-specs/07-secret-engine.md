---
title: "Codefence Go — Semgrep-Compatible Secret Engine"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-17
issue: "TBD"
scope: "scan|rules"
---

## Summary

Port the Semgrep-compatible secret engine: builtin YAML rules (`go:embed`), optional local/remote YAML packs, Shannon entropy heuristics, finding merge/dedup, confidence filtering, and TTL disk cache under `.codefence/cache/secret-rules/`.

## Problem Statement

Secrets leak via AI context and commits. The TS engine already provides portable YAML rules + entropy; Go must match detection quality while improving throughput and startup (lazy rule load).

## Proposed Solution

### Behavior

1. Load rules: builtin (default on) + `--secret-rules` paths + optional remote bundle.
2. Pattern match Semgrep-subset fields: `pattern-regex`, `pattern`, `patterns`, `pattern-either` (parity with `yamlRuleParser.ts` supported subset).
3. Run entropy analysis on assignment-like candidates with threshold, min length, confidence filter.
4. Merge/deduplicate rule vs entropy findings (`rule+entropy` when correlated).
5. Skip lockfile-noise keys and path-only registry URLs (parity with TS lockfile entropy mitigations).
6. Remote fetch: checksum metadata, TTL, `--secret-rules-refresh`.

### Builtin pack

Embed content equivalent to [`rules/secret/builtin.yml`](../../rules/secret/builtin.yml). Preserve rule IDs:

- `secret-github-token`
- `secret-gitlab-token`
- `secret-stripe-key`
- `secret-bearer-token`
- `secret-private-key`
- `secret-password-assignment`
- `secret-uri-credentials`
- `no-hardcoded-secret` (and any others present in the YAML)

Version metadata: keep pack version string in YAML comment / embed meta.

### CLI / env

Full flag list in [03-cli-and-commands.md](03-cli-and-commands.md). Defaults:

| Option | Default |
| ------ | ------- |
| default rules | on |
| entropy threshold | `4.2` |
| min length | `12` |
| min confidence | `low` |
| remote cache TTL | `24h` |

### Performance requirements

1. Compile all active regexes once per process.
2. MCP mode: keep compiled rule set in memory across tool calls.
3. CLI: lazy-load only when `code` aspect runs.
4. Do not parse remote YAML on every file — load once per scan.

### Security considerations

1. Remote rules require integrity check before activation.
2. Evidence strings must not write full secrets to logs beyond existing TS behavior (truncate as TS does).
3. False-positive controls: confidence filter, min length, threshold.

## Testing Strategy

Port scenarios from TS tests:

1. Builtin fixtures under `examples/secrets` / `testdata/secrets`
2. Entropy lockfile skip cases
3. Merge/dedup cases
4. Cache TTL / refresh
5. YAML parse errors are actionable

## Implementation Checklist

- [ ] YAML subset parser parity documented with supported fields list
- [ ] Builtin embed + version
- [ ] Entropy + merge
- [ ] Remote cache
- [ ] Flags/env/config wired
- [ ] Fixture tests green

## References

- [`docs/features/implemented/semgrep-compatible-secret-engine.md`](../features/implemented/semgrep-compatible-secret-engine.md)
- `src/scan/secret/*`, `rules/secret/builtin.yml`

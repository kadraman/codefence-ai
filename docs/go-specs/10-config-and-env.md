---
title: "Codefence Go — Config and Environment"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-17
issue: "TBD"
scope: "cli|config"
---

## Summary

Load repository defaults from `codefence-config.yml` (version 1 schema), merge with `CODEFENCE_*` environment variables and CLI flags. Schema matches [`examples/codefence-config.yml.example`](../../examples/codefence-config.yml.example).

## Problem Statement

Teams need repo-level defaults without wrapping every CLI flag. Agents also set env vars in CI. Precedence bugs cause “works on my machine” scan drift.

## Proposed Solution

### Precedence

1. CLI flags  
2. Environment variables  
3. `codefence-config.yml` at repo root (walk upward optional: **v1 decision = cwd only**, match TS `loadRepoScanDefaults`)  
4. Built-in defaults  

### Schema (`version: 1`)

```yaml
version: 1
scan:
  aspects: [code]
  format: table          # table | json
  quiet: false
  verbose: false
paths:
  git_ignored_prefixes: []
deps:
  provider: osv
  provider_url: null
  refresh: false
  cache_ttl: 24h
  timeout: 15s
  http2: auto
  scope: changed
secret:
  rules: []
  default_rules: on
  default_rules_version: null
  rules_update_url: null
  rules_refresh: false
  rules_cache_ttl: 24h
  entropy_threshold: 4.2
  min_length: 12
  min_confidence: low
```

### Environment variables

Mirror TS names:

- `CODEFENCE_ASPECTS`, `CODEFENCE_ONLY`, `CODEFENCE_SKIP`
- `CODEFENCE_FORMAT`, `CODEFENCE_QUIET`, `CODEFENCE_VERBOSE`
- `CODEFENCE_GIT_IGNORED_PREFIXES`
- `CODEFENCE_DEPS_*`, `CODEFENCE_SECRET_*`

Boolean env parsing: truthy `1|true|on|yes` (case-insensitive).

### Local state dirs (not config schema)

| Path | Purpose |
| ---- | ------- |
| `.codefence/cache/code/` | Background code findings cache |
| `.codefence/cache/deps/` | OSV result cache |
| `.codefence/cache/secret-rules/` | Remote rule bundles |
| `.codefence/debounce.json` | Background scan debounce |

`install` should ensure `.codefence/` is gitignored.

## Testing Strategy

1. Merge matrix tests (flag beats env beats file).
2. Invalid YAML → clear error exit 2.
3. Example file loads without error.

## Implementation Checklist

- [ ] Schema parity with example file
- [ ] Env mirror complete
- [ ] Documented in Go README

## References

- `src/scan/repoConfig.ts`, `examples/codefence-config.yml.example`

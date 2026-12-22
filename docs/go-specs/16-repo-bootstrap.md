---
title: "Codefence Go — New Repository Bootstrap"
status: proposed
owners: ["@kadraman"]
created: 2026-09-17
updated: 2026-09-17
issue: "TBD"
scope: "process|docs"
---

## Summary

Bootstrap a **new Go repository** using this specification pack. Do not convert the TypeScript repo in place. Move or copy `docs/go-specs/` into the Go repo as living SDD specs.

## Problem Statement

Mixing Go and TypeScript in one release train risks confusing consumers and CI. A clean Go module with specs-first workflow is required.

## Proposed Solution

### Suggested repository identity

| Item | Suggestion |
| ---- | ---------- |
| Name | `codefence` (Go) or `codefence-go` if npm name conflict |
| Module path | `github.com/<org>/codefence` (finalize at creation) |
| License | Match TS repo (LICENSE Apache/MIT as applicable — copy LICENSE) |
| Default branch | `main` |

### Move checklist

1. Create empty Go repo with `go mod init`.
2. Copy this folder to `specs/` (or `docs/specs/`) in the new repo.
3. Copy assets to port later:
   - `rules/secret/builtin.yml`
   - `templates/ai/**`
   - `examples/**` (as `testdata` sources)
   - LICENSE, CODE_OF_CONDUCT if any
4. Add README that points to `specs/README.md` as the implementation contract.
5. Add `FEATURE_TEMPLATE.md` at `specs/FEATURE_TEMPLATE.md`.
6. Add CI skeleton (test + NFR) before large features land.
7. Optionally leave a pointer in the TS repo README: “Go rewrite specs live in docs/go-specs; implementation in \<new-repo\>”.

### Suggested Go tree (initial commit)

```text
cmd/codefence/main.go
internal/…              # empty packages with doc.go stubs optional
specs/                  # moved from docs/go-specs
rules/secret/builtin.yml
templates/ai/
testdata/
scripts/bench-startup.sh
.gitignore
LICENSE
README.md
CONTRIBUTING.md
go.mod
```

### SDD bootstrap rules for the new repo

1. No feature PR without a linked spec under `specs/`.
2. Spec status updates are part of the same PR as the code.
3. Prefer small vertical slices per the order in [README.md](README.md).

### What stays in the TypeScript repo

1. Current npm package and TS implementation until a separate deprecation decision.
2. This `docs/go-specs/` copy may remain as a mirror or be replaced with a short link once the Go repo is canonical.

## Implementation Checklist

- [ ] New repo created
- [ ] Specs copied
- [ ] Module path and LICENSE set
- [ ] CI smoke green (`go test` on stub)
- [ ] First feature slice PR links `specs/03-cli-and-commands.md`

## References

- [00-product-vision.md](00-product-vision.md)
- [01-architecture.md](01-architecture.md)

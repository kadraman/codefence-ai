---
title: "<feature-name>"
status: proposed
owners: ["<github-handle>"]
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
issue: "<link-to-issue-or-pr>"
scope: "<tag>[|<tag>...]"
---

`scope` is an **open**, pipe-separated tagging field for filtering specs — **not** a closed enum. Prefer existing tags when they fit; introduce a new lowercase tag when none do.

Common tags already used in this pack (non-exhaustive):

`product` · `process` · `architecture` · `testing` · `cli` · `scan` · `rules` · `deps` · `output` · `config` · `hooks` · `install` · `mcp` · `agents` · `nfr` · `build` · `docs`

Examples: `scan|deps`, `mcp|agents`, `nfr|build|cli|mcp`, `product|process`.

## Summary

Describe the feature in 2-4 sentences for users of Codefence Go.

## Problem Statement

What user pain does this solve? Include current behavior and why it is insufficient.

## Proposed Solution

### Behavior

List expected behavior in concrete terms.

### CLI Surface

Document command changes, if any:

- `codefence scan`
- `codefence mcp`
- `codefence install`
- `codefence install-hooks`
- `codefence pre-commit`
- `codefence background-scan`

Include flags, defaults, and error behavior.

### MCP Surface

If tools change, document tool names, inputSchema fields, and result shapes.

### Config And Environment

Document any new/changed environment variables or config inputs.

### Examples

Provide before/after examples, including command lines, MCP tool calls, and sample output when relevant.

## Implementation Plan

### Areas Touched

Identify expected packages, for example:

- `cmd/codefence`
- `internal/cli`
- `internal/scan/*`
- `internal/mcp`
- `internal/hooks`
- `specs/*`
- `testdata/*`

### Step-by-Step Plan

Break implementation into small, reviewable steps.

### Backward Compatibility

State whether this is backward compatible with prior Go releases and with TypeScript CLI parity expectations.

### Security Considerations

Describe security impact, false positive/false negative risk, and mitigation.

### NFR Impact

Call out binary size / startup risk and measurement plan ([02-nfr-size-startup.md](02-nfr-size-startup.md)).

## Testing Strategy

### Unit Tests

List packages/tests to add or update.

### CLI / MCP Integration Tests

List end-to-end scenarios.

### Required Validation Commands

```bash
go test ./...
go vet ./...
./scripts/bench-startup.sh
```

Feature is not complete until required commands pass (and NFR gate if the change can affect size/startup).

## Migration Path

If existing users are impacted, provide exact upgrade steps.

## Implementation Checklist

- [ ] Behavior is documented and unambiguous
- [ ] Code implemented in planned areas
- [ ] Tests added/updated
- [ ] `go test ./...` passes
- [ ] NFR impact assessed / budgets still green
- [ ] User-facing docs updated

## Future Enhancements

Optional follow-ups explicitly out of scope for this feature.

## Open Questions

List unresolved decisions that need maintainer input.

## References

Link to relevant specs, PRs, issues, or external references.

## Additional Notes

Any rollout notes, risks, or implementation constraints.

# Test strategy

Current state (honest): no automated validator ships in Phase 1. The schema in `schemas/` is strict and machine-checkable with any JSON Schema validator; adapter files are portable Markdown entry points whose runtime behavior differs by host and is not yet validated against every host version.

Planned layers:
- Schema validation for `angular-knowledge.yaml` in CI.
- Structure check: required files exist, skill frontmatter complete, adapter references resolve to `.angular-knowledge/…` paths, banned terms absent.
- Adapter validation against each host's current specification.
- Task benchmark: identical Angular tasks (e.g. server-paged table, multi-step localized form, interceptor error handling) with and without the pack, scored against the measurable completion checks. Until benchmark results exist, no improvement claim is made.

# Workflow: Angular feature implementation

Applies at T2/T3 (see `.angular-knowledge/core/TASK-TIERS.md`). T0/T1 tasks use the same checks in one session without the ceremony.

## Phase 1 — Analyze (Project Analyst)
Read always-on rules; check config fingerprint; discovery at tier depth. Identify scope, related files, existing patterns, API contract, design source, tests. Return a concise evidence-based report with unknowns named.

## Phase 2 — Plan (Architect)
Define file ownership, implementation sequence, component tree, state ownership, data flow, API mapping, validation, routing, localization keys, and test plan. Resolve blockers before coding; unknown backend fields stop the line.

## Phase 3 — Implement (Implementer)
Approved scope only. Preserve existing behavior unless change is requested. Loading/error/empty/success states, accessibility, and localization included, not appended later.

## Phase 4 — Verify (Test Engineer)
Run focused tests, lint, typecheck, build — the commands that exist in the repo. Capture UI when a design reference and browser tooling are available. Report skipped checks and blockers.

## Phase 5 — Review (Reviewer)
Read-only diff review against the measurable checks. Fix confirmed findings through the implementer; re-run affected checks.

## Parallelization
Parallelize only independent tasks with disjoint file ownership (e.g. API tests and isolated UI tests). Never parallelize edits to shared routing, config, models, or the same feature files without explicit coordination.

Personal defaults: `core/MOHAMED-PROFILE.md` applies (bans, ngx-translate RTL, per-project UI library/testing, conventional commits, consult Mohamed on decisions with flaws/risks first).

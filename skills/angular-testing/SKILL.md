---
name: angular-testing
description: Behavior tests with the project's runner plus quality gates — angular-eslint, CI lint+test+build. Attacks the no-tests/no-lint gap.
---

# Testing & Quality Gates — Mohamed's playbook

My public repos show the gap plainly: default test setups, placeholder specs, no lint. This skill is the correction. A feature without a behavior test and a lint pass is not finished; if gates cannot run, the handoff says so explicitly.

**Runner per project:** detect (Vitest on new personal projects, Karma/Jasmine where the project uses it, Jest/Playwright/Cypress where present). Never add a second runner; never migrate runners inside a feature task.

## What to test (priority order)
1. **Services/facades:** HTTP mapping, error paths, table query building, state transitions (loading→success/error/empty), realtime merge/dedupe.
2. **Forms:** validators, cross-field rules, server-error mapping, submit guard, step gates.
3. **Components:** rendered states (loading/empty/error/success), permission-gated actions, localized labels present, user interactions emit/call correctly.
4. **Guards/interceptors:** allow/deny, token attach, error-class ownership (no double toast).
Not worth testing: library internals, trivial getters, snapshot-of-everything. Placeholder "should create" specs are deleted or replaced when touching that file — never counted as coverage.

## Test quality rules
- Assert behavior and public contracts; mock network boundaries (`HttpTestingController` or MSW-style fakes per project), not every helper.
- Deterministic: fake timers/`fakeAsync` or controlled clocks, seeded data, no real network, no sleep-based sync.
- One behavior per test, named by behavior: `maps 422 field errors onto controls`, not `test1`.
- Arabic/RTL rendering covered for localized screens at least at label/key level.
- Never weaken an assertion to go green; a red test after a change is information — investigate first.

## Quality gates
- **Lint:** angular-eslint where available; run on changed files minimum, whole project in CI. If no lint exists, proposing its setup is a separate approved task (config + fixing existing violations is real work, scoped honestly).
- **CI:** lint + test + build on every PR (GitHub Actions personal, Bitbucket Pipelines at work). A red gate blocks merge; "works on my machine" does not override it.
- **Pre-commit (optional, per project):** format + lint on staged files only, fast enough that nobody disables it.

## Handoff evidence
Exact commands and results; coverage only if actually measured; tests not run listed with reasons. "Tests pass" without a command is a claim, and claims must match evidence.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings, Arabic+English keys added together, no unapproved dependency.

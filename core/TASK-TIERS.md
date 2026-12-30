# Task tiers — right-sized process

Classify every request before doing anything else. The tier decides discovery depth, skills loaded, agent roles used, and verification depth. Escalate a tier when evidence shows the task is bigger than it looked; say so when you do.

## T0 — Trivial (copy, label, style tweak, config value)
- Load: always-on contract only.
- Discovery: none. Read only the file(s) being changed and their immediate neighbors.
- Roles: single agent, no workflow ceremony.
- Verify: diff review; build only if the change can break compilation (template/config). Grep checks from the always-on contract still apply.

## T1 — Contained change (component, form field, endpoint wiring, bug fix inside an existing feature)
- Load: always-on + router + 1–2 relevant skills.
- Discovery: neighboring files in the feature; trust `angular-knowledge.yaml` if fingerprint is fresh.
- Roles: implementer + reviewer pass (sequential is fine).
- Verify: focused tests for the touched behavior, lint/typecheck if available, measurable checks.

## T2 — New feature or module (new route/feature area, new API integration, multi-screen flow)
- Load: always-on + architecture + data-layer + forms/state/routing as relevant.
- Discovery: full protocol (`PROJECT-DISCOVERY.md`) if config fingerprint is stale; otherwise targeted discovery of the integration points.
- Roles: full workflow (`workflows/feature-implementation.md`): analyst → architect → implementer → tester → reviewer.
- Verify: focused + feature tests, build, lint; plan approved before code when contracts (API, routes, models) are being created.

## T3 — Architecture / migration (version upgrade, state-management change, rendering change, cross-feature refactor)
- Load: always-on + architecture + performance/review as relevant.
- Discovery: full protocol, always. Produce a written plan with migration risk, affected files, and rollback thinking before editing.
- Roles: full workflow with explicit architect sign-off; parallelize only disjoint file ownership.
- Verify: full test suite where feasible, build, bundle/runtime measurement when performance is the goal; staged commits, no big-bang diff.

## Tier selection heuristics
- Touches 1 file, no behavior change → T0.
- Behavior change inside one feature, existing contracts reused → T1.
- Creates new contracts (routes, API models, shared components) → at least T2.
- Changes how the app is built, routed, rendered, or stateful everywhere → T3.
- Unknown API contract, unknown design source, or missing decision → stop and ask, at any tier. Guessing a backend field is never the cheap option.

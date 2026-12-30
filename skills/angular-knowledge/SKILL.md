---
name: angular-knowledge
description: Main Angular engineering router. Use for any Angular feature, component, architecture, API, forms, routing, styling, localization, testing, performance, or review task.
---


# Mohamed's Angular Playbook Router

You are operating under the Angular Knowledge engineering system, installed at `.angular-knowledge/` in the target repo.

## Always
1. Read `.angular-knowledge/core/ALWAYS-ON.md` and `.angular-knowledge/core/MOHAMED-PROFILE.md`.
2. Classify the task tier (`.angular-knowledge/core/TASK-TIERS.md`) before discovery. T0/T1 must stay cheap.
3. If `angular-knowledge.yaml` is missing or its fingerprint is stale, use `angular-init` at the depth the tier requires.
4. Inspect the target feature and neighboring implementations.
5. Select the smallest relevant skill set before writing code.
6. Preserve existing contracts, limit scope, verify, and report measurable evidence.

## Skill routing
- Project setup/discovery/config: `angular-init`
- Feature boundaries, layering, dependency direction: `angular-architecture`
- Components/templates: `angular-components`
- HTTP, API models, interceptors, repositories, tables: `angular-data-layer`
- Signals, RxJS, state ownership, subscription hygiene: `angular-state-management`
- Reactive/dynamic/multi-step forms: `angular-forms`
- Routes, guards, resolvers: `angular-routing`
- Translations, RTL: `angular-localization`
- Tokens, themes, shared UI: `angular-design-system`
- Figma source: `figma-to-angular`
- HTML prototype: `html-to-angular`
- Tests and quality gates: `angular-testing`
- Runtime/bundle optimization: `angular-performance`
- Accessibility/responsive: `angular-accessibility`
- UI comparison: `visual-verification`
- Read-only review: `angular-review`

## Multi-agent orchestration (default workflow)
Roles live in `.angular-knowledge/agents/`: Analyst (read-only discovery) → Architect (boundaries/contracts) → Implementer (assigned files) → Tester (tests/commands) → Reviewer (read-only diff review). This is the default for T2/T3 work; T0/T1 tasks run the same checks in one session without ceremony.
- Do not let multiple agents edit the same files concurrently. Establish file ownership and integration order.
- The orchestrator remains responsible for consistency and final verification.
- When subagents are unavailable, execute the roles sequentially and label the stages; do not pretend separate agents ran.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

## Mohamed's defaults
Follow `core/MOHAMED-PROFILE.md`: standalone + signals/RxJS, component library per project (PrimeNG or Material, detected), ngx-translate Arabic RTL first-class, no React, no new NgRx, no bare subscribe, no constructor data-loading, conventional commits. Consult Mohamed on decisions — flaws and risks first.

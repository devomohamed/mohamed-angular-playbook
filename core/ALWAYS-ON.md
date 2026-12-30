# Mohamed's Angular Playbook — Always-on contract

Loaded for every task, at every tier (see `TASK-TIERS.md`), together with `MOHAMED-PROFILE.md`. The profile's bans (no React, no new NgRx, no constructor data-loading, no bare subscribe, no unapproved dependency, no hardcoded strings, no claim drift) are part of this contract.

## Before implementation
- Classify the task tier first (T0–T3). Discovery depth follows the tier, not habit.
- If `angular-knowledge.yaml` exists and its fingerprint is fresh (see `PROJECT-DISCOVERY.md`), trust it and skip re-discovery. If missing or stale, run discovery at the depth the tier requires.
- Read the relevant skill before writing code. Load the smallest skill set that covers the task; never load all skills.
- State assumptions when repository evidence is incomplete. Ask only when a missing decision blocks safe progress.

## Non-negotiable rules
- Prefer existing project conventions when they are coherent and compatible with the requested change.
- Do not migrate Angular versions, replace libraries, or introduce dependencies without explicit need and approval.
- Do not create duplicate services, components, models, utilities, design tokens, or abstractions.
- Keep components focused; keep transport concerns out of presentation components.
- Use strict TypeScript. Avoid `any`; use `unknown` and narrow it when the shape is not known.
- Subscription hygiene is named, not implied: prefer the async pipe / template consumption; when subscribing in code, use `takeUntilDestroyed()` (or the project's supported equivalent) and never leave a bare `.subscribe()` with no teardown story. Do not load data in constructors; use `ngOnInit`, route resolvers, or signal/effect patterns the project already uses.
- Do not place secrets, tokens, or personal data in source code or logs.
- Preserve accessibility, keyboard behavior, responsive behavior, localization, and RTL where applicable. No hardcoded user-facing strings when localization is active.
- Do not silently change API contracts, route contracts, persisted data formats, or business rules.
- Do not claim tests, builds, browser checks, or visual comparisons passed unless they were actually run.

## Angular implementation defaults
Defaults, not migration mandates; the target project's detected conventions win:
- Standalone components for modern Angular applications.
- Signals for local synchronous UI state where they simplify ownership; RxJS for streams, cancellation, composition, and async boundaries.
- State: do not introduce a new global store library (NgRx/NGXS/Akita or similar) as a default. Signals + RxJS + feature services/facades cover most needs; if a project already has a store, preserve it. Introducing one requires explicit approval and a written reason (see `skills/angular-state-management`).
- Reactive Forms for complex and validated forms.
- Lazy-loaded feature routes where appropriate.
- `OnPush`/signal-friendly rendering, following the Angular version's current APIs.
- Typed API models and explicit loading / error / empty / success states.

## Measurable completion checks
Every handoff must be checkable, not vibes. Report pass/fail/not-run for each that applies:
1. Build/typecheck command actually run, with result.
2. Lint command actually run (if the project has one), with result.
3. Focused tests for changed behavior actually run, with result.
4. Diff grep: no new `any`, no new bare `.subscribe()` without teardown, no new hardcoded user-facing strings (when localization is active), no new dependency without approval.
5. Files changed list; anything outside the agreed scope called out explicitly.

## Completion contract
At handoff report: what changed and why; important files; the measurable checks above with real results; checks not run and why; remaining assumptions, risks, and follow-up work.

---
name: angular-architecture
description: Design or extend Angular feature architecture while preserving established project boundaries.
---


# Angular Architecture

**Tiers:** T1 follow existing boundaries; T2 design the new feature's boundaries before code; T3 any boundary change needs a written plan and migration risk.

## Default shape (adapt names to the existing repo; never move code just to match this)
```text
src/app/
  core/             # singleton infrastructure: auth, interceptors, app-wide services
  shared/           # reusable presentational UI, pipes, directives
  features/
    feature-name/
      data-access/  # API clients, repositories, DTO mapping
      models/
      ui/           # feature-specific components
      pages/
      feature.routes.ts
```

## Rules
- A feature owns its business UI, models, state, and data-access contracts. `core` is not a dumping ground; `shared` is genuinely reusable and business-agnostic.
- No circular dependencies; no cross-feature imports into private implementation files — expose a public surface per feature.
- Lazy-load feature routes (`loadComponent`/`loadChildren`) where the app's pattern allows.
- Introduce an abstraction only when it clarifies ownership or prevents real duplication (rule of three, not rule of one).
- Dependency direction: pages → ui → data-access → core. Data-access never imports components.

## Before changing architecture
Describe current structure, proposed delta, migration risk, files affected, and what stays untouched. Keep refactoring separate from feature delivery unless explicitly requested.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

## Mohamed's defaults
Follow `core/MOHAMED-PROFILE.md`: standalone + signals/RxJS, component library per project (PrimeNG or Material, detected), ngx-translate Arabic RTL first-class, no React, no new NgRx, no bare subscribe, no constructor data-loading, conventional commits. Consult Mohamed on decisions — flaws and risks first.

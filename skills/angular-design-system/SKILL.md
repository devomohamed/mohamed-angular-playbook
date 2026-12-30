---
name: angular-design-system
description: Create and maintain reusable design tokens, components, themes, and visual consistency.
---


# Angular Design System

**Tiers:** T0 token value tweak; T1 use existing tokens/components; T2 new shared component or token = new contract for every consumer.

- Inspect existing CSS variables, SCSS tokens, utility-framework config, component-library theme, and shared components first. One source of truth per token; document ownership when two systems coexist (e.g. library theme vs utility classes — decide who owns color, spacing, typography).
- Reuse semantic tokens; avoid arbitrary one-off values when a token exists.
- Light/dark themes stay consistent; contrast checked, not eyeballed.
- Shared components only when repeated usage and a stable API justify them; do not wrap every third-party component without clear value.
- Component APIs are typed and accessible (labels, focus, keyboard) from day one.
- Library upgrades that change theme variables are T2 minimum: visual regression risk is real and must be reported.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

## Mohamed's defaults
Follow `core/MOHAMED-PROFILE.md`: standalone + signals/RxJS, component library per project (PrimeNG or Material, detected), ngx-translate Arabic RTL first-class, no React, no new NgRx, no bare subscribe, no constructor data-loading, conventional commits. Consult Mohamed on decisions — flaws and risks first.

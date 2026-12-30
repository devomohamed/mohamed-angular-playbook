---
name: figma-to-angular
description: Translate a supplied Figma design into Angular implementation with source-backed measurements.
---


# Figma to Angular

## Inputs
Require an accessible Figma frame/link or exported assets. If unavailable, ask for the design source rather than guessing. Confirm exact frame, states, viewport, locale (including RTL), and theme before coding.

## Workflow
1. Inspect layout constraints, spacing, typography, colors, radii, shadows, assets, and component reuse in the design.
2. Inspect existing Angular components and design tokens; map design elements to existing shared UI first.
3. Auto Layout → Flexbox/Grid and responsive constraints, not fixed pixel positioning unless the design requires it.
4. Reuse existing assets/components; do not redraw available assets.
5. Implement the requested scope only; states (hover/focus/disabled/empty/error) included when designed, flagged when missing.
6. Capture the running page at matching viewport/state when tooling is available; compare and report measurable gaps.

Never claim pixel-perfect fidelity without comparable screenshots and evidence.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

## Mohamed's defaults
Follow `core/MOHAMED-PROFILE.md`: standalone + signals/RxJS, component library per project (PrimeNG or Material, detected), ngx-translate Arabic RTL first-class, no React, no new NgRx, no bare subscribe, no constructor data-loading, conventional commits. Consult Mohamed on decisions — flaws and risks first.

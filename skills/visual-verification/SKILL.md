---
name: visual-verification
description: Compare implemented Angular UI with a supplied design or screenshot and report evidence.
---


# Visual Verification

## Preconditions
A source reference (Figma/HTML/image) and a running implementation. Match viewport, device scale, route, data, locale/direction, theme, and UI state — unmatched conditions make the comparison meaningless and must be called out.

## Procedure
1. Capture reference and implementation under matching conditions.
2. Compare layout, alignment, typography, color, spacing, assets, component states.
3. Inspect overlay/diff; identify root causes rather than nudging pixels blindly.
4. Fix only confirmed in-scope differences; repeat capture after changes.

## Report
Viewport/state, artifacts available, measurable differences, unresolved gaps, tooling limitations. A passing build or unit test does not prove visual fidelity.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

## Mohamed's defaults
Follow `core/MOHAMED-PROFILE.md`: standalone + signals/RxJS, component library per project (PrimeNG or Material, detected), ngx-translate Arabic RTL first-class, no React, no new NgRx, no bare subscribe, no constructor data-loading, conventional commits. Consult Mohamed on decisions — flaws and risks first.

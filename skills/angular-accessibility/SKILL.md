---
name: angular-accessibility
description: Review and implement accessible Angular interfaces, keyboard support, and responsive behavior.
---


# Angular Accessibility & Responsive UI

- Semantic HTML and native controls first; ARIA only when native semantics are insufficient, never conflicting roles.
- Every form control has a programmatic label; errors associated and announced.
- Keyboard: full navigation, visible focus, logical order, Escape closes overlays, focus returns to the trigger.
- Dialogs, menus, tabs, tables, and custom controls follow their expected keyboard patterns; library components are checked, not assumed accessible.
- Contrast, text scaling, reduced motion, touch target size.
- Narrow/wide viewports, zoom, long translated strings, RTL when applicable.
- Automated checks are a floor, not proof; distinguish them from manual assistive-technology verification in the report.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

## Mohamed's defaults
Follow `core/MOHAMED-PROFILE.md`: standalone + signals/RxJS, component library per project (PrimeNG or Material, detected), ngx-translate Arabic RTL first-class, no React, no new NgRx, no bare subscribe, no constructor data-loading, conventional commits. Consult Mohamed on decisions — flaws and risks first.

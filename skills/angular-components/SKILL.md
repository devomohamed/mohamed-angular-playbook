---
name: angular-components
description: Implement maintainable Angular components and templates using the repository's conventions.
---


# Angular Components

**Tiers:** T0 copy/style only; T1 component change inside a feature; T2 new shared component = new contract, design its API first.

## Procedure
1. Inspect 2–3 neighboring components; reuse selector, file naming, styling, and input/output conventions.
2. Standalone in standalone apps; do not convert an NgModule app incidentally.
3. Typed inputs/outputs using the project's established API (signal `input()`/`output()` or decorators — match the codebase, don't mix in one feature).
4. Derive display state (`computed`) rather than duplicating source state.
5. Transport and business rules live in services/facades; the component orchestrates presentation and interaction.
6. Explicit loading / error / empty / success states where data is involved.
7. Semantic HTML, programmatic labels, keyboard support, visible focus; check RTL and narrow viewport.

## Anti-patterns
- Giant templates doing data transformation inline — move it to `computed`/pipes/services.
- Wrapper components around every library component with no added contract.
- Constructor data-loading; bare `.subscribe()` (see state-management skill).
- `any`-typed inputs "for flexibility".

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

## Mohamed's defaults
Follow `core/MOHAMED-PROFILE.md`: standalone + signals/RxJS, component library per project (PrimeNG or Material, detected), ngx-translate Arabic RTL first-class, no React, no new NgRx, no bare subscribe, no constructor data-loading, conventional commits. Consult Mohamed on decisions — flaws and risks first.

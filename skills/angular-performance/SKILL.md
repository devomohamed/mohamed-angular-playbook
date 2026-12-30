---
name: angular-performance
description: Improve Angular runtime and bundle performance based on evidence.
---


# Angular Performance

**Rule zero:** measure or identify a concrete bottleneck before optimizing. No measurement, no claim.

- Inspect as relevant: bundle composition, route loading, rendering frequency, list sizes, image payloads, network waterfalls, change-detection triggers.
- Lazy loading at feature boundaries; trackable collections (`track` in `@for`); `OnPush`/signals where the pattern fits; memoized derivations (`computed`) instead of template computation.
- No expensive work in templates; no repeated impure computations per change-detection cycle.
- Images: dimensions set, responsive formats, lazy loading where appropriate.
- Avoid premature global state, over-caching, and abstraction in the name of performance.
- Preserve accessibility and perceived responsiveness (skeletons over spinners where the app pattern uses them).
- Report baseline, change, measurement method, and result. Unmeasured "should be faster" is reported as a hypothesis, not a result.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

## Mohamed's defaults
Follow `core/MOHAMED-PROFILE.md`: standalone + signals/RxJS, component library per project (PrimeNG or Material, detected), ngx-translate Arabic RTL first-class, no React, no new NgRx, no bare subscribe, no constructor data-loading, conventional commits. Consult Mohamed on decisions — flaws and risks first.

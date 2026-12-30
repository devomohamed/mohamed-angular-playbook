---
name: angular-routing
description: Create Angular routes, lazy loading, guards, resolvers, and navigation contracts.
---


# Angular Routing

**Tiers:** T1 route inside an existing feature; T2 new feature route tree; T3 routing restructure needs a plan (deep links are contracts).

- Inspect current router setup and naming; keep feature routes with their owning feature.
- Lazy-load feature boundaries (`loadComponent`/`loadChildren`) following the app pattern.
- Guards are navigation policy, not the authorization boundary — backend authorization stays authoritative. Permission-gated UI must match backend rules.
- Return URLs and query params are validated (open-redirect safe); route params typed/parsed at the boundary, not trusted as strings deep in components.
- Resolvers only when activation genuinely depends on data; otherwise load in the page with explicit loading state — do not block navigation by default.
- Preserve existing route/deep-link contracts; renaming a route is a breaking change and is reported as one.
- Unknown routes, refresh/deep-link, allowed/denied access, and back-navigation state are tested.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

## Mohamed's defaults
Follow `core/MOHAMED-PROFILE.md`: standalone + signals/RxJS, component library per project (PrimeNG or Material, detected), ngx-translate Arabic RTL first-class, no React, no new NgRx, no bare subscribe, no constructor data-loading, conventional commits. Consult Mohamed on decisions — flaws and risks first.

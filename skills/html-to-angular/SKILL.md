---
name: html-to-angular
description: Convert supplied HTML/CSS prototypes into maintainable Angular components.
---


# HTML to Angular

- Read the supplied HTML, CSS, assets, fonts, and interactive behavior before coding; identify the requested page/section and preserve its visual hierarchy.
- Repeated structures become components only when reuse is real; static content becomes typed inputs/models when the app needs dynamic data.
- Interactions become Angular event/state patterns; inline scripts are never copied blindly — each behavior is re-implemented or explicitly dropped with a note.
- Semantic HTML and accessible controls replace div-soup where it does not change the visual result; visual changes from semantic cleanup are reported.
- Styles move into the project's styling approach and tokens; global prototype CSS does not leak into the app.
- Preserve asset/font licensing and attribution. No `innerHTML` for ordinary rendering; sanitize only when rich HTML is truly required.
- Verify in-browser at the target viewport when tooling is available; report differences honestly.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

## Mohamed's defaults
Follow `core/MOHAMED-PROFILE.md`: standalone + signals/RxJS, component library per project (PrimeNG or Material, detected), ngx-translate Arabic RTL first-class, no React, no new NgRx, no bare subscribe, no constructor data-loading, conventional commits. Consult Mohamed on decisions — flaws and risks first.

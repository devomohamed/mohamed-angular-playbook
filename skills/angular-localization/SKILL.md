---
name: angular-localization
description: ngx-translate Arabic RTL + English LTR localization — keys, lazy modules, PrimeNG/Material RTL quirks, locale formatting.
---

# Localization — Mohamed's playbook

**Standard:** ngx-translate for new projects; Arabic RTL and English LTR are both first-class. A screen is not done when it works in English.

**Tiers:** T0 string change = both locale files in the same diff · T1 new screen strings · T2 new language or RTL enablement (plan: direction switching, library config, formatting).

## Key discipline
- Namespaced keys by feature: `claims.list.title`, `claims.form.policyNumber`, `common.actions.save`, `forms.errors.required`.
- Arabic and English added together, always. Key parity is a completion check, not a cleanup task.
- No hardcoded strings anywhere user-facing: labels, placeholders, toasts, table headers, validation messages, aria-labels, empty states.
- Interpolation for values (`{{count}}`), pluralization via the library's mechanism; never concatenate fragments (Arabic word order will break).
- API enums/status codes are never translated as values; map code → translation key at display.

## Lazy translation modules
Feature translations load with the feature route where the project structure allows; shared/common keys in the root bundle. A missing key must be visible in development (log/fallback marker), never silently blank in production.

## RTL specifics
- `dir` switches with language; layout uses logical properties (`margin-inline-start`, `padding-inline`, `inset-inline`, `text-align: start`) — physical left/right only for genuinely physical things (media controls).
- PrimeNG/Material: verify table column order, paginator direction, drawer/menu opening side, calendar first day and month names, dropdown alignment in RTL — library RTL support is checked per component, not assumed.
- Directional icons (arrows, chevrons, back) mirror in RTL; non-directional icons (search, settings) do not.
- Numbers, dates, currency: locale formatting (`ar-EG` vs `en` conventions per product decision); phone numbers, IDs, and codes stay LTR inside RTL text (`dir="ltr"` spans).
- Fonts: Arabic-capable font stack loaded for `ar`; line-height checked for Arabic diacritics/ascenders.

## Verification
Every new screen checked in Arabic RTL and English LTR: layout, tables, forms, validation messages, toasts, dialogs. Long Arabic strings and long English strings both fit (no fixed-width label truncation).

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings, Arabic+English keys added together, no unapproved dependency.

- Key parity ar/en verified for all added/removed keys.

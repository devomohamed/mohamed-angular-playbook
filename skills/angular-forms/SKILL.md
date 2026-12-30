---
name: angular-forms
description: Build typed Angular forms (PrimeNG or Material per project) with validation, Arabic/English messages, server-error mapping, and multi-step flows.
---

# Angular Forms — Mohamed's playbook

My forms are enterprise forms: policy enrollment, claim submission, beneficiary/coverage editing, onboarding with plan selection, campaign setup. Long, validated, localized, server-checked. Build them like it.

**Tiers:** T1 field/fix in existing form · T2 new form flow (model + validation + payload + error contract decided before templates).

## Component library rule
Detect PrimeNG vs Angular Material from source usage; use that library's form controls consistently in the feature. Do not mix both libraries' inputs in one form. Shared wrapper controls only when the same label+error+hint pattern repeats 3+ times.

## Form model first
```ts
// Typed, non-nullable where the domain is non-nullable
readonly form = this.fb.nonNullable.group({
  fullName: ['', [Validators.required, Validators.maxLength(120)]],
  nationalId: ['', [Validators.required, Validators.pattern(/^\d{14}$/)]],
  beneficiaries: this.fb.array<FormGroup<BeneficiaryForm>>([]),
});
```
- Validators encode domain rules once, in the form model or a domain validator file — never duplicated in template and submit handler.
- Cross-field rules (end date after start date, coverage limit vs plan) are group validators returning a named error key.
- Dynamic arrays (beneficiaries, coverage items, order lines): typed `FormArray`, add/remove with confirm when data would be lost, min/max count enforced in model and UI.

## Error display + localization
- Every message is an ngx-translate key, Arabic and English added in the same diff:
  `forms.errors.required`, `forms.errors.maxLength` (with `{{max}}` interpolation), feature keys like `claims.errors.duplicateClaim`.
- Show errors after touch or submit attempt (project convention wins); associate via `aria-describedby`; first invalid control receives focus on failed submit.
- Server validation errors map by field name to controls; unmapped errors show once at form level. Mapping table lives next to the submit code, typed against the API error shape — no stringly-typed guessing:
  ```ts
  const fieldMap: Record<string, string> = { national_id: 'nationalId', dob: 'dateOfBirth' };
  ```

## Multi-step flows (enrollment, claim, onboarding)
Decide before building: step ownership (one form group per step or one root form), per-step validation gate, back-navigation preserving values, refresh/resume behavior, draft persistence (never secrets/sensitive data in localStorage), final review step showing normalized values, submit-in-flight guard against double submission.

## Payload boundary
Normalize explicitly: trim strings, convert dates to the API format in one mapper, empty-string vs null per API contract, numbers as numbers. The payload type is declared; raw `form.value` is never spread into an API call unexamined. File uploads (claim documents): type/size/count validated client-side, preview object URLs revoked, upload failure leaves the form intact and retryable.

## Test states
Invalid, pending async validators, disabled, reset, cross-field, server-error mapping, double-submit, step-gate blocking, Arabic message rendering.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings, Arabic+English keys added together, no unapproved dependency.

---
name: angular-init
description: Initialize and inspect an Angular repository; generate project configuration without changing application code.
---


# Angular Init

## Goal
Discover the actual Angular repository and create/update `angular-knowledge.yaml` (schema v2, template in `.angular-knowledge/templates/`).

## Procedure
1. Read manifests, lockfile, `angular.json`, tsconfigs, root bootstrap, routes, and a representative feature end to end.
2. Verify actual source usage of dependencies before classifying them as conventions (a package in `package.json` is not proof of use).
3. Detect: Angular/TypeScript versions, package manager, builder, rendering, standalone/NgModule, folder architecture, UI library + version, CSS framework, state pattern + subscription hygiene, forms strategy, API pattern + error handling, localization library/languages/RTL, test runner, lint, CI, tracker/VCS/design source.
4. Fill the template; replace `detect` only where evidence supports a value. Leave honest `detect` rather than guessing.
5. Compute the fingerprint (hash of `package.json` + `angular.json` + root `tsconfig.json`), set `generated_at` and `pack_version`.
6. Preserve existing user-authored constraints; merge, report conflicts.
7. Report facts, recommendations, ambiguities, and confidence separately.

## Boundaries
Config-only. Do not install dependencies, generate application code, migrate versions, or refactor. Validate the result against `.angular-knowledge/schemas/angular-knowledge.schema.json` when tooling is available; invalid enum/version values must be fixed, not shipped.

## Measurable completion checks
- Build/typecheck and lint actually run (or explicitly not-run with reason).
- Focused tests for changed behavior actually run.
- Diff grep: no new `any`, no bare `.subscribe()` without teardown, no hardcoded user-facing strings when localization is active, no unapproved dependency.

## Mohamed's defaults
Follow `core/MOHAMED-PROFILE.md`: standalone + signals/RxJS, component library per project (PrimeNG or Material, detected), ngx-translate Arabic RTL first-class, no React, no new NgRx, no bare subscribe, no constructor data-loading, conventional commits. Consult Mohamed on decisions — flaws and risks first.

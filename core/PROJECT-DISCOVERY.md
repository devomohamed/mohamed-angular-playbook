# Project discovery protocol

Read-only. Depth follows the task tier (`TASK-TIERS.md`): T0 none, T1 neighboring files, T2/T3 full protocol when the config fingerprint is stale.

## Config fingerprint (skip re-discovery when fresh)
`angular-knowledge.yaml` carries a `fingerprint` block: hash of `package.json` + `angular.json` + root `tsconfig.json`, plus `generated_at` date and the pack version.
- Fingerprint matches current files → config is fresh; trust it, do targeted reading only.
- Fingerprint differs or is absent → re-run discovery, update the config and fingerprint, and report what changed.
- Never silently overwrite user-authored constraints in the config; merge and report conflicts.

## Inspect (full protocol)
- `package.json` and lockfile; `angular.json`; tsconfig files
- `src/main.ts`, app config/module, root component and routing
- Feature folder structure and one representative feature end to end
- API services, interceptors, auth and error handling
- State management and reactive patterns (signals vs RxJS vs store; subscription hygiene in practice)
- UI library actually used in source (not just present in `package.json`), styling system, theme tokens, icons
- Localization library, languages, direction handling
- Unit/e2e test runner and scripts; lint/format/build configuration and whether CI runs them

## Report
- Angular / TypeScript / Node versions when determinable
- Standalone or NgModule architecture; builder; rendering (CSR/SSR/hybrid) as one detection line
- Feature architecture and naming conventions
- UI/styling libraries; forms and validation conventions
- State and async patterns; API and error-handling conventions
- Localization, languages, RTL/LTR
- Testing and quality gates (what exists vs what actually runs in CI)
- Detected gaps, confidence level, and unresolved choices

## Safety
- Do not install packages during discovery. Do not rewrite project configuration during discovery.
- Do not infer a dependency is actively used merely because it exists in `package.json`; verify source usage.
- Distinguish observed facts from recommendations.

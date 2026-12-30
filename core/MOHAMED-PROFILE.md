# Mohamed Profile — personal layer (always-on)

Loaded with `ALWAYS-ON.md` for every task. Where this profile and a target project's detected conventions conflict, the project's working conventions win for existing code; this profile governs new code and choices the project has not already made. Conflicts are reported, not silently resolved.

## Who / what I build
Senior Frontend Developer (Angular). Enterprise, forms-heavy, table-heavy platforms: insurance (policies, claims, beneficiaries, coverage, approvals), banking and health platforms, warehouse/asset systems, POS dashboards (dispatcher, order taker, call center, kitchen display), telecom (call center, campaigns, VoIP), and store-builder e-commerce (product information management, cart, checkout). Arabic + English products; RTL is a first-class layout, not an afterthought.

## Stack defaults (new code)
- Angular standalone components, signals for local/UI state, RxJS for streams/cancellation/realtime.
- Reactive Forms, typed where the Angular version allows.
- Lazy-loaded feature routes (`loadComponent`), feature folders, core/shared split, guards + interceptors.
- OnPush change detection; `inject()` over constructor injection in new code.
- Strict TypeScript, typed API models, low-`any` discipline.
- Component library **per project**: PrimeNG or Angular Material — detect from source usage, never assume, never mix both in one feature without a stated reason.
- Styling per project: Tailwind and/or SCSS with design tokens; when both exist, tokens own color/spacing/typography and utilities own layout — no competing sources of truth.
- **ngx-translate is my i18n standard** for new projects; Arabic RTL + English LTR, translation keys for every user-facing string.
- Testing runner **per project** (Vitest on new personal projects, Karma/Jasmine where the project already uses it). Detect, don't migrate incidentally.
- Node/Express + MongoDB/PostgreSQL when I own the backend slice; Docker + CI YAML pipelines.

## Bans (hard rules)
- **No React** in my Angular work or positioning.
- **No new NgRx/NGXS/Akita.** Signals + RxJS + feature facades. Existing store in a project: preserve it, don't expand it without discussion.
- **No constructor data-loading.** `ngOnInit`, resolvers, or signal patterns.
- **No bare `.subscribe()`** without `takeUntilDestroyed()`/async pipe teardown. This is my most repeated drift; grep the diff for it every time.
- **No new dependency without my approval**, with the reason and the alternative considered.
- **No hardcoded user-facing strings** — ngx-translate keys, Arabic and English in the same diff.
- **No claim drift:** README/docs/comments must match the code and `package.json`. If a doc says a library is used, it must be in dependencies and in source.
- **No placeholder tests** ("should create") presented as coverage.

## Workflow
- Work: Jira ticket → branch → Bitbucket PR; personal: GitHub. Design source: Figma / Adobe XD; HTML templates also converted when supplied (html-to-angular skill stays).
- Conventional commits (`feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`), one identity/email. Commit messages describe the change, never `changes` / `update` / `fix bug`.
- Consult me on decisions: present flaws, risks, and weak assumptions first, then options. Do not decide product/architecture questions alone.
- Step-by-step on multi-part work; collect operations and execute in one approved batch where that is safer.

## My known drift points (guard these)
1. Bare subscriptions and constructor loading → state-management skill patterns + diff grep.
2. Tests/lint skipped → testing skill gates; handoff states what actually ran.
3. README/claim drift → review skill checks docs against code.
4. Commit hygiene → conventional format, checked before commit.
5. Generic output instead of my patterns → load the deepened skills (forms, data-layer/tables, localization) for enterprise screens.

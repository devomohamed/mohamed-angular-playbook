# Workflow: Design to Angular

1. Analyst identifies exact target screen, route, source (Figma/HTML/image), viewport, locale/direction, theme, and current implementation.
2. Design reader records source-backed measurements and assets; missing states (empty/error/loading) are flagged, not invented silently.
3. Architect maps design elements to existing shared UI, tokens, and feature boundaries.
4. Implementer builds only the requested scope, preserving working business logic; localized strings go through the i18n system from the first commit.
5. Test Engineer verifies interactions, responsive states, accessibility, RTL, and relevant tests.
6. Visual verification captures matching source/render states and reports measurable differences.
7. Reviewer checks scope, maintainability, and regressions.

Do not claim a visual match without comparable source and rendered evidence.

Personal defaults: `core/MOHAMED-PROFILE.md` applies (bans, ngx-translate RTL, per-project UI library/testing, conventional commits, consult Mohamed on decisions with flaws/risks first).

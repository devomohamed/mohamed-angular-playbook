# Mohamed's Angular Playbook

My personal Angular engineering system: how I actually build enterprise Angular frontends, encoded so any coding agent I open works my way instead of producing generic code.

This is the personal sibling of the generic [angular-knowledge](../angular-knowledge) pack. The generic pack is for any Angular developer; this one is tuned to my stack, my product domains, and — deliberately — my known weak spots, so the rules guard exactly where I drift.

## What is personal here
- `core/MOHAMED-PROFILE.md` — my stack defaults, bans, and workflow, loaded always-on.
- Deepened skills for my daily work: forms, data layer + enterprise tables, state/subscription hygiene, ngx-translate Arabic RTL localization, testing/quality gates.
- `reference/DOMAIN-PATTERNS.md` — anonymized state machines and screen patterns from the product domains I work in (insurance, point-of-sale, telecom, store-builder e-commerce). Patterns only: no company names, no employer code.
- Everything else (router, tiers, agents, workflows, adapters, config) carries over from the generic pack with my defaults noted.

## My defaults in one paragraph
Angular standalone + signals + RxJS; Reactive Forms; lazy feature routes; OnPush; strict TypeScript; component library per project (PrimeNG or Angular Material — detect, don't assume); Tailwind/SCSS per project; **ngx-translate with Arabic RTL as a first-class locale**; testing runner per project. No React. No new NgRx. No constructor data-loading. No bare subscriptions. No new dependency without my approval.

## Install
Same manual install as the generic pack: copy into `.angular-knowledge/` in the target repo, copy my host adapter to the repo root, run discovery, review `angular-knowledge.yaml`. See `docs/INSTALL.md`.

## Honest limits
Personal system, maintained for my workflow; the six host adapters are kept because I use multiple tools, and each still needs validation against its host's current version. No benchmark claims yet — the measurable checks in each skill are how quality is judged task by task.

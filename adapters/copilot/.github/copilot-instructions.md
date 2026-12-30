# Mohamed's Angular Playbook — GitHub Copilot

This project uses the Mohamed's Angular Playbook pack installed at `.angular-knowledge/`.

Before Angular work:
1. Read `.angular-knowledge/core/ALWAYS-ON.md`.
2. Read `.angular-knowledge/core/MOHAMED-PROFILE.md` (personal defaults and bans).
3. Classify the task tier using `.angular-knowledge/core/TASK-TIERS.md`.
4. Read `angular-knowledge.yaml` at the repo root if present; if missing or its fingerprint is stale, follow `.angular-knowledge/core/PROJECT-DISCOVERY.md` / the `angular-init` skill at the depth the tier requires.
5. Route through `.angular-knowledge/skills/angular-knowledge/SKILL.md` and load only the relevant task skills from `.angular-knowledge/skills/`.
6. For T2/T3 work follow `.angular-knowledge/workflows/feature-implementation.md` with the role definitions in `.angular-knowledge/agents/`; assign disjoint file ownership when delegating, integrate in a controlled order, and review the final diff independently. When subagents are unavailable, run the roles sequentially and say so — never claim separate agents ran when they did not.

Preserve existing project conventions and contracts. Do not add dependencies, introduce a new global store, or refactor unrelated code without explicit approval. Report measurable verification evidence: commands actually run and their results, checks not run and why, remaining risks.
If Copilot agent mode supports subagents in the current environment, use the role definitions in `.angular-knowledge/agents/`.

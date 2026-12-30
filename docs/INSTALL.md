# Installing Angular Knowledge into an Angular repo (manual)

There is no installer script yet (that is a later phase). Manual install takes a few minutes and is fully reversible: everything lives under `.angular-knowledge/` plus one entry-point file at the repo root.

## Steps
1. Copy this pack's `core/`, `skills/`, `agents/`, `workflows/`, `templates/`, `schemas/`, and `VERSION` into your Angular repo under `.angular-knowledge/`:
   ```text
   your-app/
   ├── .angular-knowledge/
   │   ├── core/  skills/  agents/  workflows/
   │   ├── templates/  schemas/  VERSION
   └── (entry point from step 2)
   ```
2. Copy your host's adapter entry point to the repo root:
   - Copilot: `adapters/copilot/.github/copilot-instructions.md` → `.github/copilot-instructions.md`
   - Claude Code: `adapters/claude/CLAUDE.md` → `CLAUDE.md`
   - Codex: `adapters/codex/AGENTS.md` → `AGENTS.md`
   - Cursor: `adapters/cursor/.cursor/rules/angular-knowledge.mdc` → `.cursor/rules/angular-knowledge.mdc`
   - Gemini CLI: `adapters/gemini/GEMINI.md` → `GEMINI.md`
   - OpenCode: `adapters/opencode/AGENTS.md` → `AGENTS.md`
   If the entry-point file already exists, merge: keep your content, add the Angular Knowledge section. Do not overwrite blindly.
3. Open the repo in your coding agent and ask:
   ```text
   Run Angular project discovery (see .angular-knowledge/core/PROJECT-DISCOVERY.md)
   and generate angular-knowledge.yaml from the template in
   .angular-knowledge/templates/. Do not modify application code.
   ```
4. Review the generated `angular-knowledge.yaml` yourself — especially `constraints.banned` and any `detect` values the agent could not resolve — before implementation work.
5. Commit `.angular-knowledge/`, the entry point, and `angular-knowledge.yaml` together so the whole team (and every agent) shares one contract.

## Updating
Copied packs go stale. Compare `.angular-knowledge/VERSION` with the source repo; to update, re-copy the pack folders (your `angular-knowledge.yaml` at repo root is yours and is not overwritten), then re-run discovery if the fingerprint or schema version changed.

## Uninstalling
Delete `.angular-knowledge/`, remove the Angular Knowledge section from the entry-point file, and delete `angular-knowledge.yaml`. Nothing in application code depends on the pack.

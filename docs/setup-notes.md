# Setup notes

Decisions about hooksmith's tooling and checks, the upkeep log, and gaps that are known but not yet fixed. Newest first.

## 2026-12-02: agent docs

- `AGENTS.md` (repo facts plus the synced shared rules, the only agent instruction file), `PRODUCT.md`, `docs/architecture.md` and this file follow Hawkeye's agent-files standard; `.tmp/` is git-ignored for worktrees. The architecture tree, eval pipeline and conventions that used to sit in `AGENTS.md` moved to `docs/architecture.md`.
- Skills are pinned per repo in `skills-lock.json` (develop, explorer, designer, design-reviewer, developer, code-reviewer, qa-tester, learner from `ugudlado/agent-skills`; `project-setup` from `ugudlado/hawkeye`). The repo's own `.claude/skills/release-prep` is tracked and untouched.
- Ran `bash tests/run-tests.sh` on the worktree: 100 of 100 pass.

## Known gaps (not filled on purpose)

- No CI: tests and releases are run by hand.
- No linter or formatter configured; `shellcheck` reports existing warnings (SC2034, SC2064, SC2207).
- `.claude/settings.json` and `.claude/profiles` are from the retired cc-profile (agentmemory) setup and may still enable the `agentmemory` plugin.
- `plugin.json` describes hooksmith as "compiled to native Claude Code hooks", which is the pre-2.0 model; the README describes the current runtime evaluator.

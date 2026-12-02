# Working on Hooksmith (for agents)

Hooksmith is a Claude Code plugin for declarative hook rules: you write YAML rules, and one universal evaluator (`hooksmith eval`, registered for every event in `hooks/hooks.json`) decides allow, deny, ask or add context at runtime. Pure bash with `jq` as the only external dependency, no compile step. Layout: `bin/hooksmith` (CLI), `lib/` (evaluator, core helpers, CLI subcommands), `packs/starter/` (installable rule pack), `skills/hooksmith/` (skill for writing rules), `examples/`, `tests/`. [README.md](README.md) is the user guide; read it before changing behaviour.

## Commands

| What | Command |
| --- | --- |
| Lint | None configured (`shellcheck` is installed locally and reports a few existing warnings) |
| Types | None |
| Tests | `bash tests/run-tests.sh` (custom runner, 100 tests; run it with the sandbox off, it needs filesystem access) |
| Build | None |
| Dev | `claude --plugin-dir <path to this checkout>`; `hooksmith list`, `hooksmith init`, `hooksmith pack <install\|update\|remove\|list>`, `hooksmith convert` |

## Read before you change

- **What it is for and its rules:** [PRODUCT.md](PRODUCT.md).
- **How it's built (layout, eval pipeline, conventions, scopes):** [docs/architecture.md](docs/architecture.md).
- **User guide, rule format, packs:** [README.md](README.md); the release history is [CHANGELOG.md](CHANGELOG.md).
- **Decisions, upkeep log and known gaps:** [docs/setup-notes.md](docs/setup-notes.md).
- **Design history:** `openspec/changes/` (`LEAN-HOOK-ENGINE`, `hooksmith-registry`).

## Rules

- There is no CI. Run `bash tests/run-tests.sh` yourself (all 100 must pass) before you push or merge. A new rule mechanism or decision type gets a fixture in `tests/fixtures/` and a test.
- Nothing runs from the main checkout unless you load it as a plugin (`--plugin-dir`). Don't edit the user's `~/.config/hooksmith/` rules or packs while testing; use a temp dir through the `USER_RULES_DIR`, `PROJECT_RULES_DIR` and `PACKS_DIR` overrides.
- Pure bash: `set -uo pipefail` in every script, POSIX ERE for regex (`[[:space:]]`, not `\s`), bash 3.2 compatible for the hook runtime (`lib/cli/convert.sh` is the one exception: it uses `declare -A`, so it needs bash 4+), and no dependency beyond `jq`.
- Releases: bump the version in `.claude-plugin/plugin.json`, add a `CHANGELOG.md` entry, and tag. The project skill `.claude/skills/release-prep` does this.
- Requires Claude Code v2.1.91 or later (plugin `bin/` on PATH).
- Gotchas:
  - `MAP_FILE` falls back to `TMPDIR` when `~/.config/hooksmith` isn't writable (sandbox compatibility).
  - A pack rule with the same name as a user or project rule is silently overridden, not evaluated.
  - `hooks.json` is static and registers `hooksmith eval` for all events; the map (`.hooksmith/.map.json`) decides which events have active rules.
  - In `run` rules with `deny: true`, the script's stdout becomes the deny reason.
  - Packs record their origin in `.packinfo`, which `hooksmith pack update` needs.

<!-- shared-rules:start v=246e2137 (synced from Hawkeye skills/project-setup/agent-files/shared-rules.md; edit it there) -->
## Shared rules (every project)

Every repo carries the same copy of this section, so each one works on its own without user-global instructions. Don't edit it here: change the source in Hawkeye (`skills/project-setup/agent-files/shared-rules.md`) and sync it to the repos with `pnpm agent-files`.

### Memory

- Shared memory is **Basic Memory** (MCP server `basic-memory`, project `memory`), used by Claude Code, Codex, pi and Hermes on every machine, so work can move between agents.
- Before starting, search it for this repo (`bm_search`, then `bm_read` or `bm_context`). Recent sessions from other agents are there.
- Save durable facts, decisions and preferences with `bm_write` into `<repo>/notes/` (the git repo's name; a worktree counts as its repo), or `global/notes/` when they aren't tied to one repo. Read first and update an existing note instead of adding a near-duplicate. Session notes are captured automatically; don't write them by hand.
- Decisions and known gaps about this repo's own setup also go in `docs/setup-notes.md`.

### Project docs

Every repo has the same docs, and `AGENTS.md` links them under **Read before you change**:

- `PRODUCT.md`: what the product is, who it's for, what it must and must never do. Product truth; read it before changing behaviour.
- `docs/architecture.md`: how it's built: layers and where code goes, data flow, storage, integrations, and the decisions behind them.
- `docs/setup-notes.md`: decisions about tooling, the upkeep log, known gaps.
- `README.md`: how a person runs it.

When a change alters what one of these says, update it in the same PR. Keep `AGENTS.md` to what an agent needs every session and link the rest.

### How work is done

- A change that ends in a PR follows the `develop` skill. The development skills (`explorer`, `designer`, `design-reviewer`, `developer`, `code-reviewer`, `qa-tester`, `learner`) live in `ugudlado/agent-skills` (`~/code/agent-skills`); improve them there, not in a copy.
- New projects, setup gaps, security reviews and upkeep (PR triage, green checks, branch cleanup) follow Hawkeye's `skills/project-setup` skill.
- Keep the main checkout on `main` with no uncommitted changes. Do branch work in a worktree inside the repo's own `.tmp/` folder (`git worktree add .tmp/<slug> -b <branch>`; `.tmp/` is git-ignored). Repo scratch files go in `.tmp/` too.
- Commit, push, open or merge a PR only when asked. Run the repo's checks (the Commands above) before calling a PR ready; when the repo has no CI, paste the local results in the PR.
- After a merge, delete the branch locally and on `origin`. When cleaning up, compare a branch's content with `main`: `git branch --merged` misses squash merges.
- The repo is self-sufficient: the rules, plugins and MCP servers it needs are declared in it (`AGENTS.md`, `.claude/settings.json`, `.mcp.json`), not in user-global config. `AGENTS.md` is the one instruction file every agent reads; there is no `CLAUDE.md`.
- Skills are installed per repo with `npx skills` and pinned in `skills-lock.json` (committed); `.agents/skills/` and the `.claude/skills/<name>` links are git-ignored. After cloning, and in each new `.tmp/<slug>` worktree (both folders are git-ignored), restore them with `npx -y skills@1.10.0 install -a claude-code codex -y`. Never install skills globally (`-g`).

### Working rules

- When a constraint is ambiguous (units, types, API shape), state your assumption before building.
- Before a destructive or scope-expanding change (deleting files or branches, changing tracked config), say why and check there isn't a smaller fix.
- Check versions, libraries and external APIs in their docs or on the web, not from memory. Before planning tests, check the test tooling is actually installed.
- Secrets are never printed, logged or committed. Keep `.env*` ignored and an `.env.example` instead.
- Flag a security issue outside the task's scope; don't fix it silently.
- If you don't know, say so and say how you'd find out.
- In a sandbox, `gh` and `git push` can fail with a TLS error (`x509: OSStatus -26276`), and tests that bind a local port fail when port binding is blocked. Re-run those outside the sandbox before calling it a bug.

### Communication

- Short by default, conclusions first. No filler. Don't play down technical risk.
- Disagree when you have a reason, and say how sure you are. When something is unclear, ask one focused question.

### Models

- **Opus drives**: it orchestrates, plans, scopes, integrates and makes the decisions.
- **Fable reviews**: plans before implementation, and code and PRs before merge.
- **Smaller models execute**: Sonnet by default, Haiku for mechanical edits, Opus for judgment-heavy execution (cross-cutting refactors, tricky merges, subtle debugging). The driver checks their result (runs the checks, reads the diff) before committing.
<!-- shared-rules:end -->

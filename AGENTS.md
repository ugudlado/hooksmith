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

<!-- shared-rules:start v=2a2a7c56 (synced from Hawkeye skills/project-setup/agent-files/shared-rules.md; edit it there) -->
## Shared rules (every project)

Every repo carries the same copy of this section: how this codebase is documented and changed. Don't edit it here: change the source in Hawkeye (`skills/project-setup/agent-files/shared-rules.md`) and sync it to the repos with `pnpm agent-files`.

### Project docs

Every repo has the same docs, and `AGENTS.md` links them under **Read before you change**:

- `PRODUCT.md`: what the product is, who it's for, what it must and must never do. Product truth; read it before changing behaviour.
- `docs/architecture.md`: how it's built: layers and where code goes, data flow, storage, integrations, and the decisions behind them.
- `docs/setup-notes.md`: decisions about tooling, the upkeep log, known gaps.
- `README.md`: how a person runs it.

When a change alters what one of these says, update it in the same PR. Keep `AGENTS.md` to what an agent needs every session and link the rest. `AGENTS.md` is the repo's only agent instruction file; there is no `CLAUDE.md`.

### Changing the code

- Keep the main checkout on `main` with no uncommitted changes. Do branch work in a worktree inside the repo's own `.tmp/` folder (`git worktree add .tmp/<slug> -b <branch>`; `.tmp/` is git-ignored).
- Commit, push, open or merge a PR only when asked. Run the repo's checks (the Commands above) before calling a PR ready; when the repo has no CI, paste the local results in the PR.
- After a merge, delete the branch locally and on `origin`. When cleaning up, compare a branch's content with `main`: `git branch --merged` misses squash merges.
- Secrets are never printed, logged or committed. Keep `.env*` ignored and an `.env.example` instead.
<!-- shared-rules:end -->

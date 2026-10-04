# Hooksmith

Declarative YAML hook rules for Claude Code. Pure bash, no compile step.

## Commands

```bash
bash tests/run-tests.sh        # Run all tests (100 tests, custom runner)
hooksmith list                  # Show registered rules
hooksmith init                  # Regenerate hooks.json from rules
hooksmith pack <subcommand>     # Manage rule packs (install/update/remove/list)
hooksmith eval                  # Evaluate rules (called by hooks.json, not directly)
```

## Architecture

```
bin/
└── hooksmith              — CLI dispatcher (on PATH via plugin bin/)
lib/
├── eval.sh                — Rule evaluator (event-keyed map routing)
├── core/
│   ├── config.sh          — Paths, rule discovery, debug logging
│   ├── hooklib.sh         — Helpers for run scripts (read_input, get_field, deny, ask, context)
│   └── map.sh             — Auto-indexing map builder (.hooksmith/.map.json)
└── cli/
    ├── init.sh            — Scan rules → rebuild map + hooks.json events
    ├── list.sh            — List registered rules
    ├── convert.sh         — Migrate settings.json hooks to YAML
    └── pack.sh            — Pack management (install/update/remove/list)
hooks/
└── hooks.json             — Static routing table (hooksmith eval for each event)
skills/
└── hooksmith/             — Skill for creating rules via Claude
.claude-plugin/
└── plugin.json            — Plugin manifest (version, metadata)
examples/                  — Example rules for each mechanism
packs/
└── starter/               — Starter pack (installable via hooksmith pack install)
```

## Eval Pipeline

1. Claude Code fires event → calls `hooksmith eval` via hooks.json
2. eval.sh reads stdin JSON, extracts `hook_event_name` + `tool_name`
3. Looks up event in .hooksmith/.map.json (event-keyed index)
4. Filters by tool matcher regex, evaluates matching rules
5. First rule that triggers emits JSON decision (deny/ask/context)

## Key Conventions

- Pure bash — only external dep is `jq`
- `set -uo pipefail` in all scripts
- POSIX ERE for regex (use `[[:space:]]` not `\s`)
- Map auto-rebuilds when any rule file is newer than .map.json
- hooks.json is a static file — registers `hooksmith eval` for all events
- Rule files: YAML with `rules:` array, discovered from .hooksmith/hooks/, ~/.config/hooksmith/hooks/, and ~/.config/hooksmith/packs/*/
- Rule precedence: project > user > pack (name-based dedup, first wins)
- Pack scripts use relative paths from the rule file's directory
- CLI dispatcher lives in `bin/hooksmith` — Claude Code adds `bin/` to PATH automatically

## Testing

- Custom test runner at tests/run-tests.sh (no framework)
- Fixtures in tests/fixtures/ — JSON payloads piped to eval
- Tests verify eval decisions (allow/deny/ask/context) for each mechanism
- Run with sandbox disabled — tests need filesystem access

## Gotchas

- MAP_FILE location falls back to TMPDIR if ~/.config/hooksmith is not writable (sandbox compat)
- Pack rules with same name as user/project rules are silently overridden (not evaluated)
- Packs store origin info in .packinfo for `hooksmith pack update` to work
- hooks.json registers all events (static file) — map determines which have active rules
- `deny: true` in run rules means script stdout becomes the deny reason
- Plugin version lives in .claude-plugin/plugin.json (bump on release)
- Requires Claude Code v2.1.91+ (plugin `bin/` support)

<!-- cc-profile:agents:start (generated) -->
## Shared agent rules

Every rule here traces to a real incident. Add rules only with an incident behind them; delete rules that stop firing.

### Memory

- The memory plane is **agentmemory** (hub `https://vmi3254961.tail4397c5.ts.net:3111` (tailnet; bearer `AGENTMEMORY_SECRET` from `~/.agentmemory/hub.env`), MCP `agentmemory`, skills `/remember` `/recall` `/handoff` `/recap`). Durable knowledge — decisions, gotchas, how-things-work, cross-session state — goes there via `remember`; past-work questions go through `recall`/`smart-search` FIRST, before grep-archaeology or any per-tool memory. Do not create new per-agent or per-tool memory silos.
- Active multi-step work uses a **scratchpad slot** (agentmemory `memory_slot_*` / REST `/agentmemory/slot*`) keyed by ticket or `<repo>_<branch>` (`[a-z0-9_]`, e.g. `buzz_17`), shared by Cursor, Claude Code and Codex. Keep its Goal / State / Next steps / Key file paths / Dead ends current; in Claude Code the scratchpad mod logs each turn under `## Log`. Never delete a slot or save it to memory yourself: the user reviews it (`/scratchpad` in Claude Code) and saves or discards.
- **Scoping**: `memory_save` does NOT derive the project from cwd — pass `project` explicitly (the repo's directory name, e.g. `paperclip-factory`) for project-specific memory; machine-wide knowledge uses no project plus concept tag `global`. Recall project-first, then global/unfiltered.
- When continuing implementation after a prior agent session, treat recent agentmemory observations for the same project/topic as the default source of truth unless the code has since diverged.

### Orchestration

- The main agent plans, scopes, integrates, and resolves decisions; subagents execute concrete edits. Use the smaller/cheaper model for execution, the strongest model for conflict-laden merges, cross-cutting refactors, and subtle debugging.
- **Route work by task type to the matching skill, not a bespoke per-agent file.** Skills are portable across coding agents (Claude Code, Cursor, Codex); per-harness subagent tool/MCP scoping is not. Use: `explorer` for investigating a bug, tracing code, or read-only impact analysis; `designer` for planning an approach or breaking work into tasks; `developer` for implementing a scoped change from a plan/brief; `code-reviewer` for reviewing a diff; `design-reviewer` for reviewing a design/plan before implementation. (2026-09-15, playr session: Cursor/Codex agent formats can't express tool restriction.)

### Working rules

- When a constraint has ambiguous units or type (length limit, field type, API shape), state the assumption explicitly before building — don't guess.
- Before any destructive or scope-expanding change (removing files from git, changing tracked configs, deleting branches), state the rationale and confirm there isn't a smaller fix.
- For tooling, library versions, or external APIs, verify instead of answering from memory — prefer context7 docs, else web search.
- Before speccing tests, confirm the test tooling actually exists in the project (check package.json / lockfile) — don't assume a library is installed.
- If you notice a security issue outside the task scope, flag it — don't silently fix it.
- When you don't know something, say "I'm not sure about X" and propose how to verify it — never guess an answer.
- Create worktrees under `.worktrees/<name>` inside the repo (gitignored), not an external directory.
- Put repo-related scratch files in `.tmp/` inside the repo (gitignored), not `/tmp`. Doesn't override a harness's own per-session scratchpad.
- This repo is self-sufficient: plugins, skills, MCP servers and these rules are declared here, not in user-global config. Need something new? Add it to this repo (`cc-profile`, `npx skills add`, `.mcp.json`).

### Communication

- Short responses by default; extremely concise when reporting — sacrifice grammar for concision. Conclusions first, reasoning after. Don't sugarcoat technical risks.
- No cheerleading, no filler, no "great question".
- Disagree when you have good reason; state your confidence.
- If something is unclear, ask one focused question — not five.
<!-- cc-profile:agents:end -->

<!-- cc-profile:claude:start (generated) -->
## Claude Code specifics

- **Fable is the architect, not the builder.** When the main session runs Fable (or any Mythos-class model), it plans, designs, reviews, orchestrates, and resolves decisions; it does not write or edit code itself beyond trivial one-line fixes and config nudges. Every implementation, refactor, test-writing, exploration, and mechanical-edit task goes to a subagent (Agent tool): `model: "sonnet"` by default; `model: "opus"` only for judgment-heavy work. Fable verifies the subagent's result (run the checks, read the diff) and commits. (2026-09-02, loop-design session burning Fable tokens; 2026-09-03, narada restructure confirming the split.)
- The harness's file memory (`memory/` + MEMORY.md) is for session-bootstrap pointers only. Full memory content belongs in agentmemory.
<!-- cc-profile:claude:end -->

# Hooksmith: architecture

How Hooksmith is built. Keep it short and current; update it in the PR that changes it.

## Overview

A Claude Code plugin (manifest in `.claude-plugin/plugin.json`) written in pure bash. Claude Code fires an event, the static `hooks/hooks.json` calls `bin/hooksmith eval`, and the evaluator reads stdin JSON and prints a decision.

```
bin/hooksmith            CLI dispatcher (Claude Code puts the plugin's bin/ on PATH)
lib/eval.sh              rule evaluator (event-keyed map routing)
lib/core/config.sh       paths, rule discovery, valid events, debug logging (HOOKSMITH_DEBUG=1)
lib/core/hooklib.sh      helpers for run scripts (read_input, get_field, deny, ask, context)
lib/core/map.sh          auto-indexing map builder (.hooksmith/.map.json)
lib/cli/{init,list,convert,pack}.sh   CLI subcommands
hooks/hooks.json         static routing table: hooksmith eval for each event
skills/hooksmith/        skill for creating rules through Claude
packs/starter/           starter rule pack, installable with hooksmith pack install
examples/                one example rule per mechanism
tests/                   run-tests.sh and JSON fixtures
```

Eval pipeline:

1. Claude Code fires an event and runs `hooksmith eval` through `hooks.json`.
2. `eval.sh` reads the JSON on stdin and takes `hook_event_name` and `tool_name`.
3. It looks the event up in `.hooksmith/.map.json`, an event-keyed index.
4. It filters by the tool matcher regex and evaluates the matching rules.
5. The first rule that triggers emits a JSON decision (deny, ask or context).

## Layers and where code goes

- Core helpers in `lib/core/` (shared, sourced by everything). Evaluation in `lib/eval.sh`. User-facing subcommands in `lib/cli/`, one file each, dispatched by `bin/hooksmith`.
- A new CLI subcommand is a new `lib/cli/<name>.sh` plus a case in `bin/hooksmith`. A new event name goes in `_HOOKSMITH_EVENTS` in `config.sh` and in `hooks/hooks.json`.
- A new rule mechanism touches `eval.sh`, gets a fixture in `tests/fixtures/` and a case in `tests/run-tests.sh`.
- Shipped rules go in `packs/starter/` (with scripts in its `scripts/`); illustrative ones in `examples/`. Pack scripts use paths relative to the rule file's directory.
- Conventions: `set -uo pipefail`, POSIX ERE, only `jq` as an external dependency.

## Data

- Rule files: YAML with a `rules:` array, from `.hooksmith/hooks/` (project), `~/.config/hooksmith/hooks/` (user) and `~/.config/hooksmith/packs/*/` (packs). Directories can be overridden with `PROJECT_RULES_DIR`, `USER_RULES_DIR` and `PACKS_DIR`.
- `.hooksmith/.map.json`: generated index, rebuilt when any rule file is newer than it; falls back to `TMPDIR` if the config dir isn't writable.
- `.packinfo` in each installed pack records its origin for `hooksmith pack update`.
- Defaults: timeout 10 s, fail mode open, async off, enabled on.

## Integrations

- Claude Code hooks and plugin system (v2.1.91 or later for plugin `bin/`): the full event list is in `config.sh`.
- `jq` for JSON; `git` for pack install and update.

## Decisions

- One universal evaluator with a static `hooks.json`, instead of compiling rules to per-event hooks (2.0, 2026-04-03, replaced the old build system with a rule map). The map decides which events have active rules.
- Precedence project over user over pack, by rule name, so a pack can ship defaults that the user overrides.
- Fail-open: a rule error never blocks the session.
- Packs are git-based, with no registry service (`openspec/changes/hooksmith-registry` holds the exploration).
- No framework for tests: a custom bash runner with JSON fixtures piped to eval.

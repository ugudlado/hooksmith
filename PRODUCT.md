# Hooksmith: product

What Hooksmith is, who it's for and the rules it must keep. Facts come from the README unless marked inferred.

## What it does

A Claude Code plugin that turns hook behaviour into declarative YAML rules. Instead of hand-wiring hooks in `settings.json`, a user drops a rule file in `~/.config/hooksmith/hooks/` (or a project's `.hooksmith/hooks/`) and hooksmith evaluates it at runtime. Three mechanisms: `match` (a POSIX ERE test on a field), `run` (a bash script) and `prompt` (inject guidance for Claude to reason about). The first rule that triggers emits the decision (deny, ask or context). Rule packs, such as the bundled starter pack with safety guards, can be installed from any git repo.

## Users

- Claude Code users, starting with the owner, who want guardrails and automation on tool calls, prompts and session events without writing hook plumbing (inferred).
- Rule authors, who use the `hooksmith` skill ("create a hook rule") and the `examples/` directory.

## Must

- Evaluate every registered event through one evaluator, and stay fail-open by default (a broken rule must not block Claude Code).
- Discover rules from project, user and pack tiers, with project over user over pack precedence by rule name, and let a project rule with `enabled: false` disable a lower one.
- Run on plain bash with only `jq` installed, and work in a sandbox (the map falls back to `TMPDIR`).
- Rebuild its routing index automatically when a rule file changes.
- Let packs be installed, updated and removed from git without touching user rules.

## Must not

- Require a compile or build step.
- Silently change user rules: pack rules never overwrite a user's, and conversion from `settings.json` is a dry run unless `--apply` is given.
- Add runtime dependencies beyond `jq` and bash (inferred from the README).
- Block a session on a hook failure by default (fail-open).

## Not now

- A hosted rule registry: `openspec/changes/hooksmith-registry` explores it, but only git-based packs exist today (inferred).
- Anything beyond Claude Code's hook events.

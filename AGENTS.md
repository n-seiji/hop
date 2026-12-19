# AGENTS.md

`hop` — a git worktree manager.
The source of truth for design is [docs/design.md](docs/design.md). Read it
before implementing anything.

- **The source of truth for the published skill is `plugins/hop/skills/`**
  (the Codex plugin installer doesn't expand symlinks, so the real files live
  on the plugin side). The `skills/` symlink at the repo root exists only for
  discoverability. Keep the plugin installable from both Claude Code and
  Codex (`plugins/hop/.claude-plugin/plugin.json` +
  `plugins/hop/.codex-plugin/plugin.json`).
- **Development-only rules/skills** live under `.claude/`. Never include them
  in distributed artifacts.

## Architecture Constraints (violating PRs are rejected)

Dependencies flow in one direction only, onion-style:
`cli.ts/render.ts → commands → infra → domain` (`commands` may depend on both
`infra` and `domain`). `domain` is the innermost layer with zero external
dependencies so that its decision logic (worktree classification, sanitizing,
garbage detection, etc.) keeps being unit-testable on its own even as the
CLI's I/O or command structure changes. `infra` is the sole gateway to
subprocess/fs so that git/fs call conventions (spawn with an argv array,
never string concatenation) stay confined to one place and can be swapped
out behind ports in tests. `commands` never render so that changing the
output format (plain/JSON) can never leak into the decision logic.

- `domain/` contains only pure functions. It must not import external
  dependencies (subprocess / fs / TTY / clock / random / Node built-ins).
- Never call subprocess/fs directly outside `infra/`. Subprocess calls use
  `node:child_process` (so both the npm/Node build and the compiled Bun
  binary work).
- `commands/` never render; they return a structured `Result`.
- The CLI contract (stdout / JSON schema / exit codes) follows the
  definitions in docs/design.md — any change must come with a matching
  update to the design document.

`.oxlintrc.json` enforces the import direction per layer
(`no-restricted-imports`), the ban on Node built-ins in `domain/`
(`import/no-nodejs-modules`), the ban on `any`, the ban on calling `console`
directly, and circular imports. It does not enforce "no subprocess/fs
outside `infra/`" (only `domain/` is checked), and the ban on `commands/`
importing each other is a hand-written list of files in `.oxlintrc.json`, so
a new file in `commands/` is not covered until it is added there.

## Safety Rules for Destructive Operations

`hop` treats every worktree it can see — managed or external, regardless
of who created it — as a valid target for moving, deleting, or swapping
out of root. Being `external` is not by itself a reason to refuse
mutation. The safety net that makes this workable is the most important
safety rule:

- Refuse a dirty worktree (overridable with `--force`).
- Always refuse a worktree git itself reports as locked, `--force` or not
  (hop never removes a lock itself).
- Deleting an external worktree from the picker or via Ctrl+X always
  requires a y/N confirmation.
- `hop clean`'s automatic candidates are managed worktrees only (external
  ones are never auto-deleted).
- Every mutation acquires the repo lock, then re-validates before acting.

Any change touching destructive operations must re-read "The 3 worktree
categories" and "CLI contract" in docs/design.md.

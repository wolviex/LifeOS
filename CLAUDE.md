# CLAUDE.md

@.claude/multi-agent.md

This fork packages LifeOS as a native OpenClaw plugin. `.claude/multi-agent.md`, imported above, defines the workflow: roles, the review gate, and git rules. Keep repo-specific rules here.

## Repository layout

- `openclaw/`: the OpenClaw plugin (`openclaw.plugin.json`, `package.json`, `src/`, `skills/`, `templates/`). All new code goes here.
- `legacy/`: upstream LifeOS components that depend on Claude Code, macOS, or Pulse, moved here with `git mv` for reference. They are not loaded by the plugin.
- `LifeOS/`, `Releases/`, `README.md`, and the rest of the upstream tree: kept as upstream ships them, so merges from upstream stay clean.

## Rules

- Never edit files under `LifeOS/` or `legacy/`. The only allowed change there is a pure `git mv` from `LifeOS/` to `legacy/`, with no content changes in the same commit.
- Ported skills and templates are copies under `openclaw/`. The upstream originals stay where they are.
- No runtime dependency on `~/.claude`, Claude Code hook schemas, Bun, macOS binaries (`osascript`, `say`, `afplay`, `launchctl`), iMessage, Kitty, or Pulse. Paths come from plugin config, never `homedir()`.
- The plugin runs headless on Linux in Docker as UID 1001 with a persistent `/data` volume. Never write outside the configured data directories.
- Every behaviour choice with more than one viable option goes behind a `configSchema` flag in `openclaw/openclaw.plugin.json` instead of being hardcoded.
- Never commit personal TELOS or memory content. `openclaw/templates/` holds placeholders only.

## Required checks

Run from `openclaw/` unless noted. If `openclaw/node_modules` is missing, run `npm install` there once first.

- For any change under `openclaw/`: `npm run typecheck`, `npm test`, and `npm run validate` (validates `openclaw.plugin.json` and every `skills/*/SKILL.md` frontmatter). Before the scaffold task creates these scripts, the scaffold task's own brief lists its checks.
- For every changed `.js` or `.mjs` file: `node --check <file>`.
- For every changed `.sh` file: `bash -n <file>`.
- For every changed `.json` file: `node -e "JSON.parse(require('fs').readFileSync(process.argv[1],'utf8'))" <file>`.
- For moves into `legacy/` (from the repo root): `git diff --cached -M --summary` shows only `rename ... (100%)` lines.
- From the repo root, `grep -rnE '~/\.claude|osascript|launchctl|homedir\(\)' openclaw/src openclaw/skills openclaw/templates` prints nothing.

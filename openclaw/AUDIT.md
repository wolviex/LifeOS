# LifeOS repository audit (OpenClaw plugin port)

Date: 2026-11-28. Branch: `ccr-51df7b55-y4wrnm`. Subject: the upstream LifeOS tree as it stands at HEAD, read in place. Nothing under `LifeOS/` or `legacy/` was edited or moved while writing this audit. This document is the input to the Phase 2 move tasks and the Phase 4 port tasks in `openclaw/PLAN.md`.

Paths in the tables are relative to `LifeOS/` unless a row says it is at the repo root.

## Summary

- Inventory: 196 rows (9 top-level, 13 `install/` items, 33 `install/LIFEOS/` entries, 39 `install/USER/` entries, 98 `install/skills/` entries, 4 repo-root items).
- Verdicts: 48 legacy (9 top-level, 12 `install/` items, 27 `install/LIFEOS/` entries), 141 leave, 7 port.
- Legacy moves: 44 pure-rename pairs in three batches. Batch A is 195 files, Batch B 45 files, Batch C 1714 files (see Phase 2 move list).
- Port (copy only, Phase 4): 7 skills and the USER/TELOS templates.
- Skill count: `install/skills/` holds 97 skill directories and one file, `install/skills/CLAUDE.md`. The brief's "98 skills" is these 98 entries. The 97 directories each have a row, and the file has its own row.
- Corrections to the provisional verdicts are listed under "Verdict rules". The largest is that 16 `install/LIFEOS/` directories with Bun TypeScript tools are legacy, not only the 11 named provisionally.

## Method

- Date of the survey: 2026-11-28.
- Flag regex (exact, applied with `grep -rlIE` per component):

  `~/\.claude|\.claude/|CLAUDE_PROJECT_DIR|hook_event|PreToolUse|PostToolUse|UserPromptSubmit|\bbun\b|osascript|afplay|\bsay\b|launchctl|iMessage|imsg|kitty|Kitty|Pulse|PULSE|homedir\(\)`

- Counts are files matched per component, not lines. `-I` skips binary files. Single files count as one file. The Evidence column gives `N of F file(s) match`, where F is the number of files in the component.
- Depends on is built from category counts:
  - Claude Code hooks: `hook_event|PreToolUse|PostToolUse|UserPromptSubmit|CLAUDE_PROJECT_DIR`.
  - ~/.claude: `~/\.claude|\.claude/`, plus `homedir\(\)`, because `homedir()` resolves the config root in code and the plugin must not do that.
  - Bun: `\bbun\b`.
  - macOS binaries: `osascript|afplay|launchctl|/usr/bin/say|say -v`. The flag regex also matches `\bsay\b`, but that word is mostly the English verb ("say whether"), so the Depends column uses this narrower pattern. The Evidence column still shows the full flag-regex figure.
  - iMessage: `iMessage|imsg`. Kitty: `kitty|Kitty`. Pulse: `Pulse|PULSE`.
- A "none" was grep-verified: the flag regex matched zero files in that component (Evidence says `grep-verified: 0 of F file(s)`). Where the flag regex matched only prose, the row says `none (prose-only matches)` and gives the counts.
- Matches in user content, documentation and skill prose are text references, not runtime use. The verdict rules decide whether they matter.
- USER/ rows are described from directory and file names and listings. Those files were not read in full.
- The counts came from throwaway read-only scripts in `/tmp/claude-0/-home-user-LifeOS/496ace2b-a3c1-52a6-91b2-422f61b7b9b9/scratchpad/` (`survey.sh`, `gen_tables.sh`, `gen_md.sh`). They are not committed.
- Batch file counts are `git ls-tree -r HEAD --name-only <sources> | wc -l`, so they count tracked files at HEAD.

## Component inventory

### a. Top-level (`LifeOS/`)

| Path | What it is | Depends on | Evidence | Verdict | Target path |
|---|---|---|---|---|---|
| GETTING-STARTED.md | Upstream install guide for the Claude Code layout; runs `bun <configRoot>/LIFEOS/TOOLS/Doctor.ts` and Pulse checks | Bun, Kitty, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 1, Pulse 1 | legacy | legacy/GETTING-STARTED.md |
| INSTALL.md | Upstream install instructions for the Claude Code harness | ~/.claude, Bun, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 1 | legacy | legacy/INSTALL.md |
| SKILL.md | Top-level LifeOS skill entry with Bun and Pulse commands | ~/.claude, Bun, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 1 | legacy | legacy/SKILL.md |
| Setup.md | Setup status page; runs `bun ... PulseHealth.ts audit` | Bun, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 1 | legacy | legacy/Setup.md |
| Intents/ | Five LifeOS intents (Interview, Report, Setup, Uninstall, Update) that call Bun tools | ~/.claude, Bun, macOS binaries, Kitty, Pulse | grep: 5 of 5 file(s) match; hooks 0, ~/.claude 2, homedir() 0, Bun 5, macOS 3, iMessage 0, Kitty 1, Pulse 3 | legacy | legacy/Intents/ |
| References/ | Reference note HermesSidecar.md (Hermes install and verification) | Bun | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/References/ |
| Tools/ | Bun/TS installer tools (InstallAll, DeployCore, Doctor-style steps, OverlaySystem, Redact and others) | Claude Code hooks, ~/.claude, Bun, macOS binaries, Kitty, Pulse | grep: 32 of 34 file(s) match; hooks 1, ~/.claude 11, homedir() 19, Bun 27, macOS 1, iMessage 0, Kitty 1, Pulse 12 | legacy | legacy/Tools/ |
| Tools/lib | Shared helper modules for the Tools/ installer scripts | ~/.claude, Bun, Pulse | grep: 4 of 6 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 2 | legacy | legacy/Tools/lib (moves with Tools/) |
| Workflows/ | Workflow intent Update.md that runs `bun Tools/InstallAll.ts` | Bun | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/Workflows/ |

### b. `install/` items

| Path | What it is | Depends on | Evidence | Verdict | Target path |
|---|---|---|---|---|---|
| install/CLAUDE.template.md | Template for the Claude Code CLAUDE.md routing table | ~/.claude, Bun, iMessage, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 1, Kitty 0, Pulse 1 | legacy | legacy/install/CLAUDE.template.md |
| install/RETIREMENTS.json | Data: list of removed upstream paths that OverlaySystem.ts reads on each update | Bun, iMessage, Kitty, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 1, Kitty 1, Pulse 1 | leave | stays in place (install/RETIREMENTS.json) |
| install/install.sh | Bash installer; checks prerequisites and offers to install bun | ~/.claude, Bun | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/install.sh |
| install/package.json | Bun runtime manifest (dependency: yaml) for hooks and LIFEOS/TOOLS | Bun | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/package.json |
| install/settings.system.json | Claude Code settings template (LIFEOS_DIR under ~/.claude, Bun permission rules) | ~/.claude, Bun, macOS binaries | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 1, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/settings.system.json |
| install/settings.enhancements.json | Claude Code settings enhancements (hook-related entries, bun inference commands) | Claude Code hooks, ~/.claude, Bun, Pulse | grep: 1 of 1 file(s) match; hooks 1, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 1 | legacy | legacy/install/settings.enhancements.json |
| install/hooks/ | Claude Code hook layer: *.hook.ts files, hooks.json, lib/ and handlers/ | Claude Code hooks, ~/.claude, Bun, macOS binaries, iMessage, Kitty, Pulse | grep: 108 of 138 file(s) match; hooks 50, ~/.claude 21, homedir() 21, Bun 72, macOS 3, iMessage 11, Kitty 19, Pulse 25 | legacy | legacy/install/hooks/ |
| install/hooks/lib | Helper modules for the hooks | Claude Code hooks, ~/.claude, Bun, macOS binaries, iMessage, Kitty, Pulse | grep: 48 of 77 file(s) match; hooks 17, ~/.claude 8, homedir() 11, Bun 15, macOS 2, iMessage 1, Kitty 9, Pulse 10 | legacy | legacy/install/hooks/lib (moves with hooks/) |
| install/hooks/handlers | Handler modules for the hooks | Claude Code hooks, ~/.claude, Bun, iMessage, Kitty, Pulse | grep: 8 of 9 file(s) match; hooks 2, ~/.claude 1, homedir() 0, Bun 5, macOS 0, iMessage 1, Kitty 1, Pulse 3 | legacy | legacy/install/hooks/handlers (moves with hooks/) |
| install/hooks/hooks.json | Claude Code hook registration file | Claude Code hooks, ~/.claude, Bun, Kitty | grep: 1 of 1 file(s) match; hooks 1, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 1, Pulse 0 | legacy | legacy/install/hooks/hooks.json (moves with hooks/) |
| install/commands/ | Claude Code slash-command definitions (*.md) | ~/.claude, Bun, Kitty, Pulse | grep: 19 of 34 file(s) match; hooks 0, ~/.claude 11, homedir() 0, Bun 8, macOS 0, iMessage 0, Kitty 1, Pulse 1 | legacy | legacy/install/commands/ |
| install/agents/ | Claude Code subagent definitions (*.md, 13 files) | ~/.claude, Bun, Pulse | grep: 11 of 13 file(s) match; hooks 0, ~/.claude 9, homedir() 0, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 2 | legacy | legacy/install/agents/ |
| install/workflows/ | Workflows v2 scripts (Analyze, CriticPanel, Hello, ResearchFanout, UpgradeFanout) | none (prose-only matches) | grep: 2 of 5 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/workflows/ |

### c. `install/LIFEOS/` (every subdirectory and top-level file)

| Path | What it is | Depends on | Evidence | Verdict | Target path |
|---|---|---|---|---|---|
| install/LIFEOS/ALGORITHM/ | Algorithm doctrine: v8.45.0.md (completion criteria source), loop guides, LATEST, archive | Claude Code hooks, ~/.claude, Bun, Kitty, Pulse | grep: 9 of 15 file(s) match; hooks 2, ~/.claude 4, homedir() 0, Bun 3, macOS 0, iMessage 0, Kitty 1, Pulse 7 | leave | stays in place |
| install/LIFEOS/AS3/ | Bun probe script (Probes.ts) for source health | Bun | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/LIFEOS/AS3/ |
| install/LIFEOS/ASSAY/ | Bun/TS eval bake-off and report tools (Registry, Report, UseCaseBakeoff) | Claude Code hooks, ~/.claude, Bun, Pulse | grep: 18 of 26 file(s) match; hooks 1, ~/.claude 1, homedir() 2, Bun 15, macOS 0, iMessage 0, Kitty 0, Pulse 1 | legacy | legacy/install/LIFEOS/ASSAY/ |
| install/LIFEOS/ATLAS/ | Bun/TS observer with launchd installer (InstallAtlas.ts) and plist template | Claude Code hooks, ~/.claude, Bun, macOS binaries, Pulse | grep: 18 of 21 file(s) match; hooks 1, ~/.claude 10, homedir() 10, Bun 7, macOS 2, iMessage 0, Kitty 0, Pulse 5 | legacy | legacy/install/LIFEOS/ATLAS/ |
| install/LIFEOS/CENSVS/ | Bun/TS situational census library and CLI (index.ts, ids.ts, sources/) | ~/.claude, Bun | grep: 9 of 23 file(s) match; hooks 0, ~/.claude 1, homedir() 1, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/LIFEOS/CENSVS/ |
| install/LIFEOS/CODEX/ | Bun/TS mount that makes a Codex CLI home mirror this install (Mount.ts) | Claude Code hooks, ~/.claude, Bun, Kitty, Pulse | grep: 5 of 6 file(s) match; hooks 2, ~/.claude 1, homedir() 4, Bun 4, macOS 0, iMessage 0, Kitty 1, Pulse 2 | legacy | legacy/install/LIFEOS/CODEX/ |
| install/LIFEOS/CORTEX_INDEX_POLICY.json | Data: index policy JSON for CORTEX | none | grep-verified: 0 of 1 file(s) match the full regex | leave | stays in place |
| install/LIFEOS/DICTATION/ | Dictation.ts (Bun) check and run commands for macOS dictation | ~/.claude, Bun, macOS binaries | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 1, Bun 1, macOS 1, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/LIFEOS/DICTATION/ |
| install/LIFEOS/DOCUMENTATION/ | Upstream documentation tree (architecture, subsystem docs, Hermes, Hooks and others) | Claude Code hooks, ~/.claude, Bun, macOS binaries, iMessage, Kitty, Pulse | grep: 108 of 118 file(s) match; hooks 21, ~/.claude 54, homedir() 2, Bun 82, macOS 12, iMessage 16, Kitty 24, Pulse 65 | leave | stays in place (content ported by copy only) |
| install/LIFEOS/ERRATA/ | Bun/TS complaint ledger (Errata.ts add, list, triage, report) | Claude Code hooks, ~/.claude, Bun, Pulse | grep: 24 of 30 file(s) match; hooks 2, ~/.claude 1, homedir() 4, Bun 20, macOS 0, iMessage 0, Kitty 0, Pulse 2 | legacy | legacy/install/LIFEOS/ERRATA/ |
| install/LIFEOS/EVIDENCE/ | Bun/TS project evidence builder (Project.ts build) | Bun | grep: 9 of 11 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 9, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/LIFEOS/EVIDENCE/ |
| install/LIFEOS/HERMES/ | Bun/TS Hermes sidecar observability (health, triage, cron, logs) | ~/.claude, Bun, macOS binaries, iMessage, Pulse | grep: 11 of 15 file(s) match; hooks 0, ~/.claude 2, homedir() 9, Bun 9, macOS 2, iMessage 4, Kitty 0, Pulse 4 | legacy | legacy/install/LIFEOS/HERMES/ |
| install/LIFEOS/IDEALSTATE/ | Bun/TS ideal-state CLI (IdealState.ts rows, pursuit, reconcile, gap) | ~/.claude, Bun, Pulse | grep: 8 of 12 file(s) match; hooks 0, ~/.claude 0, homedir() 1, Bun 6, macOS 0, iMessage 0, Kitty 0, Pulse 3 | legacy | legacy/install/LIFEOS/IDEALSTATE/ |
| install/LIFEOS/LIFEOS_StatusLine.sh | Bash entry point for the status line; execs the Bun renderer | Bun | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/LIFEOS/LIFEOS_StatusLine.sh |
| install/LIFEOS/LIFEOS_SYSTEM_PROMPT.md | Assistant system-prompt text; refers to hook-fed blocks, ~/.claude and Pulse | ~/.claude, Bun, iMessage, Kitty, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 1, Kitty 1, Pulse 1 | leave | stays in place (content) |
| install/LIFEOS/LOCATION/ | Bun/TS location reader and writer (Location.ts, Here.ts) | Bun, Pulse | grep: 1 of 2 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 1 | legacy | legacy/install/LIFEOS/LOCATION/ |
| install/LIFEOS/MAESTRO/ | Bun front door (claude.ts) launched by Maestro | ~/.claude, Bun | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 1, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/LIFEOS/MAESTRO/ |
| install/LIFEOS/PEOPLE/ | Bun/TS people identity and query tools, plist template | ~/.claude, Bun, macOS binaries, iMessage | grep: 17 of 21 file(s) match; hooks 0, ~/.claude 2, homedir() 2, Bun 16, macOS 2, iMessage 3, Kitty 0, Pulse 0 | legacy | legacy/install/LIFEOS/PEOPLE/ |
| install/LIFEOS/PULSE/ | Pulse life-dashboard service (Bun/TS, shell and plist files) | Claude Code hooks, ~/.claude, Bun, macOS binaries, iMessage, Kitty, Pulse | grep: 382 of 638 file(s) match; hooks 17, ~/.claude 66, homedir() 61, Bun 100, macOS 22, iMessage 3, Kitty 21, Pulse 311 | legacy | legacy/install/LIFEOS/PULSE/ |
| install/LIFEOS/RELAY/ | Relay messaging service (Bun/TS, plist) | Claude Code hooks, ~/.claude, Bun, macOS binaries, iMessage, Pulse | grep: 53 of 69 file(s) match; hooks 1, ~/.claude 13, homedir() 13, Bun 35, macOS 2, iMessage 17, Kitty 0, Pulse 4 | legacy | legacy/install/LIFEOS/RELAY/ |
| install/LIFEOS/REVIEW/ | Bun/TS review pass (Review.ts daily, weekly, monthly) | ~/.claude, Bun, Pulse | grep: 5 of 10 file(s) match; hooks 0, ~/.claude 2, homedir() 1, Bun 4, macOS 0, iMessage 0, Kitty 0, Pulse 1 | legacy | legacy/install/LIFEOS/REVIEW/ |
| install/LIFEOS/RINGS/ | Bun/TS ring policy validator (Rings.ts) with ring YAML templates | Bun | grep: 1 of 6 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/LIFEOS/RINGS/ |
| install/LIFEOS/ROUTER/ | Bun/TS routing and eval tools (Shape.ts, EvalRoute.ts) | Claude Code hooks, ~/.claude, Bun | grep: 15 of 29 file(s) match; hooks 1, ~/.claude 1, homedir() 0, Bun 13, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/LIFEOS/ROUTER/ |
| install/LIFEOS/RULES/ | Rule documents: Philosophy.md, SelfHealing.md, Verification.md | ~/.claude, Bun, Pulse | grep: 2 of 3 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 2, macOS 0, iMessage 0, Kitty 0, Pulse 2 | leave | stays in place (content) |
| install/LIFEOS/SETUP/ | SetupManifest.json (setup manifest data) | Bun, iMessage, Kitty, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 1, Kitty 1, Pulse 1 | legacy | legacy/install/LIFEOS/SETUP/ |
| install/LIFEOS/SOCRATES/ | Bun/TS Socrates registry and router, launchd plist | ~/.claude, Bun, macOS binaries, Pulse | grep: 20 of 26 file(s) match; hooks 0, ~/.claude 2, homedir() 15, Bun 11, macOS 2, iMessage 0, Kitty 0, Pulse 5 | legacy | legacy/install/LIFEOS/SOCRATES/ |
| install/LIFEOS/STATUSLINE/ | Bun status-line renderer (Render.ts and modules) with README | ~/.claude, Bun, Kitty | grep: 9 of 57 file(s) match; hooks 0, ~/.claude 1, homedir() 3, Bun 3, macOS 0, iMessage 0, Kitty 2, Pulse 0 | legacy | legacy/install/LIFEOS/STATUSLINE/ |
| install/LIFEOS/STATVS/ | STATVS append-only state record: Bun CLI and library | Claude Code hooks, ~/.claude, Bun | grep: 36 of 67 file(s) match; hooks 3, ~/.claude 6, homedir() 7, Bun 27, macOS 0, iMessage 0, Kitty 0, Pulse 0 | legacy | legacy/install/LIFEOS/STATVS/ |
| install/LIFEOS/TOOLS/ | Bun/TS tool suite shared by hooks, skills and services | Claude Code hooks, ~/.claude, Bun, macOS binaries, iMessage, Kitty, Pulse | grep: 392 of 476 file(s) match; hooks 14, ~/.claude 144, homedir() 134, Bun 351, macOS 38, iMessage 7, Kitty 9, Pulse 103 | legacy | legacy/install/LIFEOS/TOOLS/ |
| install/LIFEOS/VERA/ | Bun/TS assessment tool (Assess.ts, Schema, Scoring) | ~/.claude, Bun, Pulse | grep: 5 of 8 file(s) match; hooks 0, ~/.claude 2, homedir() 1, Bun 5, macOS 0, iMessage 0, Kitty 0, Pulse 1 | legacy | legacy/install/LIFEOS/VERA/ |
| install/LIFEOS/VERSION | Data: version string | none | grep-verified: 0 of 1 file(s) match the full regex | leave | stays in place |
| install/LIFEOS/VIGIL/ | Bun/TS monitoring tick and text routing, launchd plist | ~/.claude, Bun, macOS binaries, iMessage, Pulse | grep: 26 of 48 file(s) match; hooks 0, ~/.claude 3, homedir() 6, Bun 18, macOS 3, iMessage 1, Kitty 0, Pulse 6 | legacy | legacy/install/LIFEOS/VIGIL/ |
| install/LIFEOS/WORKFLOWS/ | Bun/TS workflow CLI (workflow.ts) and workflow definitions | ~/.claude, Bun, macOS binaries, iMessage, Pulse | grep: 50 of 108 file(s) match; hooks 0, ~/.claude 6, homedir() 5, Bun 36, macOS 3, iMessage 3, Kitty 0, Pulse 14 | legacy | legacy/install/LIFEOS/WORKFLOWS/ |

### d. `install/USER/` (every subdirectory and top-level file)

| Path | What it is | Depends on | Evidence | Verdict | Target path |
|---|---|---|---|---|---|
| install/USER/AI_WRITING_PATTERNS.md | User content file (name only; not read) | none | grep-verified: 0 of 1 file(s) match the full regex | leave | stays in place (content, ported by copy only) |
| install/USER/ARCHITECTURE.md | User content file (name only; not read) | iMessage | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 0, macOS 0, iMessage 1, Kitty 0, Pulse 0 | leave | stays in place (content, ported by copy only) |
| install/USER/BOOKS.md | User content file (name only; not read) | Bun, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place (content, ported by copy only) |
| install/USER/BUSINESS/ | User content: business notes (README, YouTubeVideoTypes.md) | none | grep-verified: 0 of 2 file(s) match the full regex | leave | stays in place (content, ported by copy only) |
| install/USER/CANONICAL_CONTENT.md | User content file (name only; not read) | none | grep-verified: 0 of 1 file(s) match the full regex | leave | stays in place (content, ported by copy only) |
| install/USER/CONDUIT/ | User content: README only | ~/.claude, Bun, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place (content, ported by copy only) |
| install/USER/CONFIG/ | User content: config files (LIFEOS_CONFIG.toml, OPERATIONAL_PREFERENCES.md, PULSE.user.toml, credentials area) | ~/.claude, Bun, Kitty, Pulse | grep: 19 of 52 file(s) match; hooks 0, ~/.claude 8, homedir() 0, Bun 7, macOS 0, iMessage 0, Kitty 1, Pulse 12 | leave | stays in place (content, ported by copy only) |
| install/USER/CONTACTS.md | User content file (name only; not read) | none | grep-verified: 0 of 1 file(s) match the full regex | leave | stays in place (content, ported by copy only) |
| install/USER/CUSTOMIZATIONS/ | User content: per-skill and per-workflow overrides (ARBOL, DICTATION, SKILLS, TALK, WORKFLOWS) | ~/.claude, Bun, macOS binaries, Pulse | grep: 24 of 131 file(s) match; hooks 0, ~/.claude 14, homedir() 0, Bun 11, macOS 1, iMessage 0, Kitty 0, Pulse 2 | leave | stays in place (content, ported by copy only) |
| install/USER/DATA/ | User content: README only | none | grep-verified: 0 of 1 file(s) match the full regex | leave | stays in place (content, ported by copy only) |
| install/USER/DEFINITIONS.md | User content file (name only; not read) | none (prose-only matches) | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place (content, ported by copy only) |
| install/USER/DIGITAL_ASSISTANT/ | User content: DA identity, memory, reference and presets | ~/.claude, Bun, Pulse | grep: 2 of 7 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place (content, ported by copy only) |
| install/USER/Daemon/ | User content: README only | none | grep-verified: 0 of 1 file(s) match the full regex | leave | stays in place (content, ported by copy only) |
| install/USER/FINANCES/ | User content: finance notes (accounts, expenses, goals, income, investments) | Pulse | grep: 11 of 12 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 11 | leave | stays in place (content, ported by copy only) |
| install/USER/GAUNTLET/ | User content: README only | Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place (content, ported by copy only) |
| install/USER/GEAR.md | User content file (name only; not read) | Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place (content, ported by copy only) |
| install/USER/HEALTH/ | User content: health notes (conditions, fitness, medications, metrics) | ~/.claude, Bun, Pulse | grep: 10 of 10 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 2, macOS 0, iMessage 0, Kitty 0, Pulse 8 | leave | stays in place (content, ported by copy only) |
| install/USER/INBOX/ | User content: README and senders.yaml | ~/.claude | grep: 1 of 2 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place (content, ported by copy only) |
| install/USER/INTEGRATIONS/ | User content: integration configs (homebridge.yaml, unifi.yaml) | ~/.claude, Pulse | grep: 3 of 3 file(s) match; hooks 0, ~/.claude 3, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place (content, ported by copy only) |
| install/USER/LIFEOS_WORKERS/ | User content: worker presets and registry (YAML) | none | grep-verified: 0 of 2 file(s) match the full regex | leave | stays in place (content, ported by copy only) |
| install/USER/LOCATION/ | User content: location config.json and README | Bun | grep: 1 of 2 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place (content, ported by copy only) |
| install/USER/MEDIA/ | User content: TasteProfile.md | none | grep-verified: 0 of 1 file(s) match the full regex | leave | stays in place (content, ported by copy only) |
| install/USER/MUSIC/ | User content: music reference and README | ~/.claude | grep: 1 of 2 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place (content, ported by copy only) |
| install/USER/OPINIONS.md | User content file (name only; not read) | none | grep-verified: 0 of 1 file(s) match the full regex | leave | stays in place (content, ported by copy only) |
| install/USER/PRINCIPAL/ | User content: principal identity, memory, private notes, pronunciations, quotes | Bun, Pulse | grep: 5 of 11 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 2 | leave | stays in place (content, ported by copy only) |
| install/USER/PROJECTS.md | User content file (name only; not read) | Bun | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place (content, ported by copy only) |
| install/USER/PROJECTS_RETIRED.md | User content file (name only; not read) | Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place (content, ported by copy only) |
| install/USER/PULSE/ | User content: one entry under PULSE/ (Bunker) | ~/.claude, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place (content, ported by copy only) |
| install/USER/README.md | README for the USER tree | ~/.claude | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place (content, ported by copy only) |
| install/USER/RELAY/ | User content: Relay ISA, README, state, worker and tool map | ~/.claude, Bun, iMessage | grep: 3 of 6 file(s) match; hooks 0, ~/.claude 3, homedir() 1, Bun 2, macOS 0, iMessage 3, Kitty 0, Pulse 0 | leave | stays in place (content, ported by copy only) |
| install/USER/SECURITY/ | User content: security denylists, posture and README | Claude Code hooks, ~/.claude, Bun, iMessage, Pulse | grep: 8 of 18 file(s) match; hooks 1, ~/.claude 5, homedir() 0, Bun 4, macOS 0, iMessage 1, Kitty 0, Pulse 2 | leave | stays in place (content, ported by copy only) |
| install/USER/SOCRATES/ | User content: Socrates README and questions | Bun | grep: 1 of 2 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place (content, ported by copy only) |
| install/USER/STATE/ | User content: README and log.jsonl | ~/.claude, Bun, Pulse | grep: 1 of 2 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place (content, ported by copy only) |
| install/USER/STATVS/ | User content: README and worker, cutover and provenance JSON | none | grep-verified: 0 of 5 file(s) match the full regex | leave | stays in place (content, ported by copy only) |
| install/USER/TELOS/ | User TELOS content: TELOS.md, PRINCIPAL_TELOS.md, SPARKS.md, AFFIRMATIONS.md, BOOKS.md, LIFEOS_STATE.json, CURRENT_STATE/, IDEAL_STATE/ | ~/.claude, Bun, Pulse | grep: 21 of 24 file(s) match; hooks 0, ~/.claude 2, homedir() 0, Bun 3, macOS 0, iMessage 0, Kitty 0, Pulse 21 | leave | stays in place; templates ported by copy (see Port list) |
| install/USER/VERA/ | User content: README only | ~/.claude, Bun, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place (content, ported by copy only) |
| install/USER/VIGIL/ | User content: README, editor profile, policy and worker JSON | none | grep-verified: 0 of 4 file(s) match the full regex | leave | stays in place (content, ported by copy only) |
| install/USER/WORK/ | User content: work organisation sample (README, config.yaml, sample folders) | Pulse | grep: 6 of 10 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 4 | leave | stays in place (content, ported by copy only) |
| install/USER/WORKFLOWS/ | User content: workflow README and statusline-refresh workflow YAML | Bun, Pulse | grep: 2 of 2 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 2, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place (content, ported by copy only) |

### e. `install/skills/` (97 skill directories and `CLAUDE.md`)

Each skill's "What it is" is its SKILL.md `description:` line, cut at about 120 characters. Every skill was surveyed with the same counts. Only the seven port skills are changed by this plan. The rest stay where they are.

| Path | What it is | Depends on | Evidence | Verdict | Target path |
|---|---|---|---|---|---|
| install/skills/AnnualReports/ | Aggregate several hundred cybersecurity annual reports from CrowdStrike, Mandiant, IBM, Verizon, Microsoft, CISA,... | ~/.claude, Bun, Pulse | grep: 6 of 6 file(s) match; hooks 0, ~/.claude 2, homedir() 0, Bun 5, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place |
| install/skills/ApertureOscillation/ | 3-pass scope oscillation that holds a question constant while shifting zoom — narrow/tactical, wide/strategic, then... | none | grep-verified: 0 of 2 file(s) match the full regex | leave | stays in place |
| install/skills/Aphorisms/ | Curated aphorism collection with CRUD: content-based matching, themed search, thinker research, and usage tracking to... | ~/.claude, Bun | grep: 5 of 9 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 5, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/ArXiv/ | Search and retrieve arXiv academic papers by topic, category, or paper ID — with AlphaXiv-enriched AI-generated... | ~/.claude | grep: 2 of 4 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Art/ | Static visual content in 20+ formats (diagrams, infographics, comics, icons, wallpaper) via Nano Banana Pro by default,... | ~/.claude, Bun | grep: 38 of 47 file(s) match; hooks 0, ~/.claude 28, homedir() 0, Bun 37, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/ArtDirection/ | Directs visual quality across images, films, slides, and site captures through a direction council, two vendors' vision... | ~/.claude, Bun | grep: 8 of 12 file(s) match; hooks 0, ~/.claude 3, homedir() 1, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Assay/ | Assertion-first eval framework: code asserts, calibrated judges, pass@k, A/B comparison, agentic evals, judgment-layer... | ~/.claude, Bun, iMessage, Pulse | grep: 111 of 130 file(s) match; hooks 0, ~/.claude 73, homedir() 8, Bun 52, macOS 0, iMessage 1, Kitty 0, Pulse 1 | leave | stays in place |
| install/skills/AudioEditor/ | Cleans spoken audio via Whisper transcription, Claude segment classification, and ffmpeg cuts, plus breath taming and... | ~/.claude, Bun | grep: 21 of 21 file(s) match; hooks 0, ~/.claude 10, homedir() 1, Bun 21, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/BeCreative/ | Single-pass divergent ideation via Verbalized Sampling: surfaces the strongest of several diverse candidates, or... | ~/.claude, Bun | grep: 6 of 12 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 5, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/BiasCheck/ | Three-layer bias analysis of any URL, file, or text: fetches the content and cited studies, then audits data bias,... | ~/.claude, Bun | grep: 2 of 3 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | port | openclaw/skills/BiasCheck/ (copy) |
| install/skills/BitterLessonEngineering/ | Audits any AI instruction set for over-prompting by asking whether a smarter model would make each rule unnecessary,... | ~/.claude, Bun | grep: 1 of 3 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Brand/ | The principal brand integrity system: sweeps and refreshes brand/focus messaging across every public surface (GitHub... | ~/.claude, Bun | grep: 4 of 5 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 4, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/BrightData/ | 4-tier page fetching that moves from plain curl to curl with declared headers to a real browser through Interceptor to... | ~/.claude, Bun | grep: 5 of 6 file(s) match; hooks 0, ~/.claude 3, homedir() 0, Bun 5, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Broadcast/ | Multi-platform social syndication CLI: post text and media to X, LinkedIn, Bluesky, and Instagram from one command,... | ~/.claude, Bun, Pulse | grep: 25 of 36 file(s) match; hooks 0, ~/.claude 21, homedir() 3, Bun 21, macOS 0, iMessage 0, Kitty 0, Pulse 3 | leave | stays in place |
| install/skills/Calibrate/ | Calibrates any eval against the principal's own taste: takes a task in plain words, finds the eval suites and targets... | ~/.claude, Bun | grep: 9 of 9 file(s) match; hooks 0, ~/.claude 2, homedir() 1, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/CardBenefits/ | Tracks the principal's credit cards, their perks and annual credits, and points and miles balances across bank, airline... | ~/.claude | grep: 7 of 7 file(s) match; hooks 0, ~/.claude 7, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Cloudflare/ | Deploys and manages Cloudflare Workers, Pages, KV, R2, D1, DNS, and Queues with the cf CLI, converts Wrangler projects... | ~/.claude, Bun | grep: 8 of 11 file(s) match; hooks 0, ~/.claude 7, homedir() 0, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Coffee/ | Learns the user's coffee taste as a written corpus plus their brewing gear, and uses both to recommend coffees,... | ~/.claude | grep: 2 of 5 file(s) match; hooks 0, ~/.claude 2, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/ComputerUse/ | Front door for driving this Mac: anything with a DOM, AX, CLI, or API handle routes to Interceptor; pixel-only GUI work... | ~/.claude, Bun, macOS binaries | grep: 10 of 14 file(s) match; hooks 0, ~/.claude 4, homedir() 3, Bun 10, macOS 1, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Cortex/ | LifeOS memory, prior-session recall, and learning capture. USE WHEN capture this learning, document this learning, what... | Claude Code hooks, ~/.claude, Bun, Kitty | grep: 5 of 6 file(s) match; hooks 1, ~/.claude 4, homedir() 1, Bun 3, macOS 0, iMessage 0, Kitty 1, Pulse 0 | leave | stays in place |
| install/skills/Council/ | Multi-agent collaborative debate producing visible round-by-round transcripts with real intellectual friction —... | ~/.claude, Bun | grep: 3 of 6 file(s) match; hooks 0, ~/.claude 3, homedir() 0, Bun 2, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/CreateCLI/ | Generates production-ready TypeScript CLIs via a 3-tier template system (manual arg parsing, Commander.js, oclif), each... | ~/.claude, Bun | grep: 7 of 7 file(s) match; hooks 0, ~/.claude 5, homedir() 1, Bun 7, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/CreateSkill/ | Mandatory orchestrator for all LifeOS skill work: scaffold, edit, validate, canonicalize, test, and improve any skill;... | ~/.claude, Bun | grep: 16 of 16 file(s) match; hooks 0, ~/.claude 12, homedir() 1, Bun 16, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/CrimeStats/ | Pulls US city crime statistics from public sources (FBI crime data, city police data portals, state open-data portals,... | ~/.claude, Bun | grep: 7 of 7 file(s) match; hooks 0, ~/.claude 7, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/DataRefresh/ | Keeps your data-backed public sites and their source datasets current: freshness check, source repull, rebuild, gated... | ~/.claude, Bun | grep: 5 of 5 file(s) match; hooks 0, ~/.claude 5, homedir() 1, Bun 4, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/DetectAI/ | Detects AI-generated writing: heuristic audit against known AI patterns, statistical signals (entropy, burstiness), an... | ~/.claude, Bun | grep: 5 of 5 file(s) match; hooks 0, ~/.claude 5, homedir() 0, Bun 5, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Development/ | Builds, tests, modifies and checks up on software against its ISA, from a one-file change to a giant system. Build... | ~/.claude, Bun, Pulse | grep: 11 of 13 file(s) match; hooks 0, ~/.claude 1, homedir() 1, Bun 11, macOS 0, iMessage 0, Kitty 0, Pulse 3 | leave | stays in place |
| install/skills/Dotfiles/ | Manage ~/.zshrc and a chosen set of ~/.config/ directories (you name them in Config.md) against a private GitHub... | ~/.claude, Bun | grep: 3 of 9 file(s) match; hooks 0, ~/.claude 3, homedir() 1, Bun 3, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Errata/ | Front door to Errata, the complaint ledger: file a complaint, bug, feature request, or praise about LifeOS or one of... | Claude Code hooks, ~/.claude, Bun | grep: 9 of 9 file(s) match; hooks 1, ~/.claude 7, homedir() 1, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Excalidraw/ | Sketches ideas as hand-drawn Excalidraw diagrams on a live local canvas via the pinned mcp-excalidraw-server CLI, with... | ~/.claude, Bun | grep: 8 of 8 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Explain/ | Keeps the principal current on the fundamentals of what is going on in the principal's projects, work and technical... | ~/.claude, Bun, macOS binaries, Pulse | grep: 4 of 5 file(s) match; hooks 0, ~/.claude 3, homedir() 0, Bun 3, macOS 1, iMessage 0, Kitty 0, Pulse 2 | leave | stays in place |
| install/skills/ExtractWisdom/ | Content-adaptive wisdom extraction (sections built around what the content holds, five depth levels, mandatory... | ~/.claude, Bun | grep: 4 of 5 file(s) match; hooks 0, ~/.claude 2, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Fabric/ | Our ideal-state ports of the most-used Fabric patterns, each an intent with its own Assay suite and code checker that... | ~/.claude, Bun, iMessage | grep: 231 of 609 file(s) match; hooks 0, ~/.claude 62, homedir() 0, Bun 183, macOS 0, iMessage 1, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/FirstPrinciples/ | Physics-based reasoning framework (Musk methodology) that deconstructs a problem to irreducible fundamental truths,... | ~/.claude | grep: 1 of 4 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | port | openclaw/skills/FirstPrinciples/ (copy) |
| install/skills/Gifts/ | Researches special, uncommon, high-quality gift ideas for specific people in the principal's life, from a registry of... | ~/.claude, Bun | grep: 6 of 6 file(s) match; hooks 0, ~/.claude 5, homedir() 0, Bun 3, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/HTML/ | Renders the current session output as a self-contained, designed HTML artifact via a deterministic renderer that owns... | ~/.claude, Bun | grep: 2 of 3 file(s) match; hooks 0, ~/.claude 1, homedir() 1, Bun 2, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Hardening/ | Hardens LifeOS tests via property-based testing with fast-check. USE WHEN harden, hardening, property test, property... | Bun | grep: 2 of 2 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 2, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Harvest/ | Mines one piece of content for LifeOS and/or ingests it into Cortex. USE WHEN harvest, harvest this, /harvest, /ha,... | ~/.claude, Bun, Pulse | grep: 7 of 7 file(s) match; hooks 0, ~/.claude 7, homedir() 1, Bun 7, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place |
| install/skills/Headshot/ | Generates professional AI headshots of the principal via Nano Banana Pro from 1-3 reference images, staged to Downloads... | ~/.claude, Bun | grep: 6 of 6 file(s) match; hooks 0, ~/.claude 6, homedir() 1, Bun 5, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Herdr/ | Operates herdr, the terminal workspace manager for coding agents, through its CLI and socket API, explains and edits... | ~/.claude, Bun, Kitty | grep: 7 of 8 file(s) match; hooks 0, ~/.claude 3, homedir() 1, Bun 5, macOS 0, iMessage 0, Kitty 2, Pulse 0 | leave | stays in place |
| install/skills/Hermes/ | Hermes sidecar observability: health, failure triage, cron, guard blocks, logs, traces. USE WHEN hermes, sidecar,... | ~/.claude, Bun, macOS binaries, iMessage, Pulse | grep: 6 of 6 file(s) match; hooks 0, ~/.claude 5, homedir() 0, Bun 5, macOS 1, iMessage 3, Kitty 0, Pulse 1 | leave | stays in place |
| install/skills/HillClimb/ | Improves anything in LifeOS (a skill, workflow, eval, ISA, prompt, rule or code metric) by experiment: finds its real... | ~/.claude, Bun, Pulse | grep: 17 of 26 file(s) match; hooks 0, ~/.claude 2, homedir() 0, Bun 16, macOS 0, iMessage 0, Kitty 0, Pulse 4 | leave | stays in place |
| install/skills/HyperFrames/ | One-off semantic animations and animated explainers authored as HTML + GSAP on HyperFrames, directed by the meaning... | ~/.claude, Bun, Pulse | grep: 14 of 18 file(s) match; hooks 0, ~/.claude 8, homedir() 1, Bun 12, macOS 0, iMessage 0, Kitty 0, Pulse 2 | leave | stays in place |
| install/skills/ISA/ | Owns the Ideal State Artifact (ISA): scaffolds, restates, interviews, discusses, rates, renders, upgrades, and... | ~/.claude, Bun, Pulse | grep: 23 of 31 file(s) match; hooks 0, ~/.claude 5, homedir() 0, Bun 21, macOS 0, iMessage 0, Kitty 0, Pulse 2 | port | openclaw/skills/ISA/ (copy) |
| install/skills/Interceptor/ | Real Chrome plus macOS Computer Use from inside the browser, real sessions; mandatory for visual deploy verification.... | ~/.claude, Bun, macOS binaries | grep: 22 of 41 file(s) match; hooks 0, ~/.claude 11, homedir() 1, Bun 12, macOS 8, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Interview/ | Refreshes TELOS and current-state claims against observed evidence (Oura, Conduit, git, expenses) and drafts... | ~/.claude, Bun, Pulse | grep: 5 of 6 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 5, macOS 0, iMessage 0, Kitty 0, Pulse 3 | leave | stays in place |
| install/skills/IterativeDepth/ | Structured multi-angle exploration running 2-8 sequential passes over the same problem, each through a different... | ~/.claude | grep: 2 of 4 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | port | openclaw/skills/IterativeDepth/ (copy) |
| install/skills/LifeOS/ | Install and onboard a user into LifeOS — the Life Operating System (current state → ideal state via TELOS + the... | Claude Code hooks, ~/.claude, Bun, macOS binaries, iMessage, Kitty, Pulse | grep: 49 of 51 file(s) match; hooks 2, ~/.claude 19, homedir() 19, Bun 44, macOS 5, iMessage 2, Kitty 4, Pulse 22 | leave | stays in place |
| install/skills/LifeOSHooks/ | The LifeOS function-hook plugin: check it is armed, explain why a line or banner was or was not drawn, regenerate its... | Claude Code hooks, ~/.claude, Bun, Kitty, Pulse | grep: 16 of 23 file(s) match; hooks 2, ~/.claude 6, homedir() 0, Bun 7, macOS 0, iMessage 0, Kitty 2, Pulse 3 | leave | stays in place |
| install/skills/Migrate/ | Intakes external content (notes, CLAUDE.md, Cursor rules, Obsidian/Notion/Apple Notes exports), classifies chunks... | ~/.claude, Bun | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Music/ | Learns the user's music taste as a written corpus and uses it to build playlists, recommend tracks, and discover... | ~/.claude, Bun | grep: 4 of 6 file(s) match; hooks 0, ~/.claude 2, homedir() 0, Bun 2, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Novelty/ | Evolutionary explanation-discovery engine for hard-to-vary causal theories of unknown phenomena. USE WHEN develop a new... | none | grep-verified: 0 of 5 file(s) match the full regex | leave | stays in place |
| install/skills/OpenSourceManagement/ | Triages open issues, pull requests and GitHub Discussions across the principal's own open-source repos (the list in... | ~/.claude, Bun | grep: 16 of 17 file(s) match; hooks 0, ~/.claude 12, homedir() 0, Bun 16, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Order/ | Orders real-world goods and services online through approved providers (DoorDash via dd-cli, Amazon planned); every... | ~/.claude, Bun | grep: 6 of 8 file(s) match; hooks 0, ~/.claude 4, homedir() 1, Bun 4, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Pareto/ | Maps any topic's zeitgeist and frontier — sweeps YouTube, GitHub, the web and the Research skill, ranks everything... | ~/.claude, Bun | grep: 9 of 9 file(s) match; hooks 0, ~/.claude 9, homedir() 0, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Presentation/ | Makes talks, slide decks and sales pitches: a read-aloud lecture in Keynote or HTML, a cue-card HTML deck, or a pitch... | ~/.claude, Bun, macOS binaries | grep: 26 of 31 file(s) match; hooks 0, ~/.claude 11, homedir() 2, Bun 23, macOS 4, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Prioritize/ | Turns everything the system is seeing (open work queue, Synapse-graded bookmarks and stories, new Cortex notes, open... | ~/.claude, Bun, Pulse | grep: 5 of 5 file(s) match; hooks 0, ~/.claude 3, homedir() 0, Bun 4, macOS 0, iMessage 0, Kitty 0, Pulse 4 | leave | stays in place |
| install/skills/Profile/ | View, edit, or clear the LifeOS User Model (PRINCIPAL_IDENTITY.md) — persistent identity context loaded at session... | ~/.claude, Bun | grep: 5 of 5 file(s) match; hooks 0, ~/.claude 5, homedir() 0, Bun 2, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Prompting/ | Meta-prompting standard library for generating, optimizing, and composing prompts programmatically via Standards,... | ~/.claude, Bun | grep: 12 of 15 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 10, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/ReadIt/ | Reads content aloud in the DA's Fish Audio voice (an article, a file, pasted text, or what the DA just wrote) as one... | ~/.claude, Bun, macOS binaries | grep: 4 of 4 file(s) match; hooks 0, ~/.claude 3, homedir() 1, Bun 4, macOS 3, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/RedTeam/ | Adversarial analysis deploying parallel expert agents to stress-test ideas, strategies, and plans — attacks atomic... | ~/.claude, Bun | grep: 6 of 11 file(s) match; hooks 0, ~/.claude 5, homedir() 0, Bun 2, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Research/ | Multi-agent web research with verified URLs and confidence-tagged output at four depths. USE WHEN research, do... | ~/.claude, Bun | grep: 14 of 26 file(s) match; hooks 0, ~/.claude 9, homedir() 0, Bun 7, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Restaurants/ | The household's food and restaurant preferences, used to recommend where and what to eat. USE WHEN where should we eat,... | ~/.claude, Bun | grep: 2 of 4 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/RichFormat/ | The rich-answer rendering mod, a Claude Code function-hooks plugin that draws assistant replies in the terminal with... | ~/.claude, Bun, iMessage, Kitty, Pulse | grep: 6 of 20 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 5, macOS 0, iMessage 3, Kitty 2, Pulse 1 | leave | stays in place |
| install/skills/RootCauseAnalysis/ | Structured incident investigation using Five Whys, Fishbone, blameless Postmortem, Fault Tree, Kepner-Tregoe, and FMEA... | ~/.claude | grep: 1 of 8 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | port | openclaw/skills/RootCauseAnalysis/ (copy) |
| install/skills/Science/ | The scientific method for understanding a problem: a goal locked before evidence, plural falsifiable hypotheses, and... | ~/.claude | grep: 1 of 8 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/SecurityMarketData/ | Query curated cybersecurity market and company intelligence. USE WHEN security market data OR cybersecurity funding OR... | ~/.claude, Bun | grep: 5 of 6 file(s) match; hooks 0, ~/.claude 5, homedir() 1, Bun 4, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/SecurityUpdates/ | Aggregates and curates security news from six authoritative sources into a ranked, deduplicated digest across Security... | ~/.claude, Bun | grep: 5 of 6 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 4, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Shortcuts/ | Bridges macOS Shortcuts.app into LifeOS: build a Shortcut once via computer use, then call it as a CLI to reach... | ~/.claude, Bun, macOS binaries | grep: 6 of 6 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 6, macOS 1, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Simplify/ | Research-first simplification of any file, skill, tool, subsystem or codebase against its ideal state: reads its ISA or... | ~/.claude, Bun | grep: 2 of 4 file(s) match; hooks 0, ~/.claude 2, homedir() 0, Bun 1, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Speaking/ | Finds and tracks paid speaking opportunities that fit your own topics by scraping conference CFPs and speaker pages,... | ~/.claude, Bun | grep: 5 of 9 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 5, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Spotify/ | Acts on the principal's Spotify account via a deterministic CLI (Tools/Spotify.ts): search, playlists, now-playing,... | ~/.claude, Bun | grep: 6 of 7 file(s) match; hooks 0, ~/.claude 6, homedir() 0, Bun 6, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/StateLog/ | State journaling from shorthand like M4, H2, CF5 (H overall, M mood, E energy, S sleep, R relationships, F financial, C... | ~/.claude, Bun | grep: 4 of 4 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 4, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Statvs/ | Front door to STATVS (said status), the one append-only record of what happened across LifeOS and every app it runs:... | ~/.claude, Bun | grep: 8 of 8 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/StoryExplanation/ | Generates narrative explanations in the user's first-person voice, from 3-part narrative to CSE numbered points, each a... | ~/.claude, Bun | grep: 7 of 13 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 4, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/StoryFilm/ | Turns a story markdown file into a narrated animated film, a new reading format where the listener is read to and sees... | ~/.claude, Bun | grep: 19 of 26 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 18, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Stripe/ | Runs Stripe billing operations via the Stripe SDK and, when configured, an admin dashboard's cached endpoints:... | ~/.claude, Bun | grep: 8 of 8 file(s) match; hooks 0, ~/.claude 8, homedir() 0, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/StudioLights/ | Controls Aputure and amaran studio lights via the amaran Desktop WebSocket API: named scenes, per-light brightness and... | ~/.claude, Bun | grep: 4 of 4 file(s) match; hooks 0, ~/.claude 2, homedir() 0, Bun 4, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/SuggestSkills/ | Proposes which new skills to build from work history and frustration signals; read-only, it hands a ranked shortlist to... | ~/.claude, Bun | grep: 2 of 3 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 2, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Superior/ | Thinking skill for big problems that swaps the solver: reads the scope it was given, infers the scope the asker most... | ~/.claude | grep: 1 of 3 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/SystemsThinking/ | Structural analysis of complex systems — Iceberg model, Causal Loop feedback diagrams, archetype matching, Meadows... | ~/.claude | grep: 1 of 9 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 0 | port | openclaw/skills/SystemsThinking/ (copy) |
| install/skills/Telos/ | Personal TELOS reads and updates goals, beliefs, narratives, and strategies with timestamped backups; Project TELOS... | ~/.claude, Bun, Pulse | grep: 14 of 60 file(s) match; hooks 0, ~/.claude 8, homedir() 2, Bun 9, macOS 0, iMessage 0, Kitty 0, Pulse 1 | port | openclaw/skills/Telos/ (copy) |
| install/skills/ThreatModel/ | Defensive threat modeling of your own estate: sensitive-data map, trust boundaries, compromise scenarios, a scored risk... | ~/.claude, Bun | grep: 8 of 9 file(s) match; hooks 0, ~/.claude 7, homedir() 1, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Trim/ | Shrinks an always-on LifeOS context file through a human-gated pass: deterministic GC of stale entries, then semantic... | ~/.claude, Bun | grep: 4 of 4 file(s) match; hooks 0, ~/.claude 3, homedir() 0, Bun 3, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/USStats/ | Query the configured long-run US almanac (90+ annual series on economy, debt, cost of living, health, crime, family,... | ~/.claude, Bun | grep: 13 of 14 file(s) match; hooks 0, ~/.claude 10, homedir() 0, Bun 13, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Unify/ | Harmony analysis across any set of inputs (systems, rules, skills, goals, documents, plans), defaulting to all of... | ~/.claude, Bun | grep: 5 of 5 file(s) match; hooks 0, ~/.claude 2, homedir() 0, Bun 5, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Upgrade/ | Improve LifeOS from what the best practitioners are shipping around AI harnesses — Anthropic first (changelogs, docs,... | Claude Code hooks, ~/.claude, Bun, Pulse | grep: 11 of 13 file(s) match; hooks 1, ~/.claude 10, homedir() 0, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 2 | leave | stays in place |
| install/skills/VideoEssay/ | Turns content plus a stance into a video essay narrated by the DA, any post, idea or feature plus a length into a short... | ~/.claude, Bun | grep: 31 of 43 file(s) match; hooks 0, ~/.claude 5, homedir() 1, Bun 30, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Vigil/ | Front door to Vigil, the always-on monitoring layer: every subsystem and scheduled job logs events in one format, a... | ~/.claude, Bun, macOS binaries | grep: 6 of 6 file(s) match; hooks 0, ~/.claude 6, homedir() 1, Bun 6, macOS 1, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Visualize/ | Visualizes anything at all and never declines — a codebase, a physical setup, a timeline, a process, finances, a... | ~/.claude, Bun | grep: 8 of 8 file(s) match; hooks 0, ~/.claude 5, homedir() 0, Bun 8, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Vitals/ | macOS performance diagnostics via a read-only CLI: CPU/GPU/memory hogs, throttling, swap, disk. USE WHEN mac slow,... | ~/.claude, Bun, macOS binaries | grep: 6 of 6 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 5, macOS 2, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/WastewaterCA/ | Pull California population-level pathogen surveillance from CDC NWSS and CDPH/CHHS Open Data — SARS-CoV-2, Influenza... | ~/.claude, Bun | grep: 6 of 6 file(s) match; hooks 0, ~/.claude 5, homedir() 1, Bun 6, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Webdesign/ | Designs and integrates web interfaces via DirectDesign (inline, Anthropic frontend-design philosophy, the default) or... | ~/.claude, Bun | grep: 7 of 13 file(s) match; hooks 0, ~/.claude 5, homedir() 0, Bun 4, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Workflows/ | Authors and operates Workflows v2 definitions through the `workflow` CLI: scaffold a definition, validate it until... | ~/.claude, Bun, macOS binaries, Pulse | grep: 9 of 9 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 9, macOS 4, iMessage 0, Kitty 0, Pulse 3 | leave | stays in place |
| install/skills/WriteStory/ | Scaffolds a story the writer already wants to tell, deriving structure, wound, theme, and prose from their own notes... | ~/.claude, Bun | grep: 15 of 22 file(s) match; hooks 0, ~/.claude 4, homedir() 0, Bun 9, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/Writing/ | Authors and assembles prose from the principal's material, audits AI patterns, and scores with Pangram. USE WHEN... | ~/.claude, Bun | grep: 13 of 16 file(s) match; hooks 0, ~/.claude 3, homedir() 0, Bun 12, macOS 0, iMessage 0, Kitty 0, Pulse 0 | leave | stays in place |
| install/skills/X/ | Runs all X (Twitter) operations via X API v2 and the xurl CLI: post tweets and threads with media, publish X Articles,... | ~/.claude, Bun, Pulse | grep: 18 of 19 file(s) match; hooks 0, ~/.claude 12, homedir() 4, Bun 18, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place |
| install/skills/CLAUDE.md | Skill-directory rule file: skill creation and changes go through the CreateSkill skill | none | grep-verified: 0 of 1 file(s) match the full regex | leave | stays in place |

### f. Repo root (`/home/user/LifeOS/`, not `LifeOS/`)

| Path | What it is | Depends on | Evidence | Verdict | Target path |
|---|---|---|---|---|---|
| README.md | Upstream project README (repo root) | ~/.claude, Bun, iMessage, Pulse | grep: 1 of 1 file(s) match; hooks 0, ~/.claude 1, homedir() 0, Bun 1, macOS 0, iMessage 1, Kitty 0, Pulse 1 | leave | stays in place |
| SECURITY.md | Upstream security policy (repo root) | none | grep-verified: 0 of 1 file(s) match the full regex | leave | stays in place |
| Releases/ | Upstream release notes and artifacts (v7.40.4, v8.761.0) | Bun, iMessage, Kitty, Pulse | grep: 2 of 4 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 1, macOS 0, iMessage 2, Kitty 1, Pulse 2 | leave | stays in place |
| images/ | Upstream images (9 entries) | Pulse | grep: 1 of 9 file(s) match; hooks 0, ~/.claude 0, homedir() 0, Bun 0, macOS 0, iMessage 0, Kitty 0, Pulse 1 | leave | stays in place |

## Verdict rules

- **legacy**: the component's core function depends on Claude Code hooks or settings, Bun TypeScript tools, macOS binaries, iMessage, Kitty or Pulse. It moves with a pure rename to `legacy/<same path relative to LifeOS/>`. Nothing inside it is edited.
- **port**: a SKILL.md or a content template that can be copied and cleaned under `openclaw/`. The upstream original stays in place.
- **leave**: content or documentation that stays where it is so upstream merges stay clean. Skills that are not in the port list are also `leave`. They are never moved to `legacy/` unless the evidence shows they are unusable. No such evidence was found, so none is moved.

### Provisional expectations, confirmed or corrected

Confirmed as legacy: `install/hooks` (50 files match the hook pattern), `install/commands`, `install/agents`, `install/settings.system.json`, `install/settings.enhancements.json`, `install/CLAUDE.template.md`, `install/install.sh`, `install/package.json`, `LifeOS/Tools` (32 of 34 files match), `LifeOS/Intents`, `LifeOS/Workflows`, and the `LIFEOS/` entries PULSE, TOOLS, RELAY, STATUSLINE, LIFEOS_StatusLine.sh, DICTATION, LOCATION, HERMES, VIGIL, STATVS and SETUP.

Confirmed with weak evidence:
- `install/workflows`: 0 of 5 files match the Bun, ~/.claude, Pulse or hook patterns. Two files match only `say` used as prose. The provisional legacy verdict is kept because the `/workflows` runtime it targets is referenced from commands (`install/commands/ic.md`, `s.md`, `p.md`, `y.md`). The files themselves show no direct dependency. The orchestrator should confirm this or move it to leave.
- `LifeOS/References` (Batch B): one file, `HermesSidecar.md`, matches `\bbun\b` (line 7, a `bun LIFEOS/HERMES/Mount.ts` command). The provisional legacy verdict is kept.
- `LIFEOS/SETUP`: one file, `SetupManifest.json`, with iMessage, Kitty, Pulse and Bun hits. Kept as legacy.

Confirmed as leave: `LIFEOS/ALGORITHM` (markdown only, no Bun-shebang files), `LIFEOS/RULES` (3 markdown files), `LIFEOS/DOCUMENTATION` (documentation; 2 `.ts`/`.js` files among 118 files), and every `install/USER/` content directory and file.

Corrected to legacy (the provisional list did not include them). Each directory below has `#!/usr/bin/env bun` TypeScript tools as its core. Shebang evidence is from `grep -rlI '^#!/usr/bin/env bun'`.
- `LIFEOS/AS3`, `ASSAY`, `ATLAS`, `CENSVS`, `CODEX`, `ERRATA`, `EVIDENCE`, `IDEALSTATE`, `MAESTRO`, `PEOPLE`, `REVIEW`, `RINGS`, `ROUTER`, `SOCRATES`, `VERA`, `WORKFLOWS`. That is 16 directories.
- `IDEALSTATE` was provisional leave. Its `IdealState.ts` carries the Bun shebang and its 12 TypeScript files are a Bun CLI, so it is corrected to legacy.

Not in the provisional list, verdict leave, with evidence:
- `install/RETIREMENTS.json`: data (removed-path list). Read by `Tools/OverlaySystem.ts`, `Tools/InstallHooks.ts` and `Tools/SystemTrees.ts`. Those readers move with Batch B. This audit did not confirm how they resolve the file path. Not changed here.
- `install/LIFEOS/LIFEOS_SYSTEM_PROMPT.md`: assistant system-prompt text that refers to hook-fed blocks, `~/.claude` and Pulse. It is content. Not ported in this plan.
- `install/LIFEOS/CORTEX_INDEX_POLICY.json` and `install/LIFEOS/VERSION`: data files, grep-verified with zero flag matches.

Port confirmed: FirstPrinciples, RootCauseAnalysis, SystemsThinking, IterativeDepth, BiasCheck, Telos, ISA. Their dependency hits are mostly the path `<configRoot>/LIFEOS/USER/CUSTOMIZATIONS/...` and `$CLAUDE_CONFIG_DIR`, plus a few Bun commands. The cleanup belongs to the port task.

## Phase 2 move list

Destinations are `legacy/<same path relative to LifeOS/>`. Destination parents must exist before each rename (`mkdir -p` for `legacy/install/LIFEOS`, `legacy/install`, and `legacy/` for Batch B). The orchestrator runs these in the main session, because subagents cannot run git write commands. Each batch is one set of pure renames, with no content edits in the same commit.

### Batch A: Claude Code layer (9 pairs, 195 files)

File count: `git ls-tree -r HEAD --name-only` over the nine sources below, piped to `wc -l`, gives 195.

```
LifeOS/install/hooks -> legacy/install/hooks
LifeOS/install/commands -> legacy/install/commands
LifeOS/install/agents -> legacy/install/agents
LifeOS/install/workflows -> legacy/install/workflows
LifeOS/install/settings.system.json -> legacy/install/settings.system.json
LifeOS/install/settings.enhancements.json -> legacy/install/settings.enhancements.json
LifeOS/install/CLAUDE.template.md -> legacy/install/CLAUDE.template.md
LifeOS/install/install.sh -> legacy/install/install.sh
LifeOS/install/package.json -> legacy/install/package.json
```

### Batch B: installer and bootstrap layer (8 pairs, 45 files)

File count: `git ls-tree -r HEAD --name-only` over the eight sources below, piped to `wc -l`, gives 45.

```
LifeOS/Tools -> legacy/Tools
LifeOS/Intents -> legacy/Intents
LifeOS/Workflows -> legacy/Workflows
LifeOS/References -> legacy/References
LifeOS/Setup.md -> legacy/Setup.md
LifeOS/INSTALL.md -> legacy/INSTALL.md
LifeOS/GETTING-STARTED.md -> legacy/GETTING-STARTED.md
LifeOS/SKILL.md -> legacy/SKILL.md
```

`LifeOS/Tools/lib` moves with `LifeOS/Tools`. It is not a separate pair.

### Batch C: runtime services under `LIFEOS/` (27 pairs, 1714 files)

File count: `git ls-tree -r HEAD --name-only` over the 27 sources below, piped to `wc -l`, gives 1714. Per-entry tracked file counts: AS3 1, ASSAY 26, ATLAS 21, CENSVS 23, CODEX 6, DICTATION 1, ERRATA 30, EVIDENCE 11, HERMES 15, IDEALSTATE 12, LIFEOS_StatusLine.sh 1, LOCATION 2, MAESTRO 1, PEOPLE 21, PULSE 638, RELAY 69, REVIEW 10, RINGS 6, ROUTER 29, SETUP 1, SOCRATES 26, STATUSLINE 57, STATVS 67, TOOLS 476, VERA 8, VIGIL 48, WORKFLOWS 108.

```
LifeOS/install/LIFEOS/AS3 -> legacy/install/LIFEOS/AS3
LifeOS/install/LIFEOS/ASSAY -> legacy/install/LIFEOS/ASSAY
LifeOS/install/LIFEOS/ATLAS -> legacy/install/LIFEOS/ATLAS
LifeOS/install/LIFEOS/CENSVS -> legacy/install/LIFEOS/CENSVS
LifeOS/install/LIFEOS/CODEX -> legacy/install/LIFEOS/CODEX
LifeOS/install/LIFEOS/DICTATION -> legacy/install/LIFEOS/DICTATION
LifeOS/install/LIFEOS/ERRATA -> legacy/install/LIFEOS/ERRATA
LifeOS/install/LIFEOS/EVIDENCE -> legacy/install/LIFEOS/EVIDENCE
LifeOS/install/LIFEOS/HERMES -> legacy/install/LIFEOS/HERMES
LifeOS/install/LIFEOS/IDEALSTATE -> legacy/install/LIFEOS/IDEALSTATE
LifeOS/install/LIFEOS/LIFEOS_StatusLine.sh -> legacy/install/LIFEOS/LIFEOS_StatusLine.sh
LifeOS/install/LIFEOS/LOCATION -> legacy/install/LIFEOS/LOCATION
LifeOS/install/LIFEOS/MAESTRO -> legacy/install/LIFEOS/MAESTRO
LifeOS/install/LIFEOS/PEOPLE -> legacy/install/LIFEOS/PEOPLE
LifeOS/install/LIFEOS/PULSE -> legacy/install/LIFEOS/PULSE
LifeOS/install/LIFEOS/RELAY -> legacy/install/LIFEOS/RELAY
LifeOS/install/LIFEOS/REVIEW -> legacy/install/LIFEOS/REVIEW
LifeOS/install/LIFEOS/RINGS -> legacy/install/LIFEOS/RINGS
LifeOS/install/LIFEOS/ROUTER -> legacy/install/LIFEOS/ROUTER
LifeOS/install/LIFEOS/SETUP -> legacy/install/LIFEOS/SETUP
LifeOS/install/LIFEOS/SOCRATES -> legacy/install/LIFEOS/SOCRATES
LifeOS/install/LIFEOS/STATUSLINE -> legacy/install/LIFEOS/STATUSLINE
LifeOS/install/LIFEOS/STATVS -> legacy/install/LIFEOS/STATVS
LifeOS/install/LIFEOS/TOOLS -> legacy/install/LIFEOS/TOOLS
LifeOS/install/LIFEOS/VERA -> legacy/install/LIFEOS/VERA
LifeOS/install/LIFEOS/VIGIL -> legacy/install/LIFEOS/VIGIL
LifeOS/install/LIFEOS/WORKFLOWS -> legacy/install/LIFEOS/WORKFLOWS
```

Left in place by all batches: `install/LIFEOS/{ALGORITHM,CORTEX_INDEX_POLICY.json,DOCUMENTATION,LIFEOS_SYSTEM_PROMPT.md,RULES,VERSION}`, all of `install/USER/`, all of `install/skills/`, and `install/RETIREMENTS.json`.

### Relative-path breakage in leave components

- Checked: markdown link syntax, repo-relative `LifeOS/...` paths, and `../` relative links in every leave component (`install/LIFEOS/{ALGORITHM,RULES,DOCUMENTATION,CORTEX_INDEX_POLICY.json,LIFEOS_SYSTEM_PROMPT.md,VERSION}`, `install/USER/`, `install/skills/`, `install/RETIREMENTS.json`, `README.md`, `SECURITY.md`, `Releases/`, `images/`). Matches for the moved names were only skill-local links, such as `install/skills/Assay/Intents/Calibrate.md` linking to `../References/VisionJudgeProviders.md`. Those resolve inside the skill and do not move. **Result: no repo-relative link in a leave component points at a moved path.** Nothing was changed.
- Not checked in depth: deployed-path mentions in leave components, such as `~/.claude/LIFEOS/TOOLS` and `<configRoot>/LIFEOS/MEMORY`. They describe the installed layout, not the repo layout, so the renames do not change them. The port tasks must replace them in the copies.
- `install/RETIREMENTS.json` stays in `install/` while its readers (`Tools/OverlaySystem.ts`, `Tools/InstallHooks.ts`, `Tools/SystemTrees.ts`) move to `legacy/Tools/`. How each reader resolves that path was not verified. Flagged for the Batch B review.
- The Batch A rename takes `install/install.sh` out of `install/`. No leave content was found that references it by repo path.

## Port list (Phase 4, copy only)

Each skill is copied to `openclaw/skills/<name>/`. The upstream directory stays. Hits are files matched of total files, from the survey.

| Skill | Source (stays in place) | Copy target | Hits | What must be stripped in the copy |
|---|---|---|---|---|
| FirstPrinciples | `LifeOS/install/skills/FirstPrinciples/` | `openclaw/skills/FirstPrinciples/` | 1 of 4 | `<configRoot>/LIFEOS/USER/CUSTOMIZATIONS` path and `$CLAUDE_CONFIG_DIR` (SKILL.md:88) |
| RootCauseAnalysis | `LifeOS/install/skills/RootCauseAnalysis/` | `openclaw/skills/RootCauseAnalysis/` | 1 of 8 | customization path (SKILL.md:53) |
| SystemsThinking | `LifeOS/install/skills/SystemsThinking/` | `openclaw/skills/SystemsThinking/` | 1 of 9 | customization path (SKILL.md:44) |
| IterativeDepth | `LifeOS/install/skills/IterativeDepth/` | `openclaw/skills/IterativeDepth/` | 2 of 4 | customization path (SKILL.md:36); the `say` match in TheLenses.md is prose and is not a dependency |
| BiasCheck | `LifeOS/install/skills/BiasCheck/` | `openclaw/skills/BiasCheck/` | 2 of 3 | `bun -e` URL fetch (Intents/Check.md:53); customization path (SKILL.md:35) |
| Telos | `LifeOS/install/skills/Telos/` | `openclaw/skills/Telos/` | 14 of 60 | `~/.claude` paths and `bun ~/.claude/skills/...` in Setup.md (lines 3, 11, 13) and similar |
| ISA | `LifeOS/install/skills/ISA/` | `openclaw/skills/ISA/` | 23 of 31 | Bun tools, `~/.claude`, macOS and Pulse references across most files. This is the largest cleanup. |

USER/TELOS templates (Phase 4, placeholders only, not content):
- `LifeOS/install/USER/TELOS/TELOS.md`, `PRINCIPAL_TELOS.md`, `SPARKS.md`, `AFFIRMATIONS.md`, `BOOKS.md`. Read for section headings only. The Phase 4 template task writes fresh bracketed placeholders into `openclaw/templates/telos/`. No prose, names or dates are copied.
- `LifeOS/install/USER/TELOS/LIFEOS_STATE.json`, `CURRENT_STATE/`, `IDEAL_STATE/` and `README.md` are not ported.

## Condensed completion criteria source

- Source: `LifeOS/install/LIFEOS/ALGORITHM/v8.45.0.md`, heading `## A run is complete when` (line 23).
- The Algorithm in 8.45.0 has no E1–E5 tiers. Grep for `E[1-5]` in that file returns 0 matches.
- The source has 16 numbered items. Each carries a teeth tag written in the source: HOOK (blocks mechanically), CHECK (a gate the run executes and records), SELF (honest self-attestation). Where an item has no tag, the table says so.
- "Injectable without hooks or Bun": Yes = the rule is plain text and can be injected; Partly = the rule can be injected but one of its gates or checks needs a hook or a Bun tool; No = the rule is tied to LifeOS infrastructure.

| # | Condensed intent | Teeth (source) | Injectable without hooks or Bun |
|---|---|---|---|
| 1 | Work points at the principal's stated goal and the ideal-state ladder, checked before building | CHECK (advisory ISAGate H10) | Partly (drift check runs `IsaLadder.ts`, a Bun tool) |
| 2 | Done is written down as criteria before building; each criterion has a falsifier and a test row | HOOK, CHECK | Partly (start-check and gates are hooks or Bun) |
| 3 | At least one anti-criterion (what must not happen) is written down | CHECK | Yes |
| 4 | An experiential goal names at least one antecedent that reliably produces the feeling | CHECK | Yes |
| 5 | External prerequisites are probed before execution; MISSING blocks, UNKNOWN is surfaced | SELF | Yes |
| 6 | Material ambiguity is resolved before building; a discuss round is owed when alignment says so | CHECK, HOOK (advisory AlgorithmNudge) | Partly (`IsaAlign.ts` and the hook are infrastructure) |
| 7 | A reported bug is reproduced before its code is read; after two failed fixes, a fresh diagnosis replaces a third patch | SELF | Yes |
| 8 | No criterion is closed without tool evidence of the matching modality (file, grep, command output, HTTP, config read-back, test, eval) | HOOK (VerificationGate) | Partly (the modality mapping is text; the gate is a hook; Assay and Interceptor are Bun) |
| 9 | A defect class is closed only after one grep has enumerated every sibling instance | CHECK | Yes |
| 10 | Every explicit ask is met, skipped with a stated reason, or surfaced | CHECK | Partly (the ask-fidelity log is LifeOS infrastructure) |
| 11 | The builder does not grade its own build; an independent look runs when blast radius warrants it | CHECK | Yes (model names in the source need editing) |
| 12 | The run leaves its trail: decisions and learnings recorded; the ISA keeps only what stays useful | CHECK | Partly (learning-router paths are LifeOS-specific) |
| 13 | The ISA frontmatter stays current (`phase:` and `progress:`) | none in source (the note cites ISASync, which mirrors writes to Pulse) | No (tied to ISA files, ISASync and Pulse) |
| 14 | The ISA at close reflects corrections and discoveries; open asks are settled | SELF | Partly (`IsaAsks.ts` is Bun) |
| 15 | Spend and time matched the task; long runs state an ETA and deliver a usable slice first | SELF | Yes |
| 16 | Previous functionality is restored or improved, proven against a baseline before a destructive change | CHECK, HOOK (AlgorithmNudge row) | Partly (the parity rule is text; the hook is infrastructure) |

Summary: Yes for items 3, 4, 5, 7, 9, 11, 15 (7 items). Partly for items 1, 2, 6, 8, 10, 12, 14, 16 (8 items). No for item 13 (1 item). Candidates for injection are the 7 Yes items, plus the text part of the 8 Partly items.

## OpenClaw plugin API (verified 2026-11-28)

OpenClaw plugin API — verified against docs.openclaw.ai on 2026-11-28

Latest release seen: openclaw 2026.12.1-beta.1 (pre-release, 2026-11-28). Latest stable reported as 2026.11.10 (2026-11-25), from a page summary only, not confirmed. Node 24.16.0+ or 26.1.0+ required; 24.22.1+ or 26.12.1+ recommended (https://docs.openclaw.ai/install).

## Manifest — `openclaw.plugin.json` (https://docs.openclaw.ai/plugins/manifest)
- Required for native plugins, including ones loaded locally. A missing or invalid manifest "blocks config validation and is treated as a plugin error."
- Required fields: `id` (string) and `configSchema` (an inline JSON Schema object). "Every plugin must ship a JSON Schema, even if it accepts no config." Minimal schema: `{ "type": "object", "additionalProperties": false }`.
- Optional fields: `name`, `description`, `version` (informational only), `kind` (e.g. "memory", "context-engine"), `skills` (string[]: "Skill directories to load, relative to the plugin root"), `uiHints` (Record<field, {label, placeholder, sensitive...}>), `contracts` (`contracts.tools: string[]`, `contracts.conversationAccess`), `toolMetadata.<tool>.optional: true`, `activation` (`{ "onStartup": true }`), `cliCommands`, `categories`, `enabledByDefault`, `requiresPlugins`, `reload`, `mcpServers`, and provider/channel fields.
- JSON5 parsing (comments, trailing commas): taken from a page summary, not confirmed.

## package.json (https://docs.openclaw.ai/plugins/manifest/package-json, /plugins/building-plugins)
- `"openclaw": { "extensions": ["./index.ts"] }` declares the native entry points, which must stay inside the package directory. `runtimeExtensions` declares built JS entries for installed packages (e.g. `./dist/index.js`).
- `openclaw` is a **peerDependency**. Runtime imports must be listed in `dependencies` or `optionalDependencies`; anything only in devDependencies is not installed.
- `compat.pluginApi` sets an API floor, e.g. `">=2026.3.24-beta.2"`.

## Entry point (https://docs.openclaw.ai/plugins/sdk-entrypoints)
- "Every plugin exports a default entry object." Helpers: `definePluginEntry`, `defineToolPlugin`, `defineChannelPluginEntry`, `defineSetupPluginEntry`.
- Pattern to use: `export default definePluginEntry({ id, name, description, register(api) { ... } })`, imported from `"openclaw/plugin-sdk/plugin-entry"`.
- TypeScript: "Third-party TypeScript local plugins load through Jiti as an emergency path. Packaged JavaScript plugins ... load through native import/require." → ship built JS (`dist/`) and point at it.

## Registration API (https://docs.openclaw.ai/plugins/sdk-overview, /plugins/building-plugins)
- `api.registerTool(toolOrFactory, opts?)`
  - Tool object: `{ name, description, parameters: Type.Object({...}) /* TypeBox, import { Type } from "typebox" */, outputSchema?, async execute(toolCallId, params) { return { content: [{ type: "text", text }], details? } } }`.
  - Factory form: `(toolContext) => tool`.
  - Optional tool: pass `{ name, optional: true }` as `opts`, and the manifest must also list the tool in `contracts.tools` with `toolMetadata.<tool>.optional: true`.
  - A tool name that clashes with a core tool is skipped and reported.
- Allowlisting: globally with `tools: { allow: ["<tool>" | "<pluginId>"] }`; per agent with `agents.entries.<agentId>.tools: { allow: [...], deny: [...], profile }` (https://docs.openclaw.ai/gateway/config-agents/entries-and-multi-agent). Plugin tools outside `plugins.allow` stay unavailable even when `tools.allow` is `["*"]`. Whether plugin tool ids work under `agents.entries.<id>.tools` is unverified, though the allow semantics look the same.
- `api.on(hookName, handler(event, ctx), opts?)` registers typed lifecycle hooks. opts: `priority` (default 0, higher runs first), `timeoutMs`, `registrationId`, `matcher` (before/after_tool_call only), `requiresToolAuthority` (before_prompt_build only), `eligibleTriggers` (before_agent_reply only).
- `api.registerHook(events, handler, opts?)` is the **legacy** internal-event system. It does NOT fire typed lifecycle hooks, so don't use it for them.
- `api.pluginConfig` holds `plugins.entries.<id>.config`. Typed hook events do not carry it, so close over it in `register`.
- `api.logger` has debug, info, warn and error. Also available: `api.resolvePath(input)`, `api.rootDir`, `api.id`, `api.version`, `api.config`, `api.runtime`, `api.lifecycle.onDispose(cleanup)`, `api.lifecycle.signal`.
- `api.registerCli(registrar, opts?)`: `registrar({ program })` receives a Commander program. opts are `commands`, `descriptors` (lazy: `{ name, description, hasSubcommands }`) and `parentPath`. Root commands must also be listed in the manifest's `cliCommands` (https://docs.openclaw.ai/plugins/sdk-overview/cli-and-discovery).
- `api.registerService(service)` uses apiVersion 3 (`context.sessionWork`, `context.scheduler`); its method shape isn't shown. `api.registerHttpRoute(params)` and `api.registerGatewayMethod(name, handler, opts?)` also exist (https://docs.openclaw.ai/plugins/sdk-overview/infrastructure).

## Hooks (https://docs.openclaw.ai/plugins/hooks/reference, /concepts/agent-loop, /plugins/hooks)
- `before_prompt_build` (Modify): runs after the session loads, with messages. It may return `prependContext`, `systemPrompt`, `prependSystemContext`, `appendSystemContext`, and `toolsAllow` to narrow this turn's tools (an empty `toolsAllow` submits no optional tools). The exact field names on the event object aren't documented.
- `agent_end` (Observe): gets the "final messages, success state, and run duration" and returns nothing. The default timeout is 30s; errors are logged and the run continues. Exact field names aren't documented.
- `tool_result_persist` (Sync modify): rewrites a toolResult message before it is written to the transcript. It **must return `{ message }` synchronously**; an async handler's result is ignored, and sync errors are logged with the result ignored.
- `before_agent_start` **does not exist** in the catalog. Agent-turn hooks are: before_model_resolve, agent_turn_prepare, before_prompt_build, before_agent_run, before_model_request (off unless `hooks.allowModelRequest`), before_agent_reply, before_agent_finalize, agent_end, heartbeat_prompt_contribution.
- Other hooks: before_tool_call (`{ block: true }` stops the call; 15s timeout, blocks on error), after_tool_call, before_compaction and after_compaction (observe only), session_start, session_end, message_received, message_sending (`{ cancel: true }`), message_sent, gateway_start, gateway_stop, llm_input, llm_output, model_call_started, model_call_ended, before_install, before_message_write.
- **Conversation access:** plugins that aren't bundled need `plugins.entries.<id>.hooks.allowConversationAccess: true`, or a manifest `contracts.conversationAccess` grant, before before_prompt_build, agent_end and the other conversation hooks fire.

## Loading and config (https://docs.openclaw.ai/plugins, /plugins/building-plugins, /plugins/dependency-resolution)
- Config keys: `plugins.enabled`, `plugins.allow`, `plugins.deny` (deny wins), `plugins.load.paths`, `plugins.entries.<id>.enabled`, `plugins.entries.<id>.config`, `plugins.entries.<id>.hooks.{allowConversationAccess,allowModelRequest}`, `plugins.slots.{memory,contextEngine}`.
- Discovery order: `plugins.load.paths`, then `<workspace>/.openclaw/extensions`, then bundled, then `~/.openclaw/extensions`. When two plugins share an id, the higher-precedence one wins. "Workspace-origin plugins are disabled by default."
- **Ownership:** a plugin whose files are owned by a different Unix user than the gateway process is blocked ("suspicious ownership ... expected uid=..."). For the GitOps mount, the files must be owned by UID 1001, or by root if the gateway runs as root.
- **Dependencies:** "Runtime loading never runs a package manager." For local plugins, "OpenClaw never runs npm install ... install them in that plugin before loading it." So production `node_modules` (or a bundled `dist/`) must already be in the mounted directory. Bundling to a single file avoids `node_modules` altogether.
- Known issue #175591: on 2026.9.33+, `--preserve-symlinks` or `NODE_PRESERVE_SYMLINKS=1` can break nested dependencies.
- Verify with `openclaw plugins inspect <id> --runtime --json` (a plain `inspect` only checks the manifest) and `openclaw plugins reload <id>`.

## Still unverified (test against a running gateway in Phase 1)
- Loading from a read-only directory. Nothing is documented as writing to it, but read-only mounts aren't covered.
- The exact event and return field names for before_prompt_build and agent_end. Log the event objects once to capture them.
- The registerCommand signature, the registerService method shape and the registerHttpRoute params.
- Whether a bare `{ id, register }` export without `definePluginEntry` is accepted.
- Whether plugin tool ids work under `agents.entries.<id>.tools`.
- Whether `openclaw/plugin-sdk/plugin-entry` resolves for a plugin loaded from `plugins.load.paths` with no node_modules of its own.

PLAN: LifeOS as a native OpenClaw plugin (5 phases, 29 tasks, numbered globally)

## Survey findings the briefs rely on (checked in this container)

- **Layout.** Top level of `LifeOS/` is `GETTING-STARTED.md`, `INSTALL.md`, `SKILL.md`, `Setup.md`, and the dirs `Intents/` (Interview, Report, Setup, Uninstall, Update), `References/HermesSidecar.md`, `Tools/` (about 27 Bun/TS installer tools plus `lib/`), `Workflows/Update.md`, and `install/`. Everything runtime lives under `LifeOS/install/`.
- **`LifeOS/install/` contents.**
  - Config files: `CLAUDE.template.md`, `RETIREMENTS.json`, `install.sh`, `package.json` (a Bun runtime for hooks, dep `yaml`), `settings.system.json`, `settings.enhancements.json`.
  - `hooks/` (54 files incl. `hooks.json`, `lib/`, `handlers/`; all Claude Code hooks).
  - `commands/` (about 33 slash commands), `agents/` (13 Claude Code subagent files), `workflows/` (5 `.js` files).
  - `skills/` (98 dirs), `USER/` (about 30 content dirs), and `LIFEOS/`.
- **`LifeOS/install/LIFEOS/` subdirs and file counts.**
  - Heavy runtime: `PULSE` (638), `TOOLS` (476, Bun/TS), `RELAY` (69), `STATUSLINE` (57), `STATVS` (67), `VIGIL` (48).
  - Others: `ALGORITHM` (15), `AS3`, `ASSAY` (26), `ATLAS` (21), `CENSVS` (23), `CODEX`, `DICTATION`, `DOCUMENTATION` (118), `ERRATA` (30), `EVIDENCE`, `HERMES` (15), `IDEALSTATE` (12, TS), `LOCATION`, `MAESTRO`, `PEOPLE`, `REVIEW`, `RINGS`, `ROUTER` (29), `RULES` (3), `SETUP`, `SOCRATES`, `VERA`, `WORKFLOWS` (108), `LIFEOS_StatusLine.sh`, `LIFEOS_SYSTEM_PROMPT.md`, `CORTEX_INDEX_POLICY.json`, `VERSION`.
- **Dependency hits** (files matching `~/.claude|osascript|launchctl|iMessage|Kitty`): `LIFEOS/TOOLS` 154, `PULSE` 96, `DOCUMENTATION` 80, `skills/Assay` 72, `skills/Fabric` 63, `skills/Art` 28, `RELAY` 24, `skills/LifeOS` 23, `skills/Broadcast` 21.
- **Candidate skills for porting** (file count, files with Claude/Bun/macOS refs): FirstPrinciples (4, 1), RootCauseAnalysis (8, 1), SystemsThinking (9, 1), IterativeDepth (4, 1), BiasCheck (3, 2), Telos (60, 10), ISA (31, 21). Each needs its references stripped in the copy.
- **TELOS content.** `LifeOS/install/USER/TELOS/` holds `TELOS.md`, `PRINCIPAL_TELOS.md`, `SPARKS.md`, `AFFIRMATIONS.md`, `BOOKS.md`, `LIFEOS_STATE.json`, `CURRENT_STATE/` (9 files) and `IDEAL_STATE/`.
- **Completion list location.** `LifeOS/install/LIFEOS/ALGORITHM/v8.45.0.md`, section "## A run is complete when" (line 23). It has 16 numbered items. Each item carries a teeth tag: HOOK, CHECK or SELF. A second mention is in `LifeOS/install/skills/Upgrade/Intents/AlgorithmUpgrade.md:92`, which is not the source. The list has no E1–E5 tiers.
- **Tooling.** Node v22.23.5, npm 10.9.9. The npm registry is reachable here: `openclaw` 2026.11.11, `typebox` 1.4.7, `esbuild` 0.28.2, `tsx` 4.23.15.
- **Git hook.** `.claude/hooks/block-git-write.sh` blocks `git mv`, `git add`, `git rm` and all other git writes from subagents. The implementer therefore cannot run the Phase 2 moves, and it also cannot run `git add -N`. The orchestrator must run the `git mv` commands itself in the main session. That is a mechanical `git mv` with no file content edits, so it does not conflict with the "orchestrator never edits files" rule. The orchestrator then stages and reviews as usual. Tasks 6–8 are marked `Executor: orchestrator`.

## Decisions fixed by this plan

- **OpenClaw types.** Use a local type shim, `openclaw/types/openclaw-shim.d.ts`, declared as `declare module "openclaw/plugin-sdk/plugin-entry"`. It is built only from the verified API in the AUDIT.md appendix. `npm run typecheck` uses the shim. It is required and deterministic.
  - Event and ctx fields that the notes call unverified are typed as optional or `unknown`, and the code reads them defensively.
  - `npm run typecheck:real` (task 2) is an optional check. It runs `tsc` against the real package after `npm install --no-save openclaw@2026.11.11`. If the install fails, it is reported as `SKIPPED (<reason>)`.
- **Test runner.** `node:test` through `tsx`. The script is `node --import tsx --test "test/**/*.test.ts"`. Tests live in `openclaw/test/`.
- **Build.** esbuild bundles `src/index.ts` to `dist/index.js` as ESM. `typebox` is bundled. `openclaw/*` stays external, because the host provides it. Runtime deps must be zero or bundled.
- **dist is committed.** A GitOps read-only mount cannot build. `.gitignore` must not ignore `dist/`. Only task 26 builds and commits `dist/`. Tasks 3–25 never touch it.
- **Dev dependencies.** `ajv` is a devDependency used by the validator and tests. It is never imported from `src/`.
- **Tool names** (fixed now so the manifest `contracts.tools` matches Phase 4): `lifeos_memory_write`, `lifeos_memory_search`, `lifeos_telos_read`, `lifeos_verify_record`.
- **configSchema flags**, fixed in task 3. Defaults: `injectionMode` "agent", `verificationMode` "soft", `storageFormat` "markdown", `syncAdapter` "none", `dataDir` "/data/lifeos". The remaining flags are listed in task 3's requirements.
- **Unverified items that stay unverified.** The live-gateway checks cannot run here (no OpenClaw). They go in the task 29 README as a smoke checklist. They are the appendix "unverified" list plus one new item: whether `openclaw/plugin-sdk/plugin-entry` resolves for a plugin loaded from `plugins.load.paths`.

## STD checks (the orchestrator pastes this block verbatim into each brief's `Checks to run`)

Referred to below as "STD". Once the scaffold exists, every task under `openclaw/` runs:
1. `cd /home/user/LifeOS/openclaw && npm run typecheck && npm test && npm run validate`
2. `node --check <f>` for each changed `.js` or `.mjs` file.
3. `bash -n <f>` for each changed `.sh` file.
4. `node -e "JSON.parse(require('fs').readFileSync(process.argv[1],'utf8'))" <f>` for each changed `.json` file.
5. From `/home/user/LifeOS`: `grep -rnE '~/\.claude|osascript|launchctl|homedir\(\)' openclaw/src openclaw/skills openclaw/templates` must print nothing.
6. First, if `openclaw/node_modules` is missing, run `npm install` in `openclaw/` once.

STD does not apply before task 2 finishes. Task 1 and task 2 list their own checks.

---

# PHASE 1: Audit and scaffold

### Task 1
```
Task: Write openclaw/AUDIT.md, a repository audit of the upstream LifeOS tree, plus the appendix "OpenClaw plugin API (verified 2026-11-28)" that reproduces the scratchpad file in full.
Files: /home/user/LifeOS/openclaw/AUDIT.md (new). Touch nothing else. Write throwaway survey scripts only under /tmp/claude-0/-home-user-LifeOS/496ace2b-a3c1-52a6-91b2-422f61b7b9b9/scratchpad/.
Requirements:
1. Section "Method" gives the exact grep regex used to flag dependencies and the date. The regex covers: `~/\.claude|\.claude/|CLAUDE_PROJECT_DIR|hook_event|PreToolUse|PostToolUse|UserPromptSubmit|\bbun\b|osascript|afplay|\bsay\b|launchctl|iMessage|imsg|kitty|Kitty|Pulse|PULSE|homedir\(\)`. It also states that counts are files matched per component.
2. Section "Component inventory" has one table row per component, with columns: Path | What it is (one line) | Depends on (any of: Claude Code hooks, ~/.claude, Bun, macOS binaries, iMessage, Kitty, Pulse, or "none") | Evidence (match count or file:line) | Verdict (port | legacy | leave) | Target path. Required rows, all relative to /home/user/LifeOS/LifeOS/:
   a. Top-level files and dirs: GETTING-STARTED.md, INSTALL.md, SKILL.md, Setup.md, Intents/, References/, Tools/ (and Tools/lib), Workflows/.
   b. install/ items: CLAUDE.template.md, RETIREMENTS.json, install.sh, package.json, settings.system.json, settings.enhancements.json, hooks/ (and hooks/lib, hooks/handlers, hooks/hooks.json), commands/, agents/, workflows/.
   c. install/LIFEOS/<each subdir and each top-level file>, one row each. This includes ALGORITHM, ASSAY, DOCUMENTATION, IDEALSTATE, PULSE, RELAY, STATUSLINE, TOOLS, WORKFLOWS and every other subdir.
   d. install/USER/<each subdir and top-level file>, one row each.
   e. install/skills/<each of the 98 skills>, one row each, generated from a script and then hand-reviewed. Every row must also state whether its files use the Claude Code hooks, ~/.claude, Bun, macOS binaries, iMessage, Kitty or Pulse.
   f. Releases/ and README.md and SECURITY.md and images/: verdict "leave".
3. Section "Verdict rules" states: legacy = depends on Claude Code hooks/settings, Bun TS tools, macOS binaries, iMessage, Kitty or Pulse as its core function, and is moved by pure git mv to legacy/<same path relative to LifeOS/>. Port = a SKILL.md or a content template that can be copied and cleaned under openclaw/. Leave = content or docs that stay for upstream merges. Provisional expectations to confirm or correct with evidence: install/hooks, install/commands, install/agents, install/settings.*.json, install/CLAUDE.template.md, install/install.sh, install/package.json, install/workflows, LifeOS/Tools, LifeOS/Intents, LifeOS/Workflows, and LIFEOS/{PULSE,TOOLS,RELAY,STATUSLINE,LIFEOS_StatusLine.sh,DICTATION,LOCATION,HERMES,VIGIL,STATVS,SETUP} are legacy. ALGORITHM, RULES, DOCUMENTATION, IDEALSTATE and the USER/ content dirs are leave (content is ported by copy only). Skills FirstPrinciples, RootCauseAnalysis, SystemsThinking, IterativeDepth, BiasCheck, Telos and ISA are port. Skills are never moved to legacy/ unless the evidence shows they are unusable; a skill ported by copy keeps its upstream original in place.
4. Section "Phase 2 move list" lists the exact `git mv` source -> destination pairs (whole directories or files, nothing finer than needed), grouped into three batches in this order. Batch A is the Claude Code layer (hooks, settings, CLAUDE.template.md, commands, agents, workflows, install.sh, install/package.json). Batch B is the installer and bootstrap layer (LifeOS/Tools, Intents, Workflows, References, Setup.md, INSTALL.md, GETTING-STARTED.md, top-level SKILL.md). Batch C is the runtime services under LIFEOS/. If any move would break a relative path inside a leave component, say so; do not fix it.
5. Section "Port list" names the skills and USER/TELOS templates to port in Phase 4, with source paths.
6. Section "Condensed completion criteria source" gives the source path LifeOS/install/LIFEOS/ALGORITHM/v8.45.0.md, heading "## A run is complete when", and states that the Algorithm in 8.45.0 has no E1–E5 tiers. It lists the 16 items by number with a one-line condensed intent each, and marks which are expressible without hooks or Bun (candidates for injection) versus infrastructure-bound (HOOK-teeth or Bun-tool items).
7. Appendix titled exactly "OpenClaw plugin API (verified 2026-11-28)" contains the full content of /tmp/claude-0/-home-user-LifeOS/496ace2b-a3c1-52a6-91b2-422f61b7b9b9/scratchpad/openclaw-api-check.md. Copy all text, including the "Still unverified" list. Do not summarise. Add one extra unverified bullet at the end: "Whether `openclaw/plugin-sdk/plugin-entry` resolves for a plugin loaded from `plugins.load.paths` with no node_modules of its own."
8. Rows are factual and checkable: every "none" in Depends on must have been grep-verified, and the Evidence column must say so. Do not guess.
Checks to run:
- `test -s /home/user/LifeOS/openclaw/AUDIT.md`
- `cd /home/user/LifeOS && for d in LifeOS/install/skills/*/; do n=$(basename $d); grep -q "install/skills/$n\b\|\b$n\b" openclaw/AUDIT.md || echo "MISSING skill $n"; done` prints nothing.
- Same loop over `LifeOS/install/LIFEOS/*` and `LifeOS/install/USER/*` entries prints nothing.
- `diff <(sed -n '/^## OpenClaw plugin API (verified 2026-11-28)/,$p' openclaw/AUDIT.md | tail -n +2 | grep -F -x -f /dev/stdin /dev/null; echo) /dev/null` is NOT required. Instead run: `grep -c "Still unverified" openclaw/AUDIT.md` (must be 1 or more) and `grep -c "registerCommand signature" openclaw/AUDIT.md` (must be 1 or more).
- `git -C /home/user/LifeOS status --short` shows only `?? openclaw/AUDIT.md` (plus untracked dir listing).
- STD does not apply to this task (no scaffold yet).
Out of scope: Editing anything under LifeOS/, performing any move, writing code, creating other files in openclaw/.
```

### Task 2
```
Task: Create the openclaw/ package scaffold: package.json, tsconfig, type shim, .gitignore, and a first scaffold test.
Files: /home/user/LifeOS/openclaw/package.json, /home/user/LifeOS/openclaw/package-lock.json (generated by npm install), /home/user/LifeOS/openclaw/tsconfig.json, /home/user/LifeOS/openclaw/tsconfig.real.json, /home/user/LifeOS/openclaw/.gitignore, /home/user/LifeOS/openclaw/types/openclaw-shim.d.ts, /home/user/LifeOS/openclaw/test/scaffold.test.ts
Requirements:
1. package.json: name "openclaw-lifeos", version "0.1.0", private true, type "module", engines.node ">=22". The openclaw block is `{"extensions":["./src/index.ts"],"runtimeExtensions":["./dist/index.js"],"compat":{"pluginApi":">=2026.11.0"}}`. peerDependencies is `{"openclaw":">=2026.11.0"}` and the openclaw peer is marked optional through peerDependenciesMeta so `npm install` does not pull it in.
2. package.json dependencies: `typebox` (^1.4.7). devDependencies: typescript, tsx, esbuild, ajv, @types/node. Pin to versions that install from the registry. No other runtime dependency.
3. package.json scripts, exactly these names: typecheck = `tsc --noEmit -p tsconfig.json`; typecheck:real = `tsc --noEmit -p tsconfig.real.json`; test = `node --import tsx --test "test/**/*.test.ts"`; validate = `node scripts/validate.mjs`; build = `node scripts/build.mjs`. (validate.mjs and build.mjs are created in tasks 4 and 26. This task does not create them.)
4. tsconfig.json: strict, target ES2022, module NodeNext, moduleResolution NodeNext, noEmit, skipLibCheck false, include ["src","test","types"]. tsconfig.real.json extends it and includes only ["src","test"] so the shim is not loaded.
5. types/openclaw-shim.d.ts declares `module "openclaw/plugin-sdk/plugin-entry"` exporting `definePluginEntry` and the types PluginApi, PluginEntry, PluginLogger. Everything is derived only from the verified API in the AUDIT.md appendix. PluginApi has: id, version, rootDir, pluginConfig (unknown), config (unknown), logger {debug,info,warn,error}, resolvePath(input), on(hookName, handler, opts?), registerTool(toolOrFactory, opts?), lifecycle {onDispose, signal}. Event and ctx parameter types are `Record<string, unknown>` (field names are unverified). Add a header comment saying the shim is hand-written, lists only verified members, and must be dropped in favour of the real package when typecheck:real passes.
6. .gitignore ignores node_modules/ and *.log and does NOT ignore dist/ (dist is committed for the GitOps mount; add a comment saying so).
7. test/scaffold.test.ts (written first, fails before package.json exists) uses node:test to assert: package.json has the five script names; package.json openclaw.runtimeExtensions equals ["./dist/index.js"]; openclaw is in peerDependencies and not in dependencies or devDependencies; `dependencies` contains only typebox; .gitignore does not contain a line matching /^dist\/?$/.
8. Run `npm install` in openclaw/ to generate package-lock.json. node_modules stays untracked.
Checks to run:
- (test first) create only test/scaffold.test.ts, run `cd /home/user/LifeOS/openclaw && node --import tsx --test test/scaffold.test.ts` and report that it fails. (If tsx is not yet installed, report the failure from the missing package.json instead.)
- `cd /home/user/LifeOS/openclaw && npm install && npm run typecheck && npm test`
- `npm run validate` is expected to FAIL with "Cannot find module scripts/validate.mjs" until task 4; report that exact output and mark it EXPECTED-FAIL. Do not create the script.
- `node -e "JSON.parse(require('fs').readFileSync(process.argv[1],'utf8'))" package.json` and the same for tsconfig.json, tsconfig.real.json, package-lock.json
- OPTIONAL: `npm install --no-save openclaw@2026.11.11 && npm run typecheck:real`; if it cannot install or fails to compile for reasons unrelated to our files, report `SKIPPED (<reason>)` with the first error lines. Afterwards run `npm prune` or `npm install` so node_modules matches package-lock.json.
- From /home/user/LifeOS: `grep -rnE '~/\.claude|osascript|launchctl|homedir\(\)' openclaw/src openclaw/skills openclaw/templates` prints nothing (dirs may not exist yet; "No such file" is fine).
Out of scope: openclaw.plugin.json, src/, scripts/, skills/, templates/, any edit under LifeOS/ or legacy/.
```

### Task 3
```
Task: Create openclaw.plugin.json with the full configSchema, tool contracts and skills path, and the empty skills dir.
Files: /home/user/LifeOS/openclaw/openclaw.plugin.json, /home/user/LifeOS/openclaw/skills/.gitkeep
Requirements:
1. Manifest top level: id "lifeos", name "LifeOS", description (one sentence), version "0.1.0", skills ["./skills"], contracts {"tools":["lifeos_memory_write","lifeos_memory_search","lifeos_telos_read","lifeos_verify_record"]}, toolMetadata with each of those four set to {"optional": true}, and a uiHints block with a label for every config field. Do not add contracts.conversationAccess (the shape is unverified; deployment uses hooks.allowConversationAccess).
2. configSchema is `type: "object"`, `additionalProperties: false`, with these properties and defaults, each having a `description` that states which behaviour it chooses:
   - injectionMode: enum ["agent","global","off"], default "agent". "agent" injects context and exposes tools only for agents in injectionAgents. "global" injects for every agent. "off" injects nothing.
   - injectionAgents: array of string, default [] (agent ids allowed when injectionMode is "agent").
   - verificationMode: enum ["off","soft","strict"], default "soft". Describe: soft = record and log only, strict = lifeos_verify_record returns an error result when evidence is missing and agent_end logs at error level.
   - storageFormat: enum ["markdown"], default "markdown".
   - dataDir: string, default "/data/lifeos". Description says all writes stay under it.
   - syncAdapter: enum ["none"], default "none". Description says external-sync is a stubbed interface and no real adapter exists.
   - injectTelos: boolean, default true.
   - completionCriteria: enum ["condensed","off"], default "condensed".
   - maxInjectedChars: integer, minimum 500, maximum 20000, default 4000.
3. No required properties. An empty config object `{}` must be valid.
4. No path in the schema defaults or descriptions refers to a home directory.
Checks to run:
- `cd /home/user/LifeOS/openclaw && node -e "JSON.parse(require('fs').readFileSync(process.argv[1],'utf8'))" openclaw.plugin.json`
- `node -e "const m=require('./openclaw.plugin.json');const p=m.configSchema.properties;const d=Object.fromEntries(Object.entries(p).map(([k,v])=>[k,v.default]));console.log(JSON.stringify(d));if(m.id!=='lifeos'||d.injectionMode!=='agent'||d.verificationMode!=='soft'||d.storageFormat!=='markdown'||d.dataDir!=='/data/lifeos'||d.syncAdapter!=='none')process.exit(1)"`
- `npm run typecheck && npm test` (validate is still not available; mark it N/A until task 4).
- From /home/user/LifeOS: `grep -rnE '~/\.claude|osascript|launchctl|homedir\(\)' openclaw/src openclaw/skills openclaw/templates` prints nothing.
Out of scope: validator script, src/, any change to package.json.
```

### Task 4
```
Task: Add the validate script and its tests (test first), checking the manifest and every skills/*/SKILL.md frontmatter.
Files: /home/user/LifeOS/openclaw/scripts/validate.mjs, /home/user/LifeOS/openclaw/test/validate.test.ts
Requirements:
1. Write test/validate.test.ts first and show it failing. It imports named exports from ../scripts/validate.mjs: `validateManifest(obj)`, `parseFrontmatter(text)`, `validateSkillFile(dirName, text)`, `validateConfig(schema, value)`, `run(rootDir)`. Each returns an array of error strings (empty means valid), except `parseFrontmatter` which returns an object or throws. `run` returns a sorted error array.
2. validateManifest errors when: id missing or not a non-empty string; configSchema missing or not an object; configSchema is not a valid JSON Schema (compile with ajv); any name in contracts.tools lacks `toolMetadata.<name>.optional === true`; a toolMetadata key is not in contracts.tools; skills is present and is not an array of strings. It also errors when `configSchema.additionalProperties` is not `false` (project rule: the schema is closed).
3. validateConfig validates a value against the manifest's configSchema with ajv and applies defaults (`useDefaults`). Tests: `{}` is valid; `{injectionMode:"bogus"}` is invalid; `{unknown:1}` is invalid.
4. parseFrontmatter reads a `---` YAML block from the top of a file. Use a minimal hand parser (key: value, quoted strings, and ignore nested blocks such as `evals:` and `metadata:`); no new dependency. validateSkillFile errors when: no frontmatter, `name` missing or not equal to the directory name, or `description` missing or empty.
5. `run(rootDir)` reads `<rootDir>/openclaw.plugin.json`, validates it, checks that every path in `skills` exists as a directory under rootDir, then validates every `skills/*/SKILL.md` (a skills dir with none, other than .gitkeep, is valid). The CLI part prints each error on its own line to stderr and exits 1, or prints `validate: ok (<n> skills)` and exits 0. The CLI part runs only when the file is executed directly, not when imported.
6. Tests use temporary directories (os.tmpdir via fs.mkdtempSync) for failing cases. They never write inside openclaw/.
7. Also include a test that `run(<repo openclaw dir>)` returns [] against the real manifest.
Checks to run:
- (test first) `cd /home/user/LifeOS/openclaw && node --import tsx --test test/validate.test.ts` fails before validate.mjs exists; report the failure.
- STD.
- `node --check scripts/validate.mjs`
Out of scope: manifest content changes, src/, build script.
```

### Task 5
```
Task: Add the plugin entry stub src/index.ts with a smoke test.
Files: /home/user/LifeOS/openclaw/src/index.ts, /home/user/LifeOS/openclaw/test/index.test.ts
Requirements:
1. Write test/index.test.ts first and show it failing. It imports the default export of ../src/index.ts, reads openclaw.plugin.json, and asserts: entry.id equals the manifest id; entry.name and entry.description are non-empty strings; entry.register is a function; calling `register(fakeApi)` with a fake api (logger spies, `pluginConfig: {}`, `on` and `registerTool` as spies, `rootDir` set to a temp dir) does not throw and logs exactly one info line containing the plugin id.
2. src/index.ts has exactly the form `import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry"; export default definePluginEntry({ id: "lifeos", name: "LifeOS", description: <string>, register(api) { api.logger.info(...) } })`. No other behaviour yet.
3. The id string equals the manifest id (the test checks this).
4. The file contains no import from `homedir`, `os`, or any absolute path.
Checks to run:
- (test first) `cd /home/user/LifeOS/openclaw && node --import tsx --test test/index.test.ts` fails first. Report it.
- STD.
Out of scope: hooks, tools, config parsing, build.
```

---

# PHASE 2: Legacy moves (`git mv` only; Executor: orchestrator)

Paths are final only after task 1's "Phase 2 move list" is reviewed and accepted. The bracketed paths below are provisional and relative to `LifeOS/`; destination is `legacy/<same relative path>`. The implementer cannot run these (git hook). The orchestrator runs the `git mv` commands in the main session and sends the staged result to the supervisor. Nothing else is edited in the same commit. These moves cannot be done in parallel with each other, because they share the git index.

### Task 6
```
Task: Move Batch A of AUDIT.md "Phase 2 move list" (the Claude Code layer) from LifeOS/ to legacy/ with pure git mv.
Files: sources and destinations exactly as in AUDIT.md Batch A. Provisional: LifeOS/install/{hooks,commands,agents,workflows,settings.system.json,settings.enhancements.json,CLAUDE.template.md,install.sh,package.json} -> legacy/install/<same>.
Requirements:
1. Run `mkdir -p` for destination parents, then `git mv` for each pair. No file content is edited and no other file is added or changed in the same commit.
2. After the move, `git diff --cached -M --summary` lists only `rename ... (100%)` lines. The count of renames equals the number of files in the moved sources (verified by `git ls-tree -r HEAD --name-only <sources> | wc -l` before the move).
3. Nothing under openclaw/ changes.
Checks to run (from /home/user/LifeOS):
- `git diff --cached -M --summary | grep -v 'rename .* (100%)'` prints nothing (aside from no-output). Also `git diff --cached -M --summary | grep -c 'rename'` equals the pre-move file count.
- `git diff --cached --stat -M | tail -1` shows 0 insertions and 0 deletions.
- `test ! -e LifeOS/install/hooks`
- `grep -rnE '~/\.claude|osascript|launchctl|homedir\(\)' openclaw/src openclaw/skills openclaw/templates` prints nothing.
- STD is not required (no openclaw/ file changed), but run `cd openclaw && npm run typecheck && npm test && npm run validate` anyway and expect PASS.
Out of scope: editing any moved file, adding README stubs in legacy/, fixing relative links in leave components.
```

### Task 7
```
Task: Move Batch B of the AUDIT.md move list (installer and bootstrap layer) from LifeOS/ to legacy/ with pure git mv.
Files: as in AUDIT.md Batch B. Provisional: LifeOS/{Tools,Intents,Workflows,References,Setup.md,INSTALL.md,GETTING-STARTED.md,SKILL.md} -> legacy/<same>.
Requirements and Checks to run: identical to task 6 (rename-only summary, 0 insertions and 0 deletions, source dirs gone, grep check, openclaw checks pass).
Out of scope: same as task 6.
Depends on: task 6 committed.
```

### Task 8
```
Task: Move Batch C of the AUDIT.md move list (runtime services under LIFEOS/) from LifeOS/ to legacy/ with pure git mv.
Files: as in AUDIT.md Batch C. Provisional: LifeOS/install/LIFEOS/{PULSE,TOOLS,RELAY,STATUSLINE,LIFEOS_StatusLine.sh,DICTATION,LOCATION,HERMES,VIGIL,STATVS,SETUP} -> legacy/install/LIFEOS/<same>.
Requirements and Checks to run: identical to task 6.
Out of scope: same as task 6. Do not move ALGORITHM, RULES, DOCUMENTATION, IDEALSTATE, USER/ or skills/ unless AUDIT.md says so.
Depends on: task 7 committed.
```

### Task 9
```
Task: Append a "Legacy move log" section to AUDIT.md recording the old path -> new path of every moved top-level source, with the commit hashes.
Files: /home/user/LifeOS/openclaw/AUDIT.md
Requirements:
1. Add a section "## Legacy move log" after the verdict sections and before the appendix. Content is a table: batch | old path | new path | commit hash (the orchestrator supplies the three hashes in the brief).
2. Mark each row of the component inventory whose verdict is "legacy" with its new path in the Target path column (edit cell values only).
3. The appendix is unchanged byte for byte.
Checks to run:
- `cd /home/user/LifeOS && git diff -- openclaw/AUDIT.md` shows no change inside the appendix section (inspect).
- `cd openclaw && npm run typecheck && npm test && npm run validate` (STD).
- `test -z "$(git -C /home/user/LifeOS diff --name-only HEAD -- legacy LifeOS)"`
Out of scope: any other file.
Depends on: tasks 6, 7, 8 committed.
```

---

# PHASE 3: Core runtime (all files under openclaw/src/ with tests in openclaw/test/; each task is test-first)

### Task 10
```
Task: Add config parsing with defaults and validation (src/config.ts) with tests.
Files: /home/user/LifeOS/openclaw/src/config.ts, /home/user/LifeOS/openclaw/test/config.test.ts
Requirements:
1. Test first (show it failing). Export `type LifeosConfig` and `parseConfig(raw: unknown): LifeosConfig`. Fields and defaults exactly match the manifest configSchema: injectionMode "agent" | "global" | "off", injectionAgents string[], verificationMode "off" | "soft" | "strict", storageFormat "markdown", dataDir string, syncAdapter "none", injectTelos boolean, completionCriteria "condensed" | "off", maxInjectedChars integer in 500..20000.
2. `parseConfig(undefined)` and `parseConfig({})` return all defaults. Defaults are not mutated across calls (returns fresh copies, including the injectionAgents array).
3. Invalid values (wrong enum, non-string agent id, relative dataDir, dataDir containing `..`, maxInjectedChars out of range, unknown key) throw an Error whose message names the field. Do not silently fall back.
4. A test reads openclaw.plugin.json and asserts that `parseConfig({})` deep-equals the defaults collected from configSchema.properties, so the manifest and code cannot drift. A second test asserts every key of LifeosConfig is a key in configSchema.properties and vice versa.
5. No imports of os or homedir, and no env-var reads.
Checks to run:
- (test first) `node --import tsx --test test/config.test.ts` fails first.
- STD.
Out of scope: path resolution, wiring into index.ts.
```

### Task 11
```
Task: Add path resolution from config only (src/paths.ts) with tests.
Files: /home/user/LifeOS/openclaw/src/paths.ts, /home/user/LifeOS/openclaw/test/paths.test.ts
Requirements:
1. Test first. Export `resolvePaths(config: Pick<LifeosConfig,"dataDir">): LifeosPaths` returning absolute paths: root (dataDir), telosDir (`<root>/telos`), memoryDir (`<root>/memory`), isaDir (`<root>/isa`), verificationDir (`<root>/verification`). Only the fixed subdir names above; no env vars, no `os` import, no `homedir`.
2. Export `resolveInside(root: string, ...segments: string[]): string` that returns a path guaranteed inside root. It throws when the joined path escapes root (`..`, absolute segment, NUL byte, symlink not resolved is acceptable but the lexical check must be strict). Tests cover: `..`, `../x`, `a/../../x`, absolute `/etc/passwd`, a sibling dir sharing a prefix (`/data/lifeos-evil`), and a valid nested path.
3. dataDir `/data/lifeos` yields exactly `/data/lifeos/telos` etc. (assert string equality).
4. Paths are computed with node:path posix join semantics (the plugin runs on Linux only).
Checks to run:
- (test first) `node --import tsx --test test/paths.test.ts` fails first.
- STD.
Out of scope: creating directories (storage does that), reading the filesystem.
Depends on: task 10.
```

### Task 12
```
Task: Add the Markdown storage layer (src/storage.ts) with tests, using synchronous fs.
Files: /home/user/LifeOS/openclaw/src/storage.ts, /home/user/LifeOS/openclaw/test/storage.test.ts
Requirements:
1. Test first. All fs calls are synchronous (because tool_result_persist must be sync). Export `createStore(root: string)` returning an object with: `read(rel): string | undefined`, `write(rel, text): void`, `append(rel, text): void`, `list(relDir): string[]`, `exists(rel): boolean`, `search(relDir, query): {path, line, text}[]`, plus `readEntry(rel)` / `writeEntry(rel, {frontmatter, body})` for Markdown with a simple `---` frontmatter block (string, number, boolean, string[] values only).
2. Every method resolves paths through `resolveInside(root, rel)`. Escapes throw. Only `.md` files may be written or appended, except the verification ledger path `verification/ledger.jsonl`, which is the one allowed `.jsonl` file. Any other extension throws.
3. `write` is atomic: it writes a temp file in the same directory, then renames. It creates parent directories (recursive) but only under root. It never writes outside root.
4. Missing files: `read` returns undefined, `list` of a missing dir returns [], `search` of a missing dir returns [].
5. `search` is a case-insensitive substring match, returns at most 50 hits, sorted by path then line.
6. Tests run in `fs.mkdtempSync(path.join(os.tmpdir(), "lifeos-"))` and remove it afterwards. A test confirms nothing outside the temp root was created, by listing the temp parent before and after.
7. A frontmatter round-trip test (write then read) is included, plus a malformed-frontmatter test where the body is returned intact and frontmatter is `{}`.
Checks to run:
- (test first) `node --import tsx --test test/storage.test.ts` fails first.
- STD.
Out of scope: tools, injection, sync.
Depends on: task 11.
```

### Task 13
```
Task: Add the external-sync adapter interface and the no-op stub (src/sync.ts) with tests.
Files: /home/user/LifeOS/openclaw/src/sync.ts, /home/user/LifeOS/openclaw/test/sync.test.ts
Requirements:
1. Test first. Export `interface SyncAdapter { readonly name: string; push(items: SyncItem[]): Promise<SyncResult>; pull(since?: string): Promise<SyncItem[]>; }`, `interface SyncItem { path: string; text: string; updatedAt: string }`, `interface SyncResult { accepted: number; rejected: number; message?: string }`.
2. `class NoopSyncAdapter implements SyncAdapter` with name "none": push resolves `{accepted:0, rejected:0, message:"sync disabled (no adapter configured)"}` and performs no I/O; pull resolves [].
3. `createSyncAdapter(config: Pick<LifeosConfig,"syncAdapter">): SyncAdapter` returns a NoopSyncAdapter for "none" and throws `Error("unknown sync adapter: <name>")` for anything else. Add a JSDoc block saying real adapters are future work and must be added behind a new configSchema enum value.
4. Tests cover the above plus: `createSyncAdapter` does not touch the network (no import of http, https, net, or fetch use in src/sync.ts, checked by a regex test over the file).
Checks to run:
- (test first) `node --import tsx --test test/sync.test.ts` fails first.
- STD.
Out of scope: any real adapter, calling sync from hooks or tools.
Depends on: task 10. Can run in parallel with tasks 11, 12 and 14.
```

### Task 14
```
Task: Add the condensed completion criteria module (src/criteria.ts) with tests.
Files: /home/user/LifeOS/openclaw/src/criteria.ts, /home/user/LifeOS/openclaw/test/criteria.test.ts
Requirements:
1. Test first. Export `COMPLETION_CRITERIA_SOURCE = "LifeOS/install/LIFEOS/ALGORITHM/v8.45.0.md#a-run-is-complete-when"` (source: heading "## A run is complete when", line 23 of that file, 16 numbered items; the Algorithm in 8.45.0 has no E1–E5 tiers) and `interface Criterion { id: number; sourceItem: number; title: string; check: string; modality?: string }`, `CRITERIA: readonly Criterion[]`, `renderCriteria(maxChars: number): string`.
2. CRITERIA condenses the upstream 16 items into a list of 10 to 14 entries. Each keeps `sourceItem` (1..16). Intents to keep, rewritten in plain words with no Claude, Bun, hook, ISA-tool, Pulse, or ~/.claude references: (1) work points at the principal's stated goal; (2) done is written down before building; (3) at least one thing that must not happen is written down; (6) material ambiguity resolved before building; (7) bug reproduced before fix and a fresh diagnosis after two failed fixes; (8) no criterion closed without tool evidence of the right modality, with the modality mapping (file read, code grep, command output, HTTP response, config read-back, test pass) kept; (9) one grep enumerated sibling instances of a defect class; (10) every explicit ask met, skipped with reason, or surfaced; (11) the builder does not grade its own build; (12) decisions and learnings recorded; (15) effort matched the task; (16) parity proven against a baseline when replacing live behaviour. Items 4, 5, 13, 14 may be dropped or merged; the test asserts that `sourceItem` values are unique per entry except merged ones, all within 1..16.
3. `renderCriteria(maxChars)` returns Markdown starting with the heading `## LifeOS: a run is complete when`, followed by a numbered list `id. title: check`, and a final line `Source: LifeOS Algorithm 8.45.0, "A run is complete when" (condensed).` The result length never exceeds maxChars; if the full text is too long, whole entries are dropped from the end, never cut mid-sentence. It returns "" when maxChars is smaller than the heading plus source line.
4. Tests: no entry text matches /bun|hook|~\/\.claude|pulse|ISA\.md|ISAGate|osascript/i; the rendered text for maxChars 4000 is at most 2500 characters; every entry has a non-empty title and check; the modality entry names at least five modalities; `sourceItem` coverage includes 8 and 10.
5. Include a test that reads LifeOS/install/LIFEOS/ALGORITHM/v8.45.0.md relative to the repo root (resolve from import.meta.url, up to /home/user/LifeOS-style root by walking up until a `LifeOS` dir exists), and asserts the heading "## A run is complete when" still exists. If the file is not found (after Phase 2 or in a build tree), the test is skipped with `t.skip`.
Checks to run:
- (test first) `node --import tsx --test test/criteria.test.ts` fails first.
- STD.
Out of scope: wiring into hooks, verification logic.
Depends on: task 5. Can run in parallel with 10–13.
```

### Task 15
```
Task: Add context injection (src/injection.ts) with tests: a before_prompt_build handler factory honoring injectionMode.
Files: /home/user/LifeOS/openclaw/src/injection.ts, /home/user/LifeOS/openclaw/test/injection.test.ts
Requirements:
1. Test first. Export `createBeforePromptBuild(deps: { config: LifeosConfig; store: ReturnType<typeof createStore>; log: PluginLogger })` returning `(event: Record<string,unknown>, ctx: Record<string,unknown>) => { appendSystemContext?: string } | undefined`.
2. Agent id resolution is defensive because the field names are unverified: try `ctx.agentId`, then `ctx.agent?.id`, then `event.agentId`, accepting only non-empty strings; otherwise undefined. On the first call only, log one `log.debug` line with the Object.keys of event and ctx (never the values) so the real shape can be captured in a live gateway.
3. Mode behaviour: "off" returns undefined. "global" injects for all. "agent" injects only when the resolved agent id is in config.injectionAgents; an unresolved id returns undefined (fail closed). A test per branch.
4. The injected text = criteria (only if config.completionCriteria is "condensed", from renderCriteria) + TELOS digest (only if config.injectTelos is true and `telos/TELOS.md` exists in the store; first lines of that file) with total length at most config.maxInjectedChars. The criteria come first; the TELOS digest is truncated at a line boundary to fit. If both are off, return undefined.
5. The handler never throws: any store error is caught, logged via log.warn, and the handler returns whatever part succeeded or undefined.
6. It only returns `appendSystemContext` (stable text). It never returns prependContext or systemPrompt.
7. Tests use a temp-dir store with a fake TELOS.md and assert exact output boundaries (length at most maxInjectedChars) and that no output contains the string `~/.claude`.
Checks to run:
- (test first) `node --import tsx --test test/injection.test.ts` fails first.
- STD.
Out of scope: registering the hook (task 16), tools.
Depends on: tasks 10, 12, 14.
```

### Task 16
```
Task: Wire config, paths, store, sync and the injection hook into the entry (src/index.ts), with the entry test extended.
Files: /home/user/LifeOS/openclaw/src/index.ts, /home/user/LifeOS/openclaw/test/index.test.ts
Requirements:
1. Extend test/index.test.ts first (show it failing). `register(api)` parses `api.pluginConfig` with parseConfig (closing over the result, since hook events do not carry it), resolves paths, creates the store and sync adapter, and registers `api.on("before_prompt_build", handler)` exactly once when injectionMode is not "off".
2. When injectionMode is "off", no before_prompt_build hook is registered. When parseConfig throws, register logs `api.logger.error` with the message and registers nothing (the plugin disables itself rather than crashing the gateway). Tests cover both cases and the default case (hook registered, one info line naming mode "agent").
3. The info line at register states injectionMode, verificationMode, and dataDir (no secrets in config).
4. `register` does no filesystem write (no mkdir). A test uses a fake dataDir under a temp dir and asserts the dir is not created by register.
5. `api.lifecycle.onDispose` is not required. Do not call it.
Checks to run:
- (test first) `node --import tsx --test test/index.test.ts` fails first.
- STD.
Out of scope: tools, verification hooks (task 21).
Depends on: tasks 11, 12, 13, 15.
```

---

# PHASE 4: Tools, verification, content

### Task 17
```
Task: Add the memory tools (src/tools/memory.ts) with tests: lifeos_memory_write and lifeos_memory_search.
Files: /home/user/LifeOS/openclaw/src/tools/memory.ts, /home/user/LifeOS/openclaw/test/tools-memory.test.ts
Requirements:
1. Test first. Export `createMemoryTools(deps: { store; config; log })` returning `[writeTool, searchTool]` (plain tool objects shaped `{ name, description, parameters, async execute(toolCallId, params) }`). Use `Type` from "typebox" for parameters.
2. lifeos_memory_write: params `{ title: string (1..120), body: string (1..20000), tags?: string[] (max 10, each 1..40) }`. It writes `memory/<YYYY-MM-DD>-<slug>.md` with frontmatter (title, tags, createdAt ISO). The slug is lowercase [a-z0-9-], at most 60 chars, with a numeric suffix `-2`, `-3` on collision (never overwrite). Returns `{content:[{type:"text", text:"saved memory/<file>"}], details:{path}}`.
3. lifeos_memory_search: params `{ query: string (1..200), limit?: integer 1..50 default 10 }`. It searches memory/ via store.search and returns plain-text hits formatted `path:line: text`, or the text "no matches". Never returns file contents beyond the matched lines.
4. Both tools reject titles or tags that would produce an empty slug (return a text result starting with "error:" rather than throwing). Store failures are caught and returned as `error: ...` text; they do not throw.
5. Tests cover: save and search round trip; collision suffix; slug sanitising of `../../etc/passwd` titles (file stays under memory/); limit; empty store; schema bounds via `Value.Check` or equivalent from typebox.
Checks to run:
- (test first) `node --import tsx --test test/tools-memory.test.ts` fails first.
- STD.
Out of scope: registration (task 21), telos and verify tools.
Depends on: task 12. Parallel with 18 and 19.
```

### Task 18
```
Task: Add the lifeos_telos_read tool (src/tools/telos.ts) with tests.
Files: /home/user/LifeOS/openclaw/src/tools/telos.ts, /home/user/LifeOS/openclaw/test/tools-telos.test.ts
Requirements:
1. Test first. Export `createTelosTool(deps: { store; config; templatesDir: string; log })` returning one tool named "lifeos_telos_read" with params `{ section?: string }` where section is one of the allowlisted file stems: TELOS, PRINCIPAL_TELOS, SPARKS, AFFIRMATIONS, BOOKS (default TELOS). Use a typebox union of literals.
2. It reads `telos/<section>.md` from the data-dir store. If missing, it falls back to `<templatesDir>/telos/<section>.md` read through a read-only fs call (no write anywhere) and prefixes the text with the line `(template placeholder; no personal TELOS configured)`. If neither exists it returns text "error: unknown or missing section".
3. It never accepts or builds paths from user text beyond the allowlist. Tests confirm `section: "../../etc/passwd"` is rejected by the schema check and by the function itself.
4. Output is capped at config.maxInjectedChars * 2 characters with a trailing line `[truncated]` when cut.
5. Tests use a temp store plus a temp templatesDir.
Checks to run:
- (test first) `node --import tsx --test test/tools-telos.test.ts` fails first.
- STD.
Out of scope: registration, creating the placeholder templates (task 22), any telos write capability.
Depends on: task 12. Parallel with 17 and 19.
```

### Task 19
```
Task: Add the verification core (src/verification.ts) with tests: an evidence ledger, an evaluator, and the agent_end and tool_result_persist handlers honoring verificationMode.
Files: /home/user/LifeOS/openclaw/src/verification.ts, /home/user/LifeOS/openclaw/test/verification.test.ts
Requirements:
1. Test first. Export `createVerification(deps: { config; store; log; now?: () => Date })` returning `{ recordEvidence(entry), evaluate(sessionKey), onAgentEnd(event, ctx): void, onToolResultPersist(event, ctx): { message: unknown } | undefined }`.
2. The ledger is `verification/ledger.jsonl` in the store (append, one JSON object per line: `{ts, session, criterion, modality, evidence, source}`), written with the synchronous store.append. Entries are truncated: evidence at most 500 characters.
3. onToolResultPersist is synchronous, returns `{ message: event.message }` (or the original message object when the field name differs; see 4), and NEVER returns a Promise. Its only side effect is a synchronous ledger append (source "tool_result") recording the tool name and success flag, and only when verificationMode is not "off". It must not alter the message content in any mode. When verificationMode is "off" it returns undefined and writes nothing.
4. Event field names are unverified: read the message from `event.message`, the tool name from `event.toolName ?? event.message?.toolName ?? event.name`, and the session from `ctx.sessionKey ?? ctx.sessionId ?? "unknown"`. All reads are guarded; a malformed event returns undefined (or the message unchanged if one is present) and never throws.
5. onAgentEnd is sync-safe and never throws. When verificationMode is "off" it does nothing. In "soft" it appends one summary line to `verification/summary.md` (`- <ts> session=<s> success=<bool> evidenceCount=<n>`) and logs at info if evidence exists, warn if the run ended with zero ledger entries for that session. In "strict" it does the same but logs at error level instead of warn.
6. `evaluate(sessionKey)` returns `{ ok: boolean, missing: string[] }`. `ok` is true when the session has at least one non-tool_result evidence entry (an explicit lifeos_verify_record entry). `missing` is [] when ok, otherwise ["no explicit evidence recorded"].
7. Tests cover: off writes nothing; soft logs warn on zero evidence; strict logs error; the handler returns synchronously (the result is not thenable); message object identity is preserved; truncation; malformed events; ledger lines parse as JSON.
Checks to run:
- (test first) `node --import tsx --test test/verification.test.ts` fails first.
- STD.
Out of scope: the lifeos_verify_record tool (task 20), hook registration (task 21).
Depends on: task 12. Parallel with 17 and 18.
```

### Task 20
```
Task: Add the lifeos_verify_record tool (src/tools/verify.ts) with tests.
Files: /home/user/LifeOS/openclaw/src/tools/verify.ts, /home/user/LifeOS/openclaw/test/tools-verify.test.ts
Requirements:
1. Test first. Export `createVerifyTool(deps: { verification: ReturnType<typeof createVerification>; config })` returning a tool named "lifeos_verify_record" with params `{ criterion: string (1..300), modality: one of "file"|"code"|"command"|"http"|"config"|"test"|"other", evidence: string (0..2000) }`.
2. soft mode: always records the entry via verification.recordEvidence and returns text `recorded`. If evidence is empty, still records but the text says `recorded (warning: empty evidence)`.
3. strict mode: an empty or whitespace-only evidence string is not recorded, and the tool returns a result with `isError: true` and the text `error: evidence required in strict mode`. Non-empty evidence is recorded.
4. off mode: records nothing and returns text `verification is off`.
5. The tool takes the session key from the tool context defensively (toolContext.sessionKey ?? toolContext.sessionId ?? "unknown"); document that in a comment.
6. Tests cover each mode, the schema bounds, and that a recorded entry shows up in `evaluate(session).ok`.
Checks to run:
- (test first) `node --import tsx --test test/tools-verify.test.ts` fails first.
- STD.
Out of scope: registration, the hooks.
Depends on: task 19.
```

### Task 21
```
Task: Register the tools (optional, gated by injectionMode and the agent allowlist) and the verification hooks in src/index.ts, with the entry test extended.
Files: /home/user/LifeOS/openclaw/src/index.ts, /home/user/LifeOS/openclaw/test/index.test.ts
Requirements:
1. Extend test/index.test.ts first (failing). In register: create verification and the four tools. Register each tool with `api.registerTool(tool, { name: tool.name, optional: true })`, using the factory form `(toolContext) => tool | null` so a tool is returned only when the agent is allowed: always when injectionMode is "global", only for agent ids in injectionAgents when "agent" (an unresolved agent id returns null), never when "off". Agent id comes from `toolContext.agentId` read defensively.
2. When verificationMode is not "off", register `api.on("agent_end", verification.onAgentEnd)` and `api.on("tool_result_persist", verification.onToolResultPersist)`. The tool_result_persist registration passes the sync handler directly (not wrapped in async). When "off", register neither.
3. The names passed to registerTool equal contracts.tools in openclaw.plugin.json (a test asserts set equality).
4. The tool names set in toolMetadata all have optional true (existing validate covers this; the test asserts via the manifest).
5. templatesDir for the telos tool is `path.join(api.rootDir, "templates")`.
6. A test with injectionMode "off" asserts that neither hooks nor tools are registered; another asserts that the config error path still registers nothing.
Checks to run:
- (test first) `node --import tsx --test test/index.test.ts` fails first.
- STD.
Out of scope: build, docs, templates content.
Depends on: tasks 16, 17, 18, 19, 20.
```

### Task 22
```
Task: Add placeholder TELOS and memory templates under openclaw/templates/ (no personal content).
Files: /home/user/LifeOS/openclaw/templates/telos/TELOS.md, PRINCIPAL_TELOS.md, SPARKS.md, AFFIRMATIONS.md, BOOKS.md, /home/user/LifeOS/openclaw/templates/memory/README.md, /home/user/LifeOS/openclaw/templates/README.md
Requirements:
1. Read the structure of LifeOS/install/USER/TELOS/ (TELOS.md, PRINCIPAL_TELOS.md, SPARKS.md, AFFIRMATIONS.md, BOOKS.md) for section headings only. Write fresh placeholder content: headings plus bracketed prompts such as `[Describe your mission in one or two sentences]`. Do not copy any prose, name, date, number, or example from the upstream files.
2. Each telos template begins with a one-line comment `<!-- placeholder: copy to <dataDir>/telos/<name> and edit -->` and ends there; none exceeds 60 lines.
3. templates/README.md states: placeholders only; never commit personal TELOS or memory content; the plugin reads templates read-only and writes only under the configured dataDir; how to seed the data dir (copy the files; this is an operator step, the plugin does not do it).
4. No file contains `~/.claude`, `osascript`, `launchctl`, or `homedir()`, and none contains an email, phone number or URL that is not example.com.
5. A test is not required for markdown placeholders, but add a check in the commands below.
Checks to run:
- STD.
- `cd /home/user/LifeOS && grep -rnEi '@[a-z0-9.-]+\.[a-z]{2,}|https?://' openclaw/templates | grep -v example.com` prints nothing.
- `cd /home/user/LifeOS && for f in openclaw/templates/telos/*.md; do test $(wc -l < $f) -le 60 || echo "TOO LONG $f"; done` prints nothing.
- `git -C /home/user/LifeOS diff --stat HEAD -- LifeOS legacy` prints nothing.
Out of scope: any code, seeding logic, skills.
Depends on: task 5 (scaffold). Parallel with 17–21.
```

### Task 23
```
Task: Port the pure-thinking skills as SKILL.md copies under openclaw/skills/: FirstPrinciples, RootCauseAnalysis, SystemsThinking, IterativeDepth, BiasCheck.
Files: /home/user/LifeOS/openclaw/skills/FirstPrinciples/SKILL.md, /home/user/LifeOS/openclaw/skills/RootCauseAnalysis/SKILL.md, /home/user/LifeOS/openclaw/skills/SystemsThinking/SKILL.md, /home/user/LifeOS/openclaw/skills/IterativeDepth/SKILL.md, /home/user/LifeOS/openclaw/skills/BiasCheck/SKILL.md (sources: LifeOS/install/skills/<Name>/SKILL.md and any file in the same dir that the SKILL.md directly references, copied next to it only if it has no Claude/Bun/macOS dependency)
Requirements:
1. Each ported SKILL.md has frontmatter with exactly `name` (equal to the directory name), `description` (kept from the upstream text, trimmed of any reference to Claude Code, hooks, Bun, ISA tooling, or Pulse), and `version`. Remove other frontmatter keys (`metadata`, `evals`) from the copy.
2. Body: keep the method and steps. Remove or reword every instruction that requires `bun`, `~/.claude`, hook gates, `Skill("...")` calls to non-ported skills, voice/notification curls, or macOS binaries. Where a step needs evidence or memory, point to the plugin tools `lifeos_verify_record` and `lifeos_memory_write` by name; do not invent other tools.
3. Do not edit the upstream originals. Do not copy upstream Intents or Tools subfiles that depend on Bun.
4. If a skill cannot be cleaned without losing its purpose, stop and report BLOCKED naming the skill rather than shipping a broken copy.
5. Each SKILL.md is at most 150 lines.
Checks to run:
- STD (the validate step checks frontmatter and name equals dir).
- `cd /home/user/LifeOS && grep -rniE 'bun |~/\.claude|osascript|afplay|pulse|hook|Skill\(' openclaw/skills` prints nothing.
- `git -C /home/user/LifeOS diff --stat HEAD -- LifeOS legacy` prints nothing.
Out of scope: Telos and ISA skills (task 24), the manifest, src/.
Depends on: tasks 4 (validator), 3 (manifest). Parallel with 17–22.
```

### Task 24
```
Task: Port the Telos and ISA skills as condensed SKILL.md copies that use the plugin's tools.
Files: /home/user/LifeOS/openclaw/skills/Telos/SKILL.md, /home/user/LifeOS/openclaw/skills/ISA/SKILL.md (sources: LifeOS/install/skills/Telos/SKILL.md and LifeOS/install/skills/ISA/SKILL.md, plus the SKILL.md-referenced "Ideal State ladder" description)
Requirements:
1. Frontmatter: `name`, `description`, `version` only, as in task 23.
2. Telos: reading works only through the tool `lifeos_telos_read` (sections TELOS, PRINCIPAL_TELOS, SPARKS, AFFIRMATIONS, BOOKS). Editing the TELOS files is described as an operator step on the data dir; the skill must not claim any write tool exists. Drop the dashboard, report, and Bun tool material.
3. ISA: keep the idea of the Ideal State Artifact as a short written statement of done, with the L3 / L2 / L1 ladder, criteria with falsifiers, and anti-criteria. State where it is stored: as a Markdown note via `lifeos_memory_write` (title prefixed `ISA:`). Remove all Bun tool, `IsaLadder.ts`, hook, Pulse and `~/.claude` references.
4. Both skills are at most 150 lines and reference only the four plugin tools by exact name.
Checks to run:
- STD
- `cd /home/user/LifeOS && grep -rniE 'bun |~/\.claude|osascript|afplay|pulse|hook|Skill\(' openclaw/skills/Telos openclaw/skills/ISA` prints nothing.
- `grep -oE 'lifeos_[a-z_]+' openclaw/skills/Telos/SKILL.md openclaw/skills/ISA/SKILL.md | sort -u` lists only names from contracts.tools in openclaw.plugin.json.
Out of scope: upstream originals, templates, src/.
Depends on: tasks 3, 4. Same file tree as 23 but different files, so it can run in parallel with 23.
```

---

# PHASE 5: Deployment

### Task 25
```
Task: Add a deploy-time check that the manifest, package.json and entry agree (a release-consistency test).
Files: /home/user/LifeOS/openclaw/test/release.test.ts
Requirements:
1. Test first. Asserts: manifest id equals the entry id in src/index.ts (import the default export); manifest `version` equals package.json `version`; package.json `openclaw.runtimeExtensions` is ["./dist/index.js"]; every `contracts.tools` name is registered by `register(fakeApi)` (collect registerTool names with injectionMode "global"); every skill path in `skills` exists.
2. A separate test, skipped with `t.skip("dist not built")` when `dist/index.js` does not exist, asserts dist/index.js exists, starts with no `import ... from "typebox"` (typebox is bundled) and contains `openclaw/plugin-sdk/plugin-entry` as the only external import.
Checks to run:
- STD.
Out of scope: build script.
Depends on: task 21.
```

### Task 26
```
Task: Add the build script (scripts/build.mjs) and commit the built dist/ so the plugin runs from a read-only mount with no npm install, with a smoke test.
Files: /home/user/LifeOS/openclaw/scripts/build.mjs, /home/user/LifeOS/openclaw/dist/index.js, /home/user/LifeOS/openclaw/test/build.test.ts
Requirements:
1. Test first (failing): test/build.test.ts runs `node scripts/build.mjs` into the default dist/, then builds a "mount" in a temp dir containing only openclaw.plugin.json, package.json, dist/, skills/ and templates/ copied from openclaw/, and a stub `node_modules/openclaw/plugin-sdk/plugin-entry.js` plus its package.json (the stub exports `definePluginEntry = (x) => x`). It dynamic-imports `<mount>/dist/index.js` and asserts the default export has the manifest id and calls through register with a fake api without throwing. There must be no `node_modules/typebox` in the mount (the bundle must not need it).
2. build.mjs uses the esbuild JS API: entry src/index.ts, bundle true, platform node, target node22, format esm, outfile dist/index.js, external ["openclaw", "openclaw/*"], legalComments none, no sourcemap, banner none. It prints `build: ok <bytes>` and exits non-zero on error. It must not write outside dist/.
3. Commit dist/index.js built from the final src (rebuild after all src tasks are accepted, as the last step). The orchestrator reruns `npm run build` at the end and `git diff --exit-code -- openclaw/dist` must be clean.
4. Add to scripts/build.mjs a `--check` flag that builds into memory and exits 1 if the result differs from the committed dist/index.js (used for freshness checks).
Checks to run:
- (test first) `node --import tsx --test test/build.test.ts` fails first.
- STD.
- `cd /home/user/LifeOS/openclaw && npm run build && git diff --exit-code -- dist && node scripts/build.mjs --check`
- `node --check scripts/build.mjs && node --check dist/index.js`
- `grep -nE "from ['\"]typebox['\"]" dist/index.js` prints nothing.
- OPTIONAL: `npm install --no-save openclaw@2026.11.11 && npm run typecheck:real` or SKIPPED (<reason>); restore node_modules afterwards with `npm install`.
Out of scope: src changes. If the build reveals a src problem, report BLOCKED with the error.
Depends on: tasks 21, 25 (and 23, 24 for the validate step).
```

### Task 27
```
Task: Add the example OpenClaw config and the mount verification script under openclaw/deploy/.
Files: /home/user/LifeOS/openclaw/deploy/openclaw.config.example.json, /home/user/LifeOS/openclaw/deploy/verify-mount.sh, /home/user/LifeOS/openclaw/test/deploy.test.ts
Requirements:
1. Test first. test/deploy.test.ts parses the example config and asserts: `plugins.load.paths` contains "/opt/openclaw-plugins/lifeos"; `plugins.allow` contains "lifeos"; `plugins.entries.lifeos.enabled` is true; `plugins.entries.lifeos.hooks.allowConversationAccess` is true; `plugins.entries.lifeos.config` validates against the manifest configSchema with ajv (via validateConfig from scripts/validate.mjs) and contains injectionMode "agent", an injectionAgents array, verificationMode "soft", dataDir "/data/lifeos"; `agents.entries.<agent>.tools.allow` includes all four tool names; global `tools.allow` is not "*" (the doc note says plugin tools outside plugins.allow stay unavailable). Tests also assert the file has no `~/`, no `homedir`, and no secrets.
2. The example is plain JSON (JSON5 parsing is unconfirmed) with no comments; explanatory notes go in the README (task 29) and in a top-level `"_note"` string key only if the schema allows it; otherwise omit.
3. verify-mount.sh (bash, `set -euo pipefail`, takes the plugin dir as $1 defaulting to /opt/openclaw-plugins/lifeos and the expected uid as $2 defaulting to 1001): checks that openclaw.plugin.json and dist/index.js exist; that every file under the dir is owned by the expected uid (`find ... ! -uid`); that no node_modules is required (dist has no bare `typebox` import); that the dir is not writable by the current user when run read-only (print a warning only); and that no file is world-writable. It writes nothing anywhere and prints `OK` or each failure, exiting 1 on failure.
4. The script contains no `sudo`, `chown`, `chmod`, `rm`, `mkdir`, or redirections to files (a test greps for these).
Checks to run:
- (test first) `node --import tsx --test test/deploy.test.ts` fails first.
- STD.
- `bash -n deploy/verify-mount.sh`
- OPTIONAL: if shellcheck is installed, `shellcheck deploy/verify-mount.sh`; otherwise `SKIPPED (shellcheck not installed)`.
- `bash deploy/verify-mount.sh /home/user/LifeOS/openclaw $(id -u)` prints OK or failures; report the output (a non-zero result due to node_modules or uid is acceptable to report, since this is a dev tree).
Out of scope: Docker, README, build.
Depends on: tasks 3, 4, 26.
```

### Task 28
```
Task: Add the Docker Compose example showing a read-only plugin mount, UID 1001 and the /data volume.
Files: /home/user/LifeOS/openclaw/deploy/compose.example.yaml
Requirements:
1. One service named "openclaw-gateway" with `user: "1001:1001"`, `read_only: true` for the root fs, the plugin dir mounted `:ro` at /opt/openclaw-plugins/lifeos from `./openclaw` (note: the host dir must be owned by uid 1001), a named volume `lifeos-data` mounted at /data (read-write, the only writable path besides tmpfs /tmp), and the openclaw config file mounted `:ro`. No `privileged`, no extra capabilities, no host network, no bind of any home directory.
2. Image name is a placeholder `ghcr.io/example/openclaw:REPLACE_ME` with a comment that the image and tag are the operator's choice.
3. A `volumes:` section declares `lifeos-data`. A comment block lists the three operator steps: seed templates into /data/lifeos/telos, set ownership to 1001, run `verify-mount.sh`.
4. YAML is plain and parses (see checks). No secrets and no real hostnames.
5. Include a one-line comment that the Dockerfile is not provided on purpose, because the plugin is mounted rather than baked into the image (decision recorded in the deployment README).
Checks to run:
- `python3 -c "import yaml,sys;d=yaml.safe_load(open('/home/user/LifeOS/openclaw/deploy/compose.example.yaml'));s=d['services']['openclaw-gateway'];assert s['user']=='1001:1001';assert any(v.endswith(':ro') and '/opt/openclaw-plugins/lifeos' in v for v in s['volumes']);assert any(v.startswith('lifeos-data:/data') for v in s['volumes']);print('ok')"` (if PyYAML is missing, report `SKIPPED (no PyYAML)` and instead run `grep -c 'user: "1001:1001"'` and `grep -c ':ro'`.)
- OPTIONAL: `docker compose -f openclaw/deploy/compose.example.yaml config -q` if docker is installed, else `SKIPPED (docker not installed)`.
- STD.
- `grep -nEi 'privileged|network_mode: *host|cap_add|/root|/home/' openclaw/deploy/compose.example.yaml` prints nothing.
Out of scope: a Dockerfile, CI.
Depends on: task 27 (file names referenced).
```

### Task 29
```
Task: Write the deployment README at openclaw/README.md.
Files: /home/user/LifeOS/openclaw/README.md
Requirements:
1. Sections: Overview (what the plugin does, what it deliberately does not: no Claude Code hooks, no macOS, no Pulse); Layout (src, dist, skills, templates, deploy, AUDIT.md, legacy/ pointer); Configuration (a table of every configSchema key with type, default and meaning, generated by hand from openclaw.plugin.json, and a test-free statement that the table must match); Behaviour choices (injectionMode, verificationMode soft vs strict, sync adapter stub); Tools (the four tools by name, optional, and how allowlisting works per the verified API); Hooks (before_prompt_build, agent_end, tool_result_persist, and the rule that tool_result_persist is synchronous); Deployment (GitOps, read-only mount, plugins.load.paths, the example config snippet reproduced from deploy/openclaw.config.example.json, the conversation-access requirement, tool allowlisting, plugins.allow); Ownership and UID 1001 (files owned by the gateway uid, verify-mount.sh, /data volume, the plugin writes only under dataDir); Build (npm run build, dist committed, `--check`, why: no npm install at load time); Seeding TELOS (operator step, templates are placeholders); Smoke checklist for a live gateway (`openclaw plugins inspect lifeos --runtime --json`, `openclaw plugins reload lifeos`, enable debug logging to capture the before_prompt_build and agent_end event keys, confirm a hook fires only with allowConversationAccess true, confirm loading from a read-only mount, confirm `openclaw/plugin-sdk/plugin-entry` resolves from the mounted dir, confirm tools are visible only to allowlisted agents); Known unverified items (copied from the AUDIT.md appendix list plus the extra bullet); Typecheck note (shim vs real package, `npm run typecheck:real`).
2. State the Node requirement (24.16.0+ or 26.1.0+ for the gateway per the appendix; 22 is only the dev/test floor used here) and the openclaw version the shim and notes were verified against (2026.11.11 on npm, docs checked 2026-11-28).
3. The README does not claim anything marked unverified in the appendix as fact. Every command in it must exist in the verified appendix or in package.json scripts.
4. No `~/.claude`, `homedir()`, personal data or real hostnames. Paths in examples are /opt/openclaw-plugins/lifeos and /data/lifeos.
Checks to run:
- STD (README is not in the grep paths, but run the whole STD to be sure nothing else changed).
- `cd /home/user/LifeOS/openclaw && node -e "const m=require('./openclaw.plugin.json');const t=require('fs').readFileSync('README.md','utf8');const miss=Object.keys(m.configSchema.properties).filter(k=>!t.includes('\`'+k+'\`'));if(miss.length){console.log('MISSING',miss);process.exit(1)}"`
- `node -e "const t=require('fs').readFileSync('README.md','utf8');for(const n of ['lifeos_memory_write','lifeos_memory_search','lifeos_telos_read','lifeos_verify_record','allowConversationAccess','plugins.load.paths','UID 1001','verify-mount.sh']){if(!t.includes(n)){console.log('MISSING',n);process.exit(1)}}"`
- `grep -nE '~/\.claude|homedir\(\)' README.md` prints nothing.
Out of scope: code, config files, the compose file.
Depends on: tasks 26, 27, 28.
```

---

## Dependency and parallelism note

- **Phase 1 order:** 1, then 2, then 3, then 4. Task 5 needs 2 and 3. The orchestrator commits each task separately. Task 1 can start immediately and is the only task that does not depend on the scaffold. Tasks 2 and 3 touch different files but 3's checks assume 2's `npm install`, so run them in order.
- **Phase 2:** 6, 7, 8 are strictly sequential, because they share the git index and each needs its own commit. The orchestrator runs them. Task 9 follows, and it needs the three commit hashes. Phase 2 needs task 1 reviewed (the move list is final only after review). It does not need tasks 2 to 5, so it could run while Phase 1 tasks 2 to 5 are in progress. It is safer to run it after task 5, because both touch the git index and the commit stream. Before the moves and after, the orchestrator reruns `npm run typecheck`, `npm test` and `npm run validate` in `openclaw/` (task 14's repo-root-walking test is skipped if the upstream file has moved).
- **Phase 3:** 10 first. Then 11, 13 and 14 in parallel (14 only needs task 5). 12 needs 11. 15 needs 10, 12 and 14. 16 needs 11, 12, 13 and 15. Tasks 10 to 16 all touch different files except `src/index.ts` and `test/index.test.ts`, which are touched only by 16 here (and by 21 later).
- **Phase 4:** 17, 18 and 19 are parallel, and each needs only task 12. 20 needs 19. 21 needs 16 to 20, and it edits `src/index.ts` and `test/index.test.ts`, so run it alone. 22, 23 and 24 are content-only and parallel with everything in phases 3 and 4. They need task 3 and task 4, and 24 needs the final tool names (fixed in this plan, so it needs no code task). Tasks 23 and 24 write different directories, so they are parallel with each other.
- **Phase 5:** 25 needs 21. 26 needs 21, 23, 24 and 25, and it must run last in code terms, so `dist/` matches the final `src/`. 27 needs 26. 28 needs 27. 29 needs 26, 27 and 28. Tasks 28 and 27 touch different files, but 28 references 27's file names, so run 27 first. Any later change to `src/` after 26 requires rerunning `npm run build` and re-committing `dist/` in the same task.
- **Review notes for the orchestrator:**
  - Tasks 6 to 8 diffs must be reviewed with `git diff HEAD -M --summary`. The supervisor's "diff" is the rename summary, not a content diff.
  - Every Phase 3 to 5 review expects `npm run typecheck`, `npm test`, `npm run validate`, the grep check and the file-type checks to be rerun by the supervisor.
  - Optional checks use `SKIPPED (<reason>)` only if the brief marks them optional. Only the `typecheck:real` and the shellcheck/docker/PyYAML lines are optional.
- **Not verifiable here:** all live-gateway behaviour. Hook event and ctx field names, the read-only mount load, `openclaw/plugin-sdk/plugin-entry` resolution from a mounted path, and `agents.entries.<id>.tools` handling of plugin tool ids are unverified. The code reads event fields defensively, and the README (task 29) carries the smoke checklist. Treat "Phase 5 complete" as "ready for a live smoke test", not "verified in a gateway".

Architect gate: none
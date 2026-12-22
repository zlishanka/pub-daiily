---
title: ECC scripts and install/runtime engine review
description: Review of the scripts/ component of ECC, its installer engine, and how each harness is handled
aliases:
  - ECC scripts review
created: 2026-12-21
type: review
source: https://github.com/affaan-m/ECC
source_commit: 2cf567c
source_version: 2.2.3
tags:
  - ecc
  - claude-code
  - scripts
  - installer
  - harness
---

# ECC scripts and install/runtime engine review

> [!info] Scope
> - **Source:** [github.com/affaan-m/ECC](https://github.com/affaan-m/ECC) at commit 2cf567c (2026-12-21).
> - **Package:** `ecc-universal` 2.2.3 (`package.json`, `VERSION`).
> - **Paths:** all paths below are repo-relative.
> - **Other harnesses:** facts are derived from ECC's own adapters, transforms, installers and docs, not from outside knowledge.

> [!info]- Counts used here (from the clone)
> - 78 entries in `scripts/`
> - 58 JS files directly in `scripts/` plus subtrees (`scripts/lib`, `scripts/hooks`, `scripts/ci`, `scripts/codex`, `scripts/antigravity`, `scripts/dsh`, `scripts/codex-git-hooks`)
> - 17 schemas
> - 7 manifest entries (`manifests/`)
> - 49 install modules
> - 97 install components
> - 7 profiles
> - 22 install targets
> - 581 `*.test.js` files under `tests/`

> [!abstract]- Jump to a harness
> | Harness | How it works | What you must do |
> |---|---|---|
> | Claude Code | [[#4.1 Claude Code (claude, claude-project)\|4.1]] | [[#Setup: Claude Code\|5.3]] |
> | Codex | [[#4.2 Codex (codex)\|4.2]] | [[#Setup: Codex\|5.3]] |
> | Gemini CLI | [[#Gemini CLI\|4.3]] | [[#Setup: Gemini CLI\|5.3]] |
> | Antigravity | [[#Antigravity\|4.3]] | [[#Setup: Antigravity\|5.3]] |
> | Cursor | [[#4.4 Cursor (cursor)\|4.4]] | [[#Setup: Cursor\|5.3]] |
> | OpenCode | [[#4.5 OpenCode (opencode)\|4.5]] | [[#Setup: OpenCode\|5.3]] |
> | GitHub Copilot | [[#4.6 GitHub Copilot (copilot)\|4.6]] | [[#Setup: Copilot CLI\|5.3]] |
> | Grok | [[#Grok\|4.7]] | [[#Setup: Grok\|5.3]] |
> | Kimi | [[#Kimi\|4.7]] | [[#Setup: Kimi\|5.3]] |
> | Mistral Vibe, Continue, AtomCode | [[#Skill-only targets: Mistral Vibe, Continue, AtomCode\|4.7]] | [[#Setup: Mistral Vibe, Continue, AtomCode\|5.3]] |
> | Other targets | [[#4.7 Other targets in the registry\|4.7]] | |
>
> Side by side: [[#8. Portability summary]]. Gaps: [[#9. Not verified / open questions]].

## 1. What it is

"Scripts" in ECC is not a single content type like agents or skills. It is the Node.js engine that does four jobs.

### 1.1 The four jobs

#### Selective installer

`scripts/install-apply.js` (via `install.sh`, `install.ps1`, or the `ecc` CLI):

1. resolves a profile or module list from `manifests/`
2. plans file operations for one install target
3. applies them
4. records an install-state file

#### Lifecycle tooling

`doctor`, `repair`, `uninstall`, `list-installed`, `auto-update` and `status` read that install-state and reconcile disk against it.

#### Hook and runtime library

- **Where:** `scripts/hooks/*.js` (about 70 files) and `scripts/lib/*`.
- **Role:** what hooks, commands and skills actually execute at runtime.
- **Includes:** hook dispatchers, session store, package-manager detection, GateGuard, memory vault, and so on.

#### Repo quality gates

- **Where:** `scripts/ci/*` validators, run in `npm test`.
- **Covers:** agents, commands, rules, skills, hooks, manifests, personal paths, skill host compatibility.

### 1.2 Runtime and dependencies

- **Language:** everything is plain CommonJS Node.
- **Node version:** `engines.node` is `>=18`.
- **Only runtime dependencies** (`package.json` `dependencies`): `@iarna/toml`, `ajv`, `js-yaml`, `sql.js` and `zod`.
- **A few optional Python paths:**
  - `scripts/config-health.py`
  - `scripts/hooks/insaits-security-monitor.py`
  - `ecc_dashboard.py`
- **A few optional Bash paths:**
  - `scripts/sync-ecc-to-codex.sh`
  - `scripts/gan-harness.sh`
  - `scripts/orchestrate-codex-worker.sh`
  - `scripts/release.sh`

## 2. How it is defined

### 2.1 CLI entry points

#### `bin` entries

`package.json` `bin`:

```json
"bin": {
  "ecc": "scripts/ecc.js",
  "ecc-control-pane": "scripts/control-pane.js",
  "ecc-install": "scripts/install-apply.js",
  "ecc-memory-mcp": "scripts/memory-mcp.mjs",
  "ecc-plan-canvas": "scripts/plan-canvas.js",
  "ecc-ui-canvas": "scripts/ui-canvas.js",
  "ecc-universal": "scripts/ecc.js"
}
```

#### The `ecc` dispatcher

- `scripts/ecc.js` is a thin dispatcher. It holds a `COMMANDS` table mapping a subcommand to a script and spawns it.
- **Primary commands** (the `PRIMARY_COMMANDS` array):
  - `setup`, `welcome`, `install`, `plan`, `catalog`, `consult`, `profile`, `control-pane`
  - `ito`, `nasiko`, `memory`, `list-installed`, `doctor`, `feedback`, `repair`, `auto-update`
  - `status`, `platform-audit`, `security-ioc-scan`, `sessions`, `work-items`, `session-inspect`, `loop-status`, `uninstall`
- **With no subcommand,** args are routed to `install` (so `ecc typescript` is the legacy language install).
- **`--dry-run` before the command** sets `ECC_DRY_RUN=1`.

#### Shipped but not on `bin`

These entrypoints are shipped via `package.json` `files`:

- `install.sh`
- `install.ps1`
- `scripts/setup-package-manager.js`
- `scripts/sync-ecc-to-codex.sh`
- `scripts/gemini-adapt-agents.js`
- `scripts/qwen-adapt-agents.js`
- `scripts/grok-install.js`
- `scripts/codex/*`

### 2.2 Manifests (what gets installed)

Three JSON files in `manifests/` plus support dirs. All are validated by `schemas/install-*.schema.json` and `scripts/ci/validate-install-manifests.js`.

#### Manifest files

- **`manifests/install-modules.json`:** 49 modules. Each has:
  - `id`
  - `kind` (rules, agents, commands, hooks, platform, skills, orchestration, docs)
  - `defaultInstall`
  - `cost` (light/medium/heavy)
  - `stability` (stable/beta/experimental)
  - `targets` (array of install-target ids)
  - `paths` (repo-relative sources)
  - `dependencies`
- **`manifests/install-profiles.json`:** 7 profiles: `minimal`, `opencode`, `core`, `developer`, `security`, `research`, `full`.
- **`manifests/install-components.json`:** 97 user-facing component ids.
  - Grouped by family: capability 23, skill 19, language 14, agent 13, locale 13, framework 9, baseline 6.
  - Used by `--with` / `--without`, for example `capability:machine-learning`, `framework:nextjs`, `baseline:rules`.

#### Support dirs and files

- **`manifests/install-assets/`:** small generated or fixed files the installer writes. For example `commonjs-scripts-package.json`, `config-health-hooks.json`, `copilot-plankton-quality-skill.md`.
- **Used by `ecc profile` and the Pi build, not by the classic installer:**
  - `manifests/context-packs/`
  - `manifests/context-profiles/` (`lean@1.json`, `full@1.json`)
  - `manifests/pi-core.json`

#### Module excerpt

Real module excerpt (reconstructed from `manifests/install-modules.json`):

- **`rules-core`** (kind: rules)
  - **Paths:** `rules`
  - **Targets include:** claude, claude-project, cursor, copilot, antigravity(-home), codebuddy, joycode, qwen, zed, hermes, openclaw, kimi(-home), adal
  - **Not:** codex, gemini, opencode
- **`agents-core`** (kind: agents)
  - **Paths:** `.agents`, `agents`, `AGENTS.md`
  - **Targets include:** claude(-project), cursor, antigravity(-home), codex, copilot, codebuddy, joycode, qwen, zed, hermes, openclaw, kimi(-home), adal
  - **Not:** gemini, opencode
- **`commands-core`** (kind: commands)
  - **Paths:** `commands` plus 9 helper script paths
  - **Targets include:** claude(-project), cursor, copilot, antigravity(-home), opencode, codebuddy, joycode, qwen, zed, hermes, openclaw, kimi(-home), adal
  - **Not:** codex, gemini
- **`hooks-runtime`** (kind: hooks)
  - **Paths:** `hooks`, `scripts/hooks`, `scripts/lib`
  - **Targets:** claude(-project), cursor, opencode, codebuddy, antigravity(-home) only
- **`platform-configs`** (kind: platform)
  - **Paths:** `.claude-plugin`, `.codex`, `.cursor`, `.gemini`, `.opencode`, `.pi`, `.qwen`, `.zed`, `mcp-configs`, `.hermes`, `.openclaw`, `.kimi`, `.adal`, three scripts
  - **Targets:** 18 targets including codex and gemini
- **`shared-script-utils`** (kind: platform)
  - **Paths:** `scripts/lib/utils.js`, `agent-data-home.js`, `path-safety.js`
  - **Targets:** all, including codex and gemini
- **`hermes-hooks`** (kind: hooks)
  - **Paths:** `hooks/hermes`, `docs/HERMES-HOOKS.md`
  - **Targets:** hermes, openclaw

#### Profiles

Module lists from `manifests/install-profiles.json`:

| Profile | Modules |
|---|---|
| `minimal` | rules-core, agents-core, commands-core, platform-configs, workflow-quality (no hook runtime) |
| `opencode` | commands-core, platform-configs, workflow-quality |
| `core` | minimal plus hooks-runtime |
| `developer` | core plus framework-language, database, orchestration |
| `security` | core plus security |
| `research` | core plus research-apis, business-content, social-distribution |
| `full` | all 36 classified modules (locale docs modules are separate `docs-*`) |

### 2.3 Install request and config file

#### CLI flags

`scripts/lib/install/request.js` parses:

- **Languages:** positional language names (legacy)
- **What to install:** `--target`, `--profile`, `--modules`, `--with`, `--without`, `--skills`, `--locale`
- **Config:** `--config <path>`
- **Hooks and consent:** `--enable-hooks`, `--no-hooks`, `--trust`, `--consent-hooks`, `--consent-mcp <ids>`
- **Source and output:** `--source-sha`, `--dry-run`, `--json`

`ECC_DRY_RUN` must be exactly `0` or `1`.

#### Project config: `ecc-install.json`

A project can pin intent in this file.

- **Validated by:** `schemas/ecc-install-config.schema.json`.
- **Fields:** `version: 1`, `target` enum of 22 values, `profile`, `modules`, `include`/`exclude` components.
- **Auto-loading:** `findDefaultInstallConfigPath` loads it when no language args or `--config` are given.

#### Restrictions

- `--locale` is only accepted for `claude` and `claude-project` (it throws otherwise).
- The legacy language mode only supports four targets: `LEGACY_INSTALL_TARGETS = ['claude','claude-project','cursor','antigravity']`.

### 2.4 Install target adapter (the key abstraction)

#### Adapter shape

- **Built by:** `createInstallTargetAdapter` in `scripts/lib/install-targets/helpers.js`. Each target is a frozen object.
- **Registered in:** `scripts/lib/install-targets/registry.js` (`ADAPTERS`, 22 entries).
- **Declares:** `id`, `target`, `kind` (`home` or `project`), `rootSegments`, `installStatePathSegments`, `nativeRootRelativePath`.
- **May override:** `planOperations`, `validate`, `supportsModule`, `resolveRoot`, `prepareSource`.

#### Default behavior

For each selected module path:

1. Skip paths owned by another platform (`PLATFORM_SOURCE_PATH_OWNERS`). For example, `.cursor` is foreign to everything except cursor.
2. Emit a `copy-path` operation to `<root>/<same relative path>`.

If the source is the adapter's own native root (for example `.codex` for codex), the strategy becomes `sync-root-children`: its children are placed directly in the target root.

#### Operation shape

- **Fields:** `kind`, `moduleId`, `sourceRelativePath`, `destinationPath`, `strategy`, `ownership` (default `managed`), `scaffoldOnly`, optional `contentTransform`, and after apply a `contentSha256`.
- **Kinds seen in lifecycle code:** `copy-file`, `render-template`, `merge-json`, `update-claude-settings`, `remove`.

### 2.5 Install-state (ownership record)

#### Schema

`schemas/install-state.schema.json` (`schemaVersion: "ecc.install.v1"`). Required:

- `installedAt`
- `target {id, root, installStatePath}`
- `request` (profile, modules, include/exclude components, legacy flags, `hookConsent`, `trust`, `consentMcp`)
- `resolution {selectedModules, skippedModules}`
- `source {repoVersion, repoCommit, manifestVersion}`
- `operations[]`

`update-claude-settings` operations must carry `managedHooks` (hook ids ECC put into `settings.json`), enforced by an `allOf` rule in the schema.

#### Location

From each adapter's `installStatePathSegments`:

- **claude, claude-project and grok:** `<target root>/ecc/install-state.json`
- **all others:** `<target root>/ecc-install-state.json`

#### Separate SQLite state store

> [!note] Distinct from install-state
> - **Engine:** SQLite via `sql.js`, no native build.
> - **Location:** `.claude/ecc/state.db` by default (`scripts/lib/state-store/index.js`, `DEFAULT_STATE_STORE_RELATIVE_PATH`).
> - **Holds:** sessions, skill runs, governance events and a projection of install health.
> - **Read by:** `ecc status` and `ecc sessions`.

## 3. Inventory

### 3.1 CLI scripts in `scripts/`

58 top-level `.js`, 78 entries total.

- **Install and lifecycle:** install-apply, install-plan, install-guided, doctor, repair, uninstall, list-installed, auto-update, status
- **Setup and discovery:** setup, welcome, catalog, consult, profile
- **Memory, sessions and work:** memory, sessions-cli, work-items
- **Audits and release:** platform-audit, harness-audit, harness-adapter-compliance, release gates
- **Other tools:** ito, nasiko, claw, control-pane, plan-canvas, ui-canvas

### 3.2 Harness helpers

One per harness that needs it.

- **Codex:**
  - `sync-ecc-to-codex.sh`
  - `scripts/codex/*` (merge-codex-config, merge-mcp-config, check-plugin-cache, legacy-sync-state, git hook installer)
- **Antigravity:** `scripts/antigravity/hook-bridge.js`
- **Gemini, Qwen, Grok:** `gemini-adapt-agents.js`, `qwen-adapt-agents.js`, `grok-install.js`
- **Builds:** `build-opencode.js`, `build-opencode-agents.js`, `build-devin-plugin.js`, `build-pi-core.js`
- **Conversion:** `agent-convert.js`

### 3.3 `scripts/hooks/`

About 70 files.

- **Dispatchers:** `pre-bash-dispatcher.js`, `post-bash-dispatcher.js`, `posttooluse-dispatcher.js`, `bash-hook-dispatcher.js`
- **Runner:** `run-with-flags.js`
- **Hooks:** GateGuard, session start/end, cost tracker, observe runner, config protection, MCP health check, statusline

### 3.4 `scripts/lib/`

About 120 entries.

- **Install engine:** `install-executor.js` (588 lines), `install-lifecycle.js` (2130 lines), `install-state.js`, `install-manifests.js`
- **`install/`:** 28 modules: transforms, ownership guard, guarded write, contained fs, settings lock
- **`install-targets/`:** 25 files
- **Also:** `state-store/`, `session-adapters/`, `memory-vault`, `package-manager.js`, `hook-flags.js`, `resolve-ecc-root.js`, and more

### 3.5 `scripts/ci/`

28 files, 19 are validators run by `npm test`. See [[#7. Quality gates (CI validators)|section 7]].

### 3.6 Schemas

17 in total:

- **Install:** `ecc-install-config`, `install-components`, `install-modules`, `install-profiles`, `install-state`
- **Context:** `capsule-envelope`, `context-carrier`, `context-pack-registry`, `context-profile`
- **Hooks:** `hooks-metadata`, `hooks`
- **Other:** `agent`, `memory`, `package-manager`, `plugin`, `provenance`, `state-store`

### 3.7 Tests

581 JS test files.

| Directory | Files |
|---|---|
| `tests/lib` | 227 |
| `tests/scripts` | 109 |
| `tests/hooks` | 101 |
| `tests/ci` | 53 |
| `tests/skills` | 29 |
| `tests/docs` | 28 |

- **Plus:** commands, docker, integration, pi, security, workflows.
- **Plus pytest files** at `tests/test_*.py`.
- **Runner:** `tests/run-all.js` (supports `ECC_TEST_SKIP`, `ECC_TEST_ONLY`, `ECC_TEST_SERIAL`, `ECC_TEST_JOBS`).

### 3.8 CI workflows

15 files in `.github/workflows/`: ci, reusable-validate, reusable-test, release, supply-chain-watch, npmscan, pr-burst-guard, issue-submission-guard, and others.

## 4. How it works on each harness

ECC has two distinct delivery channels, and the scripts engine only serves one of them.

#### Native plugin channel

- **Harnesses that ship plugin manifests:**
  - Claude Code (`.claude-plugin/`)
  - Codex (`.codex-plugin/`)
  - Qoder (`.qoder-plugin/`)
  - Grok (`.grok-plugin/`)
  - Antigravity (`.antigravity-plugin/`)
  - Devin (`plugins/devin/`)
- **The harness owns the install.**
- **ECC scripts run only as hook payloads,** resolved via `CLAUDE_PLUGIN_ROOT` / `ECC_PLUGIN_ROOT` (`scripts/lib/resolve-ecc-root.js`).

#### Managed installer channel

- `install-apply.js` copies content into a harness directory and records install-state.
- This is what `--target` selects.

> [!note] How to read "Dropped" below
> Where "Dropped" names content, it is derived from:
> - the module `targets` lists in `manifests/install-modules.json` (a module that does not list the target is skipped and appears in `resolution.skippedModules`)
> - the adapter's `planOperations`

### 4.1 Claude Code (claude, claude-project)

Targets `claude` and `claude-project`.

#### Landing and mapping

- **`claude`** writes under `$CLAUDE_CONFIG_DIR` if set, otherwise `~/.claude/`.
  - `claude-home.js` handles `~` expansion and WSL Windows-path conversion.
- **`claude-project`** writes `./.claude/`.
- **State:** `<root>/ecc/install-state.json`.
- **Mapping** (`getClaudeManagedDestinationPath`):
  - `rules/**` to `<root>/rules/ecc/**`
  - `skills/**` to `<root>/skills/**` (flat)
  - `docs/**` kept
  - everything else (agents, commands, scripts, mcp-configs) scaffolds at its relative path (`<root>/agents`, `<root>/commands`, `<root>/scripts`)

#### Hooks merge

- `hooks/hooks.json` is **not copied**.
- `planClaudeHooksOperations` emits an `update-claude-settings` operation with strategy `merge-hook-ids`.
- It merges ECC hook entries into `<root>/settings.json` under a lock (`claude-settings-lock.js`).
- It records `managedHooks`, so uninstall removes only those.
- The allowed event list in `claude-settings.js` has 18 names.

`hooks/hooks.json` has 31 hook entries across 8 events:

| Event | Entries |
|---|---|
| PreToolUse | 10 |
| Stop | 8 |
| SessionStart | 3 |
| PostToolUseFailure | 3 |
| UserPromptSubmit | 2 |
| PostToolUse | 2 |
| SessionEnd | 2 |
| PreCompact | 1 |

#### Transforms and extras

- **Namespace:** `claude-manual-plugin-namespace` (`install/plugin-namespace.js`) strips the `ecc:` prefix from copied markdown.
  - The plugin exposes `ecc:planner` and `/ecc:plan`, while a manual install uses bare names.
- **Links:** Markdown relative links are rewritten by `install/link-rewrite.js`.
- **CommonJS marker:** a `scripts/package.json` marking the scripts dir CommonJS is added when scripts are installed (`commonjs-scripts-package.json`).
  - This way a host project with `"type": "module"` does not break hooks.
- **Config-health module:** adds a SessionStart hook through a separate `manifests/install-assets/config-health-hooks.json` merge.

#### Plugin route

- `/plugin marketplace add https://github.com/affaan-m/ECC` then `/plugin install ecc@ecc` (README).
- `ecc setup` is the guided wizard for the plugin (`scripts/setup.js`, `scripts/lib/claude-plugin-setup.js`).

**Dropped:** nothing; this is the primary target.

### 4.2 Codex (codex)

Target `codex`.

#### Codex landing and mapping

- **Landing:** `~/.codex/` (`codex-home.js`).
- **State:** `~/.codex/ecc-install-state.json`.
- **Excluded:** `.agents` (`HOME_INSTALL_EXCLUDED_SOURCE_PATHS`), because Codex never reads `.agents` under its home.
- **Mapping:** `.codex` (module `platform-configs`) uses `sync-root-children`. So `.codex/config.toml`, `.codex/AGENTS.md`, `.codex/agents/*.toml` land at `~/.codex/`.
- **Extra config operation:** the codex-home adapter then writes `.codex/user-config.example.toml` over `~/.codex/config.toml`. The code comment says only the user reference survives.
- **Protection of user edits:** `scripts/lib/install/codex-user-config.js` compares digests before overwriting:
  - `config.toml`
  - `strict.config.toml`
  - `yolo.config.toml`
  - `AGENTS.md`

#### Which modules apply to Codex

- **Target codex:** agents-core, platform-configs, shared-script-utils, workflow-quality and most skill modules.
- **Do not:** rules-core, commands-core, hooks-runtime.
- **Result:** no rules, no slash commands and no ECC hook runtime are installed by `--target codex`.

#### Codex agents

- `agents-core` copies `agents/` and `AGENTS.md` (the Claude-format markdown agents) into `~/.codex/`.
- The README capability table nonetheless states "Claude agent files are not installed as roles".
- Codex roles are the three TOML files in `.codex/agents/`: `explorer.toml`, `reviewer.toml`, `docs-researcher.toml`.
- They are registered in `.codex/config.toml` under `[agents.*]` with `max_threads = 6`, `max_depth = 1`.

> [!warning] Not observed
> I could not run an install to see which files actually end up where.

#### Native alternative (the README's preferred route)

- **Install:** `codex plugin marketplace add affaan-m/ECC` and `codex plugin add ecc@ecc`.
- **Verify:** `node scripts/codex/check-plugin-cache.js`.
- **Hooks:** come from `hooks/codex-hooks.json`, which has a single `SessionStart` entry.
- **Trust:** Codex hook trust is Codex-owned.

#### Legacy sync script

`scripts/sync-ecc-to-codex.sh` (618 lines) is labeled "deprecated compatibility" in the README. It:

- backs up `~/.codex`
- merges ECC `AGENTS.md` between `<!-- BEGIN ECC -->` and `<!-- END ECC -->` markers
- generates prompt files from `commands/*.md` into `~/.codex/prompts`
- merges MCP servers into `config.toml` through `scripts/codex/merge-mcp-config.js` (add-only, uses `@iarna/toml`)
- installs global git pre-commit and pre-push hooks
- writes an ownership manifest (`legacy-sync-state.js`, schema `ecc.codex-legacy-sync.v1`)

**Removal:** `ecc uninstall --legacy-codex-sync`.

> [!warning] README guidance
> Do not combine the sync script with the marketplace plugin.

### 4.3 Gemini CLI (gemini) and Antigravity

#### Gemini CLI

Target `gemini`. Adapter `gemini-project.js` is a 10-line default adapter.

- **Root:** `./.gemini/`
- **State:** `./.gemini/ecc-install-state.json`
- **Modules that apply** (only those listing `gemini`): `platform-configs`, `shared-script-utils`, `skill-unified-memory`, `ito-compute`, `nasiko-control-plane`.
- **Modules that do not list gemini:** `rules-core`, `agents-core`, `commands-core`, `hooks-runtime` and the bulk of the skill modules.
- **Result:**
  - `.gemini/GEMINI.md`, the project instruction file. It says "Gemini support is currently focused on a strong project-local instruction layer".
  - `mcp-configs/` under `.gemini/`
  - the package-manager helper scripts
  - a few skills
- **Not installed:** no agents, rules, commands or hooks.

**Optional manual step:** `node scripts/gemini-adapt-agents.js [agents-dir]` (default `./.gemini/agents`).

- It strips `color:` and rewrites `tools:` to Gemini names:

| Claude tool | Gemini name |
|---|---|
| Read | `read_file` |
| Write | `write_file` |
| Edit | `replace` |
| Bash | `run_shell_command` |
| Grep | `grep_search` |
| Glob | `glob` |
| WebSearch | `google_web_search` |
| WebFetch | `web_fetch` |

- It rejects unknown flags because it edits in place.
- Nothing in the installer calls it, so agents are not placed in `.gemini/agents` by `--target gemini`.

#### Antigravity

README treats it as Gemini-family; the home dir is under `.gemini`.

**`antigravity` (project):**

- **Root:** `./.agents/`
- **Supports:** rules, commands (as workflows), agents, skills, hooks, `scripts/hooks`, `scripts/lib`, `mcp-configs`, `.mcp.json` and the package-manager detector closure.

**`antigravity-home`:**

- **Root:** `~/.gemini/config/plugins/ecc/`
- **Workflows:** go to the sibling `~/.gemini/config/workflows/`. Trusted roots are both (`resolveTrustedRoots`).
- **Writes:**
  - `plugin.json` (`buildAntigravityPluginManifest`)
  - `mcp_config.json` (`buildAntigravityMcpConfig`, includes the memory MCP runtime)
  - `hooks.json` (`buildAntigravityHooksConfig` bound to the `antigravity-hook-bridge.js` script)
  - `ecc/setup.json` with the hook profile

**Transforms:**

- **`antigravity-rule-frontmatter`** adds an activation trigger, because the adapter comment says Antigravity skips rules without one.
- **`antigravity-agent-frontmatter`** maps tool names:
  - Read to `view_file`
  - Write to `write_to_file`
  - Edit to `replace_file_content`
  - Bash to `run_command`
  - WebSearch to `search_web`
  - a CLI variant maps to `read_file`, `edit_file`, `invoke_subagent` and so on when `ANTIGRAVITY_RUNTIME=cli`
- **`antigravity-workflow-paths`**

> [!warning] README status
> "Experimental native plugin adapter"; authenticated native tool and Stop execution "remain unverified".

### 4.4 Cursor (cursor)

Target `cursor`.

- **Landing:** `./.cursor/` (project).
- **State:** `./.cursor/ecc-install-state.json`.
- **MCP:** also writes `./.cursor/mcp.json` by merge-json of the repo `.mcp.json`.

#### Cursor rules

- Each `rules/**.md` becomes `.cursor/rules/<pack>-<file>.mdc` (flattened, README.md skipped; `toCursorRuleFileName`).
- Transform `cursor-rule-frontmatter` (`install/cursor-rule.js`) rewrites frontmatter to:
  - `description`
  - `globs` (from the source `paths:`)
  - `alwaysApply`, which is `true` only for `rules/common/*` files with no globs

#### Cursor agents

Copied flat to `.cursor/agents/`, with an `ecc-` filename prefix (`cursor-agent-names.js`).

#### Cursor hooks

- `.cursor/hooks.json` plus `.cursor/hooks/` are copied from the repo's pre-built Cursor adapter.
- It has 15 Cursor event keys: `sessionStart`, `beforeShellExecution`, `afterFileEdit`, `beforeMCPExecution`, `beforeSubmitPrompt`, `subagentStart`, `preCompact`, `stop`, and others.
- These reuse the same `scripts/hooks/*` dispatchers (README calls this the "DRY adapter pattern").

#### Dropped or unchecked on Cursor

- **Dropped:** root `AGENTS.md` is deliberately not installed (adapter comment: Cursor treats nested AGENTS.md as directory context).
- **Not checked here:** commands are installed per the `commands-core` target list, but how Cursor discovers them is not checked.

> [!warning] README status
> "Beta project adapter"; agent discovery "varies by Cursor build".

### 4.5 OpenCode (opencode)

Target `opencode`.

#### OpenCode landing

- **Root**, in order (`scripts/lib/opencode-paths.js`):
  1. `OPENCODE_CONFIG_DIR`
  2. `XDG_CONFIG_HOME/opencode`
  3. `~/.config/opencode/`
- **State:** `<root>/ecc-install-state.json`.

> [!important] Hard prerequisite: build first
> - The adapter's `validate` fails with `opencode-plugin-not-built` unless `.opencode/dist/index.js`, `.opencode/dist/plugins` and `.opencode/dist/tools` exist.
> - Run `npm install && npm run build:opencode` (`scripts/build-opencode.js`) first.
> - `package.json` `main` also points at `.opencode/dist/index.js`.

#### OpenCode mapping

- `.opencode` sync-root-children into the root.
- `opencode.json` is rewritten with `opencode-home-skills-path` so skills resolve inside the config root.
- Commands come from `commands-core` and `.opencode/commands`.
- **ESM boundary:** because OpenCode's root is ESM, a CommonJS `scripts/package.json` is installed as a managed file.

#### OpenCode hooks (opt-in only)

- The `opencode` profile intentionally excludes `hooks-runtime`.
- Hooks become a plugin (`.opencode/plugins/ecc-hooks.ts`).
- Content transforms `opencode-disable-ecc-hooks` and `opencode-disable-plugin-entrypoint` exist for the declined-consent case.
- `install-lifecycle.js` raises `opencode-hook-consent-violation` if hooks appear without consent.

#### Dropped on OpenCode

- rules-core and agents-core do not list opencode.
- Agents ship as built plugin agents (`scripts/build-opencode-agents.js`), not copied markdown.

> [!warning] README status
> "Beta built plugin", "ECC ships a subset of the catalog".

### 4.6 GitHub Copilot (copilot)

Target `copilot`.

- **Landing:** `./.github/` (project).
- **Supported paths:** only those under `agents`, `skills`, `rules` plus five helper scripts (`SUPPORTED_SOURCE_PREFIXES`, `COPILOT_HELPER_PATHS`).

#### Copilot agents

- Land in `.github/agents/*.md`.
- Transform `copilot-agent-frontmatter` is an allowlist that keeps only `name` and `description`.
- `model`, `tools` and `color` are dropped, with reasons in the source comments:
  - Claude model ids would trigger "model not available" warnings
  - Claude tool names are not Copilot tool names

#### Copilot rules

- Land in `.github/instructions/ecc/<path>.instructions.md`.
- Transform `copilot-rule-frontmatter` converts `paths:` to `applyTo:`.
- `rules/README.md` is not installed.

#### Copilot skills

- Land in `.github/skills/` with `copilot-workflow-paths`.
- `plankton-code-quality` is replaced by a Copilot-specific skill plus `scripts/copilot-quality.cjs` in `.github/ecc/scripts/quality/`.

#### Dropped on Copilot

- **Hooks and commands.** Code comment: ECC hooks target Claude's event model, commands rely on slash-command argument substitution Copilot lacks.
- **No MCP config.**

> [!warning] README status
> Copilot CLI "Beta project adapter"; Copilot Chat "Instruction-only".

### 4.7 Other targets in the registry

#### Grok

- **Target:** `grok`
- **Root:** `~/.grok/` (plugins/ecc), state `~/.grok/ecc/install-state.json`.
- **Source pinning:** uses `prepareSource` to pin an exact source commit (`grok-source-identity.js`, `--source-sha`).
- **Consent:** hooks and MCP are written only with `--trust` plus `--consent-hooks` / `--consent-mcp <ids>` (`grok-home.js`, transform type `grok-hooks`).
- **Modules:** `acceptsUndeclaredModuleTargets: true`, so modules need not list `grok`.
- **CI:** has `validate-grok-pin.js`.

#### Kimi

- **Targets:** `kimi` / `kimi-home`
- **Root:** `./.kimi-code/` or `~/.kimi-code/`.
- **Project variant:** merges `.mcp.json` into `.kimi-code/mcp.json`.
- **Home variant:** syncs `.kimi` and `.agents/skills`, and drops `mcp-configs`.
- **Hooks:** "ECC hooks not configured" per help text.

#### Qwen

- **Target:** `qwen`
- **Root:** `~/.qwen/`.
- **Copy:** default copy.
- **Agents:** `agents/*` get transform `qwen-agent-frontmatter` (`scripts/qwen-adapt-agents.js` is the standalone twin).

#### Zed

- **Target:** `zed`
- **Root:** `./.zed/`.
- **Rules:** flattened into `.zed/rules`.
- **Settings:** `.zed/settings.json` from `platform-configs`.

#### CodeBuddy and JoyCode

- **Targets:** `codebuddy`, `joycode`
- **Root:** `./.codebuddy/`, `./.joycode/`.
- **Installs:** commands, agents, skills, flattened rules.

#### Hermes and OpenClaw

- **Targets:** `hermes`, `openclaw`
- **Root:** `~/.hermes/`, `~/.openclaw/`.
- **Installs:** rules, skills, commands. The `hermes-hooks` module adds `hooks/hermes`.

#### ADAL

- **Target:** `adal`
- **Root:** `./.adal/`.
- **Installs:** shared rules, skills, commands.

#### Skill-only targets: Mistral Vibe, Continue, AtomCode

- **`mistral-vibe`**, root `./.vibe/skills/`
  - Skill-only adapter (`skill-only-project.js`): only `skills/<name>`, no profiles, no hooks, agents, rules or config.
  - Needs `--skills`.
- **`continue`**, root `./.continue/skills/`
  - Skill-only, same adapter factory.
- **`atomcode`**, root `~/.atomcode/skills/`
  - Skill-only.
  - The header comment explains why agents are not copied: AtomCode role files require `permission` and `difficulty` fields that ECC agents lack.

#### Native plugin manifests without an installer target

- **Qoder** (`.qoder-plugin/`)
  - `hooks/qoder-hooks.json` with one SessionStart hook.
  - Node 18+ must be on the non-interactive PATH per README.
- **Devin** (`plugins/devin/`)
  - Generated by `scripts/build-devin-plugin.js`.
  - Contains skills, agents, `AGENTS.md`, `.mcp.json`; no hooks, commands or rules.
- **Pi** (`.pi/`)
  - `scripts/build-pi-core.js`, `manifests/pi-core.json`, `scripts/agent-convert.js`.

## 5. What you must do for it to function as expected

### 5.1 Common prerequisites

#### Node.js 18 or newer

- `install.ps1` checks `$minimumNodeMajor = 18` and exits with a message otherwise.
- `install.sh` does not check the version itself; it only runs `node`.

#### Getting the package

- **From a git clone:** `install.sh` and `install.ps1` run `npm install --ignore-scripts --no-audit --no-fund` if `node_modules` is missing. The `--ignore-scripts` is a deliberate supply-chain guard.
- **With `npx ecc-universal@2.2.3 ...`:** no clone is needed.
- **`ecc-install`** is a binary inside `ecc-universal`, not a separate npm package.

> [!warning] Pick exactly one install method per harness
> - README: "Avoid: Claude Code plugin + full Claude manual install"
> - README: "Avoid: Codex sync + Codex marketplace plugin"
> - Mixing duplicates skills, commands or hooks.

> [!tip] Always preview first
> `ecc plan --profile core --target <t>` or `ecc install ... --dry-run` (or `ECC_DRY_RUN=1`).

### 5.2 Hooks need explicit consent and profile choice

#### Consent

- Any install that materializes the hook runtime requires `--enable-hooks`. `--no-hooks` installs everything else (help text in `install-apply.js`).
- `scripts/lib/install/hook-consent.js` defines six disclosed capability groups:
  1. automatic source writes
  2. command rewrite and process control
  3. transcript-derived LLM egress
  4. MCP network and process activity
  5. automatic permission gates
  6. session observation and cost records
- The decision (`enabled` or `declined`) is stored in install-state `request.hookConsent`.

#### Runtime switches

Read by `scripts/lib/hook-flags.js`:

- `ECC_HOOKS_ENABLED=true|false`
- `ECC_HOOK_PROFILE=minimal|standard|strict` (default `standard`)
- `ECC_DISABLED_HOOKS=id,id`
- **Fallback:** `ECC_HOOK_CONFIG` or `<plugin root>/ecc/setup.json`

`ECC_DISABLED_MCPS` filters bundled MCP servers at install and Codex-sync time only.

#### How hooks find the ECC root

- Hook commands are inline `node -e` resolvers (`resolve-ecc-root.js`). They look in order at:
  1. `CLAUDE_PLUGIN_ROOT`
  2. `CLAUDE_CONFIG_DIR`
  3. known plugin directories
- If you install scripts to a non-default place, set `CLAUDE_PLUGIN_ROOT` or `ECC_PLUGIN_ROOT`.
- The inline resolver deliberately avoids backslashes, because on native Windows Claude runs hooks through `bash.exe -c` (comment in `install-targets/helpers.js`, issue 3746).

### 5.3 Per-harness checklist

#### Setup: Claude Code

- **Command:** `ecc setup` (plugin) or `./install.sh --profile core --target claude --enable-hooks`
- Choose scope (user, project, local) and hook profile.
- Restart Claude.
- If `CLAUDE_CONFIG_DIR` is set the installer follows it.
- Run `ecc doctor --target claude` after.

#### Setup: Codex

- **Command (plugin):** `codex plugin marketplace add affaan-m/ECC` then `codex plugin add ecc@ecc`
- **Command (installer):** `./install.sh --target codex`
- Run Codex once first so `~/.codex/config.toml` exists (documented for the sync script).
- Approve hooks in Codex's own trust UI.
- Run `node scripts/codex/check-plugin-cache.js`.
- Do not stack with `sync-ecc-to-codex.sh`.

#### Setup: Gemini CLI

- **Command:** `./install.sh --profile minimal --target gemini`
- Expect only `GEMINI.md` plus MCP and helper scripts.
- If you want agents, copy them yourself and run `node scripts/gemini-adapt-agents.js`.

#### Setup: Antigravity

- **Command:** `./install.sh --target antigravity-home --profile core --enable-hooks` or `--target antigravity`
- Hook profile is baked into `hooks.json`/`ecc/setup.json`.
- The bridge denies calls without complete JSON and explicit `workspacePaths`.
- CLI tool names need `ANTIGRAVITY_RUNTIME=cli`.

#### Setup: Cursor

- **Command:** `./install.sh --profile minimal --target cursor`
- Run from the project root (project-scoped).
- Confirm your Cursor build discovers `.cursor/agents`.

#### Setup: OpenCode

- **Command:** `npm install && npm run build:opencode && ./install.sh --profile full --target opencode --enable-hooks`
- Connect a provider and pick a model in OpenCode.
- The installer will not run without the build.

#### Setup: Copilot CLI

- **Command:** `./install.sh --target copilot --profile developer`
- No hooks or commands will be installed.
- Project root must be the repo (`.github/`).

#### Setup: Grok

- **Command:** `node scripts/grok-install.js` or `--target grok --trust --consent-hooks --consent-mcp <ids>`
- Without `--trust` no hooks or MCP are written.
- Supply `--source-sha` (40 hex) to pin or roll back.

#### Setup: Kimi

- **Command:** `--target kimi` (project) or `kimi-home`
- Hooks, model settings and auth are not configured.

#### Setup: Mistral Vibe, Continue, AtomCode

- **Command:** `--target <t> --skills tdd-workflow`
- Skills only; profiles are rejected with an explicit error.

### 5.4 Maintenance

#### Inspect: `list-installed` and `doctor`

- `ecc list-installed` finds install-state files for the current home and project.
- `ecc doctor [--target t] [--json]` exits 1 on any warning or error.
- **Issue codes** in `install-lifecycle.js`:
  - `missing-managed-files`
  - `drifted-managed-files`
  - `missing-source-files`
  - `unverified-managed-operations`
  - `resolution-drift`
  - `repo-version-mismatch`
  - `manifest-version-mismatch`
  - `target-root-mismatch`
  - `unsafe-trusted-root`
  - `invalid-install-state`
  - `opencode-hook-consent-violation`

#### Repair, uninstall, update

- **`ecc repair [--dry-run]`** rebuilds drifted or missing managed files from the recorded operations.
  - It refuses unsafe source paths (`assertSafeRepairSourcePath`).
  - It takes the Claude settings lock for `settings.json` repairs.
- **`ecc uninstall [--target t] [--dry-run] [--legacy-codex-sync]`** removes only recorded operations ([[#6. State and ownership for safe uninstall|section 6]]).
- **`ecc auto-update`** pulls the repo and reinstalls current managed targets.

#### Reinstalling is cumulative

- Operations from previous installs are merged with the new plan, so selective `--modules` runs keep earlier ownership.
- Stale entries are reconciled (`stale-operations-reconciliation.js`, issue 3232).
- So are paths a newer adapter now excludes (`excluded-paths-reconciliation.js`, issue 3116).

### 5.5 OS caveats

#### Windows

- Native `install.ps1` is provided and tested (`tests/scripts/install-ps1.test.js`).
- README states native Windows is "supported with limitations":
  - continuous-learning v2 observer daemon and memory-vault writes have open defects
  - shell-backed optional features need Git Bash or WSL
- `install.sh` converts paths with `cygpath` under MSYS2/Git Bash.
- WSL paths are handled (`convertWindowsPathToWSL`).

#### macOS

- The standalone GAN shell path is incompatible with system Bash 3.2 (README, issue 2674).
- `install.sh` re-execs itself under `bash` if started with `sh`.

#### Python 3

Needed only for optional pieces: config-health scanner, InsAIts hook, dashboard, pytest suite.

#### Package managers

- `scripts/lib/package-manager.js` plus `scripts/setup-package-manager.js` detect or set npm, pnpm, yarn or bun.
- **Flags:** `--detect`, `--global`, `--project`, `--list`.
- **Saved to:** `~/.claude/package-manager.json` or `.claude/package-manager.json`.
- The help text is Claude-specific, though the helper is copied to other targets including copilot, gemini and antigravity.

## 6. State and ownership for safe uninstall

### 6.1 What is recorded

Every operation is recorded with:

- a module id
- strategy
- `ownership: managed`
- for copied files, a `contentSha256` of what ECC wrote

### 6.2 Containment

- Writes and deletes go through `install/contained-fs.js`, `guarded-write.js` and `ownership-guard.js`, confined to `trustedRoots`.
- A security fix tagged GHSA-hfpv-w6mp-5g95 appears in the uninstall code.
- Symlink escapes are refused (`readFileNoFollow`, `O_NOFOLLOW`).

### 6.3 Uninstall semantics

From `executeUninstallOperation`:

- **`copy-file`:** removed, with two exceptions. The file is retained and reported (`preserveDriftedCopies`) if:
  - its current SHA-256 differs from the recorded digest, or
  - it is a symlink
- **`merge-json`:** previous content is restored if recorded. Otherwise the recorded merge payload is subtracted (`deepRemoveJsonSubset`), and the file is removed only if nothing remains.
- **`update-claude-settings`:** only the hook ids in `managedHooks` are removed from `settings.json`; user hooks stay.
- **`render-template` and `remove`:** restore recorded prior content where available.

Dry run prints "WOULD UNINSTALL (dry run)" so it cannot be mistaken for completion.

### 6.4 Legacy Codex sync

- Tracked separately in `~/.codex/ecc/legacy-sync-state.json`.
- Uninstall only touches it if that manifest exists (or with `--legacy-codex-sync`).

## 7. Quality gates (CI validators)

### 7.1 The `npm test` chain

From `package.json`, in order:

1. `check-unicode-safety`
2. `validate-agents`
3. `validate-commands`
4. `validate-rules`
5. `validate-skills`
6. `validate-skill-host-compat`
7. `validate-hooks`
8. `check-hooks-schema-keys`
9. `validate-install-manifests`
10. `validate-context-profiles`
11. `validate-carrier-closure`
12. `validate-no-personal-paths`
13. `validate-locale-counts`
14. `catalog:check`
15. `command-registry:check`
16. then `tests/run-all.js`

### 7.2 Portability-relevant validators

#### `validate-skill-host-compat.js`

- Lints skills for Claude-only substitutions inside bash fences destined for Codex and Cursor:
  - `${CLAUDE_SESSION_ID}`
  - `${CLAUDE_SKILL_DIR}`
  - `${CLAUDE_PLUGIN_ROOT}`
  - `${CLAUDE_PROJECT_DIR}`
  - `$ARGUMENTS`
- Checks a frontmatter allowlist on `.agents/skills/<name>/SKILL.md`.

#### `validate-install-manifests.js`

Checks that:

- module paths exist
- profiles and dependencies resolve
- generated skill roots are never listed

#### Adapter scoring

- `scripts/harness-adapter-compliance.js` (`npm run harness:adapters`) and `scripts/harness-audit.js` score adapters.
- `docs/` tests (`tests/docs/harness-adapter-compliance.test.js`) pin the results.

#### Workflow guards

- `validate-workflow-security.js` rejects `pull_request_target` or `workflow_run` jobs that check out PR code.
- `scan-supply-chain-iocs.js` (`ecc security-ioc-scan`) scans dependency and AI-tool persistence surfaces.

## 8. Portability summary

> [!info] How to read this table
> - **Works:** the installer or plugin lands the component and the repo's own docs claim it functions.
> - **Degraded:** partial content or reduced fidelity.
> - **Absent:** the engine does not install it for that harness.
>
> "Installer engine" covers plan/apply/doctor/repair/uninstall.

| Harness | Installer engine | Rules | Agents | Commands | Hooks | MCP config | Overall |
|---|---|---|---|---|---|---|---|
| Claude Code | Works (full lifecycle, settings.json merge) | Works (`rules/ecc/`) | Works | Works | Works (8 events, profile-gated) | Works (explicit activation) | Works, primary |
| Codex | Works for files; native plugin is the preferred path | Absent | Degraded (TOML roles in `.codex/agents`; markdown agents copied but not described as roles) | Absent via installer (legacy sync makes prompts) | Degraded (1 SessionStart hook, Codex trust) | Works (plugin manifest, TOML merge) | Degraded |
| Gemini CLI | Works (default adapter) | Absent | Absent (manual adapt script only) | Absent | Absent | Works (`mcp-configs`) | Degraded, instructions-only |
| Antigravity | Works, experimental | Degraded (frontmatter trigger added) | Degraded (tool names remapped) | Degraded (become workflows) | Degraded (bridge, profile-gated, unverified end to end) | Works (memory MCP) | Degraded |
| Cursor | Works | Degraded (`.mdc`, globs) | Degraded (`ecc-` names, discovery varies) | Works per module targets | Degraded (Cursor event names, shared dispatchers) | Works (`mcp.json` merge) | Degraded, beta |
| OpenCode | Works, needs build step | Absent | Degraded (built plugin agents) | Works | Degraded (opt-in plugin) | Provider/plugin config | Degraded, beta |
| GitHub Copilot CLI | Works | Degraded (`applyTo`) | Degraded (name and description only) | Absent | Absent | Absent | Degraded, beta |
| Grok | Works (pinned source, consent gated) | Not verified | Not verified | Not verified | Consent-gated | Consent-gated | Not verified |
| Kimi | Works | Works | Works | Works | Absent | Works (project) | Degraded |
| Qwen, Zed, CodeBuddy, JoyCode, Hermes, OpenClaw, ADAL | Works (default or flat-rule adapters) | Works (flattened where noted) | Works (Qwen frontmatter transformed) | Works | Absent (Hermes/OpenClaw have `hermes-hooks`) | Works | Degraded, experimental |
| Mistral Vibe, Continue, AtomCode | Works for skills only | Absent | Absent | Absent | Absent | Absent | Skills only |
| Qoder, Devin | Native plugin, not install-apply | Absent (Devin) | Works | Works (Qoder), absent (Devin) | SessionStart only (Qoder), absent (Devin) | Works | Degraded |

## 9. Not verified / open questions

### 9.1 Nothing was executed

- **No script runs.** I did not execute any ECC script (clone treated as untrusted data), so no install, dry-run, doctor or repair output was observed.
- **Basis.** All behavior above is from reading code, manifests, schemas and tests' names.
- **Node below 18.** `install.sh` does not enforce the Node version. Whether `install-apply.js` fails cleanly on Node below 18 was not tested.

### 9.2 Harness behavior

- **Codex agents.** Exactly what `--target codex` leaves in `~/.codex/agents/` (markdown agents from `agents-core` alongside TOML roles from `.codex`) was not confirmed by a run. The README says Claude agent files are not installed as Codex roles.
- **Codex skills.** Whether Codex reads skills installed to `~/.codex/skills/` by this adapter was not verified from ECC docs. The README only describes the native plugin as carrying skills.
- **Loading in Cursor, Antigravity or Gemini.** Whether they load the files ECC writes (for example `.cursor/agents`, `.agents/`) is asserted only by ECC's own docs and tests, not independently checked.
  - README itself says CLI 1.3.5 validates only local import for Antigravity.

### 9.3 Partly read sources

- **Default-adapter level only.** Rule, agent, command and skill handling was read only at this level for:
  - `grok`
  - `kimi` variants beyond the head of each adapter
  - `codebuddy`, `joycode`, `hermes`, `openclaw` and `adal`
- **`grok-home.js`:** I did not read it past its planning preamble.
- **CI workflows.** The contents (`.github/workflows/*.yml`) were listed but not read, so the matrix of OS and Node versions CI runs is unknown.

### 9.4 Counts

- **`hooks.json` entries.** The count (31 across 8 events) was computed by counting top-level entries per event. Each entry may hold several commands.
- **Approximate counts.** `scripts/lib` entries ("about 120") and `scripts/hooks` ("about 70") are approximate from directory listings.

## Related notes

- [[ecc-agents-review]]
- [[ecc-commands-review]]
- [[ecc-contexts-review]]
- [[ecc-hooks-review]]
- [[ecc-rules-review]]
- [[ecc-skills-review]]
- [[ecc-overview]] and [[ecc-install-guide]] (older, v1.10.0)

---
title: "ECC Commands (slash commands): deep dive"
description: Review of the commands/ component of ECC and how each harness handles it
aliases:
  - ECC commands review
created: 2026-12-21
type: review
source: https://github.com/affaan-m/ECC
source_commit: 2cf567c
source_version: 2.2.3
tags:
  - ecc
  - claude-code
  - commands
  - slash-commands
  - harness
---

# ECC Commands (slash commands): deep dive

> [!info] Scope
> - **Covers:** the `commands/` component of ECC ([github.com/affaan-m/ECC](https://github.com/affaan-m/ECC)).
> - **Read from:** a shallow clone at commit 2cf567c (2026-12-21, plugin version 2.2.3).
> - **Paths:** all paths below are repo-relative.
> - **Counts:** from the current tree, not from the older v1.10.0 docs.

> [!abstract]- Jump to a harness
> | Harness | How it works | What you must do |
> |---|---|---|
> | Claude Code | [[#4.2 Claude Code (native)\|4.2]] | [[#5.1 Claude Code (plugin)\|5.1]], [[#5.2 Claude Code (manual)\|5.2]] |
> | Codex | [[#4.3 Codex\|4.3]] | [[#5.4 Codex\|5.4]] |
> | Gemini CLI | [[#4.4 Gemini CLI\|4.4]] | [[#5.5 Gemini CLI\|5.5]] |
> | Antigravity | [[#4.5 Antigravity\|4.5]] | [[#5.6 Antigravity\|5.6]] |
> | Cursor | [[#4.6 Cursor\|4.6]] | [[#5.7 Cursor\|5.7]] |
> | OpenCode | [[#4.7 OpenCode\|4.7]] | [[#5.8 OpenCode\|5.8]] |
> | GitHub Copilot | [[#4.8 GitHub Copilot\|4.8]] | [[#5.9 GitHub Copilot\|5.9]] |
> | Qwen, JoyCode | [[#4.9 Other harnesses the repo treats\|4.9]] | [[#5.10 Qwen and JoyCode\|5.10]] |
> | Pi | [[#4.9 Other harnesses the repo treats\|4.9]] | [[#5.11 Pi\|5.11]] |
> | Devin, DeepSeek, Continue, Kiro, Trae | [[#4.9 Other harnesses the repo treats\|4.9]] | [[#5.12 Devin, DeepSeek, Continue, Kiro, Trae\|5.12]] |
>
> Side by side: [[#6. Portability summary]]. Gaps: [[#7. Not verified / open questions]].

## 1. What it is

### 1.1 Definition

A command is a Markdown prompt file. A user triggers it by typing `/name` in a harness that supports custom slash commands.

- In ECC, the command body is a **procedure the model follows**: restate requirements, call an agent, run a script, produce a report.
- There is **no executable code** in a command.
- Any real work is done by one of:
  - the model
  - an agent it delegates to
  - a Node script the command tells it to run

### 1.2 Positioning: legacy surface, skills first

Key positioning facts, all from repo docs:

- **`AGENTS.md` ("Workflow Surface Policy"):** "`skills/` is the canonical workflow surface... `commands/` is a legacy slash-entry compatibility surface and should only be added or updated when a shim is still required for migration or cross-harness parity."
- **`AGENTS.md` repeats:** "`commands/` remains in the repo for compatibility, but the long-term direction is skills-first."
- **`.claude-plugin/plugin.json`** describes the surface as "99 legacy command shims".
- **`README.md`** calls them "Convenient entry points while ECC moves to a skills-first surface".
- **`docs/CODEX-NAVIGATION-GUIDE.md`:** "Do not treat `commands/` as the canonical place for new workflow knowledge."

> [!summary] In short
> Commands are a thin, Claude-Code-shaped convenience layer. The real logic is in agents, skills and `scripts/`.

Many commands are wrappers. They name one of:

- an agent (`/go-review` to `go-reviewer`)
- a skill (`/verify` to `verification-loop`)
- a script

### 1.3 Counts (verified)

| Item | Count | Source |
|---|---|---|
| Files in `commands/` | 99 | `ls commands`, `docs/COMMAND-REGISTRY.json` field `totalCommands: 99` |
| Archived shims in `legacy-command-shims/commands/` | 12 | `ls`, not loaded by default |
| OpenCode command files `.opencode/commands/` | 35 | `ls` |
| OpenCode `command` entries in `.opencode/opencode.json` | 26 (count of `"template"` keys) | `grep -c` |
| Copilot prompt files `.github/prompts/` | 5 | `ls` |
| Pi curated prompt commands `pi/core/commands/` | 24 | `ls`, `manifests/pi-core.json` `commands.include` |

> [!warning] Stale figure
> `COMMANDS-QUICK-REF.md` says "94 slash commands installed globally", which disagrees with the 99 files on disk. The quick ref is hand-maintained; the registry JSON is generated.

## 2. How it is defined

### 2.1 File format

- One Markdown file per command at `commands/<name>.md`.
- The filename (minus `.md`) is the slash name.
- Optional YAML frontmatter, then a Markdown body.
- The `$ARGUMENTS` placeholder is the Claude Code / OpenCode convention for user text after the command name.

#### Example: `commands/plan.md`

```markdown
---
description: Restate requirements, assess risks, and create step-by-step implementation plan. WAIT for user CONFIRM before touching any code. Use for a single-model inline or PRD-driven implementation plan; for a dual-model (Codex/Antigravity) plan use /multi-plan, and for visual annotate-and-approve review of the resulting plan use /plan-canvas.
argument-hint: "[feature description | path/to/*.prd.md]"
---

# Plan Command
...
Run inline by default. Do not call the Task tool or any subagent by default. This keeps `/plan` usable from plugin installs that ship commands without agent files.
```

> [!tip] Design constraint
> That last sentence shows it: a command must degrade when agents are not installed.

### 2.2 Frontmatter keys actually in use

Counted by reading the first frontmatter block of all 99 files:

| Key | Files | Meaning in practice |
|---|---|---|
| `description` | 99 | Shown in the command picker; also feeds the registry. Many descriptions contain routing hints ("for a dual-model plan use /multi-plan"). |
| `argument-hint` | 16 | Autocomplete hint, e.g. `"[pr-number \| pr-url \| blank for local uncommitted changes]"` in `commands/orch-review.md`. |
| `name` | 10 | Used by the continuous-learning/hookify family (`evolve`, `instinct-*`, `learn*`, `promote`, `prune`, `projects`, `skill-create`, `hookify-help`, `hookify`). |
| `command: true` | 9 | Marker present in `evolve`, `instinct-export`, `instinct-import` and similar (`commands/evolve.md`). Meaning is not documented in the files I read. |
| `allowed-tools` | 2 | Claude Code tool allowlist for the command. |
| `agent` | 1 | Delegate to a named agent, e.g. `agent: ecc:security-reviewer` in `commands/security-scan.md`. |
| `subtask` | 1 | Run as a subagent task (paired with `agent`), same file. |
| `model` | 1 | Model pin, `model: opus` in `commands/astra-review.md`. |
| `disable-model-invocation` | 2 | Prevents the model auto-invoking the command. |

> [!important] Not the same everywhere
> OpenCode and Copilot variants use different frontmatter than Claude commands (see [[#4. How it works on each harness|section 4]]).

### 2.3 CI validation

Frontmatter is optional. The validator `scripts/ci/validate-commands.js` only enforces:

- **Non-empty file.**
- **Well-formed frontmatter**, if a `---` block exists:
  - it must close
  - each line must be `key: value`
  - unquoted values starting with `[` or `{` must be closed (otherwise "wrap it in quotes")
- **Valid cross references:** those in backticks (`` `/build-fix` ``) must name an existing command.

Fenced code blocks are stripped before the reference check.

> [!note] Partial read
> The script also checks agent and skill references, see its later sections. I read only the first ~140 lines.

### 2.4 Generated and hand-written metadata

#### `docs/COMMAND-REGISTRY.json` (generated)

- **Shape:** schemaVersion 1, `totalCommands: 99`.
- **Generator:** `scripts/ci/generate-command-registry.js`.
- **npm scripts:** `command-registry:generate`, `:write`, `:check`. The check is part of `npm test`.
- **Entry fields:** `command`, `description`, `type`, `primaryAgents`, `allAgents`, `skills`, `path`.

> [!warning] Do not rely on these registry fields
> - **`type`** is inferred heuristically from name and text (`inferCommandType`), so it is unreliable. `commands/auto-update.md` and `commands/cost-report.md` are typed "testing", and `/code-review` is also "testing". Treat it as a rough label only.
> - **`primaryAgents`, `allAgents`, and `skills`** were empty arrays in the first entries read, even for commands the map says use agents. The registry does not reliably capture command to agent links.

#### `docs/COMMAND-AGENT-MAP.md` (hand-written)

The command to agent/skill table. For example:

- `/plan` to `planner`
- `/build-fix` to `build-error-resolver`
- `/go-review` to `go-reviewer`
- `/orchestrate` to several agents
- `/learn` family to `continuous-learning(-v2)` skills
- `/checkpoint` and `/verify` to `verification-loop`

#### `COMMANDS-QUICK-REF.md`

The user-facing grouped list.

## 3. Inventory

> [!note] About the grouping
> 99 files grouped by purpose. The grouping is mine, derived from filenames and `COMMANDS-QUICK-REF.md`. Counts are approximate to within a file where a command fits two groups.

### 3.1 Planning and PRD

- **Commands:** `plan`, `plan-prd`, `plan-canvas`, `ui-canvas`, `prp-prd`, `prp-plan`, `prp-implement`, `prp-commit`, `prp-pr`, `feature-dev`, `project-init`
- **Backed by:**
  - `planner` agent
  - `plan-canvas`, `ui-canvas` skills (local browser canvas server)
  - PRP series adapted from PRPs-agentic-eng (credit in `commands/prp-plan.md`)

### 3.2 Review

- **General:** `code-review`, `review-pr`, `issue-review`, `astra-review`, `santa-loop`, `orch-review`
- **Per-language:** `python-review`, `go-review`, `rust-review`, `kotlin-review`, `cpp-review`, `flutter-review`, `react-review`, `vue-review`, `fastapi-review`
- **Backed by:**
  - `*-reviewer` agents
  - `astra-review` calls Codex CLI (cross-provider) via `scripts/astra-review.js`

### 3.3 Build fixers

- **Commands:** `build-fix`, `go-build`, `rust-build`, `kotlin-build`, `cpp-build`, `flutter-build`, `react-build`, `gradle-build`
- **Backed by:** `*-build-resolver` agents

### 3.4 Testing

- **Commands:** `test-coverage`, `go-test`, `rust-test`, `kotlin-test`, `cpp-test`, `flutter-test`, `react-test`
- **Backed by:** `tdd-guide` agent

### 3.5 Orchestration and multi-model

- **Multi-model:** `multi-plan`, `multi-execute`, `multi-backend`, `multi-frontend`, `multi-workflow`
- **GAN and loops:** `gan-build`, `gan-design`, `loop-start`, `loop-status`
- **Orchestrated workflows:** `orch-add-feature`, `orch-build-mvp`, `orch-change-feature`, `orch-fix-defect`, `orch-refine-code`
- **Backed by:**
  - `multi-*` require an external "ccg-workflow" runtime (stated in `commands/multi-plan.md`)
  - `orch-*` surface `workflows/*.workflow.js` native Workflows

### 3.6 Continuous learning

- **Commands:** `learn`, `learn-eval`, `instinct-status`, `instinct-import`, `instinct-export`, `evolve`, `promote`, `prune`, `projects`, `skill-create`, `skill-health`
- **Backed by:** `continuous-learning(-v2)` skills and scripts

### 3.7 Hooks

- **Commands:** `hookify`, `hookify-configure`, `hookify-help`, `hookify-list`
- **What they do:** write Claude Code hook rule files

### 3.8 Sessions and ops

- **Sessions:** `save-session`, `resume-session`, `sessions`, `checkpoint`, `aside`
- **Cost and models:** `cost-report`, `token-card`, `model-route`
- **Quality and maintenance:** `quality-gate`, `harness-audit`, `security-scan`, `refactor-clean`, `update-docs`, `update-codemaps`
- **Setup and utilities:** `pm2`, `setup-pm`, `auto-update`, `ecc-guide`, `skill-host-compat`
- **External work:** `pr`, `jira`, `marketing-campaign`
- **Backed by:** a mix of skills and repo scripts

### 3.9 Epic coordination

- **Commands:** `epic-claim`, `epic-decompose`, `epic-publish`, `epic-review`, `epic-sync`, `epic-unblock`, `epic-validate`
- **What they do:** GitHub epic ops over ECC coordination state (network)

### 3.10 Deprecated shims

These 12 live in `legacy-command-shims/commands/`:

`agent-sort`, `claw`, `context-budget`, `devfleet`, `docs`, `e2e`, `eval`, `orchestrate`, `prompt-optimize`, `rules-distill`, `tdd`, `verify`

> [!quote] `legacy-command-shims/README.md`
> "These slash-entry shims are no longer loaded by the default plugin command surface... If you need one of these shims locally, copy the individual Markdown file into your project-level or user-level Claude commands directory instead of enabling the full archive by default."

Example, `legacy-command-shims/commands/tdd.md`: "Legacy slash-entry shim for the tdd-workflow skill. Prefer the skill directly."

## 4. How it works on each harness

### 4.1 Install mechanism

#### The `commands-core` module

Commands are one install module, `commands-core` (`manifests/install-modules.json`, kind `commands`).

- **`paths`:** `commands` plus helper scripts:
  - `scripts/astra-review.js`
  - `scripts/harness-audit.js`
  - `scripts/skills-health.js`
  - `scripts/lib/skill-evolution`
  - `scripts/lib/atomic-write.js`
  - `scripts/ci/validate-skill-host-compat.js`
  - and others
- **`targets`:** claude, claude-project, cursor, copilot, antigravity, antigravity-home, opencode, codebuddy, joycode, qwen, zed, hermes, openclaw, kimi, kimi-home, adal.
- **Notably absent from `targets`:** codex, gemini, grok, devin, continue, mistral-vibe.
- **Dependencies:** `dependencies: ["shared-script-utils"]`.

Each install-target adapter in `scripts/lib/install-targets/` then decides what to do with the paths.

#### Profile selection

- `commands-core` is in profiles `minimal`, `opencode`, `core`, `developer`, `security`, `research` and `full` (`manifests/install-profiles.json`).
- I confirmed it in the first several and by the grep hit list, not by reading every profile body.
- The `minimal` description reads "Low-context Claude Code setup with rules, agents, commands, platform configs, and quality workflow support, but no hook runtime."

### 4.2 Claude Code (native)

This is the reference harness. There are two install routes.

#### Route 1: plugin

- **Declaration:** `.claude-plugin/plugin.json` has `"commands": ["./commands/"]` and `"skills": ["./skills/"]`.
- **Schema rule:** `.claude-plugin/PLUGIN_SCHEMA_NOTES.md` says "`commands` and `skills` accept directory paths only when wrapped in arrays."
- **Namespacing:** plugin commands are namespaced by the plugin id, so they appear like `/ecc:plan`.
  - The README says the id is deliberately short (`ecc@ecc`) to keep "slash-command namespaces short enough for strict Desktop/API validators".
  - The `agent: ecc:security-reviewer` frontmatter in `commands/security-scan.md` shows the `ecc:` prefix in use.
- **Not verified:** the exact picker rendering. That is Claude Code behavior, not in this repo.

#### Route 2: manual install

- **Adapters:** `claude-home.js` (root `.claude`) and `claude-project.js`.
- **Destination:** `commands/` is copied to `~/.claude/commands/` or `<project>/.claude/commands/` (preserve-relative-path scaffold).
  - I inferred the destination from `rootSegments: ['.claude']`, not from an explicit line.
- **Helper scripts:** when `commands-core` scripts are installed, the adapter also drops `scripts/package.json` from `manifests/install-assets/commonjs-scripts-package.json`, so the helper scripts run as CommonJS.

#### Transform and degradation

- **Transform:** none to the Markdown. Frontmatter keys are native Claude Code keys.
- **Dropped or degraded:** nothing.
- **Dependencies:** some commands need agents (`agents-core`), skills, or hooks that must also be installed, otherwise they degrade. `/plan` explicitly handles missing agents.

### 4.3 Codex

- **Where it lands:** nowhere.
  - `codex` is not in the `commands-core` target list.
  - `.codex/AGENTS.md` states it in its difference table row for Commands: Claude Code "`/slash` commands", Codex CLI "Instruction-based".
- **What Codex gets instead:**
  - native plugin skills
  - `.codex/agents/*.toml` roles (explorer, reviewer, docs-researcher)
  - `.codex/config.toml`
  - AGENTS.md
- **Install paths:** in `scripts/lib/install-targets/codex-home.js` and the README (`codex plugin marketplace ...`, `$configure-ecc`).
- **Reverse direction:** `/astra-review` and `/multi-*` call Codex from Claude Code. They are not Codex commands.

> [!quote] Fallback, from `docs/CODEX-NAVIGATION-GUIDE.md`
> "Codex may not execute slash commands natively in every environment. When a slash command is not available, read the command file and perform the same steps manually."

The guide still lists `/pr`, `/prp-pr`, `/review-pr`, `/code-review` as command surfaces, and tells contributors to keep workflow contributions skills-first.

### 4.4 Gemini CLI

- **Where it lands:** nowhere. `gemini` is absent from `commands-core.targets`.
- **Adapter:** `gemini-project` (`scripts/lib/install-targets/gemini-project.js`) is a minimal scaffold with root `.gemini`, no command logic.
- **What the docs say:** `.gemini/GEMINI.md` says ECC has "99 commands" and lists `commands/` as "for slash-command patterns worth adapting into prompts/macros". That is reference material, not installed commands.
- **Native commands:** Gemini CLI's own custom command mechanism is not used anywhere I found (no TOML command generation). I did not search every script for it; see [[#7. Not verified / open questions|section 7]].

### 4.5 Antigravity

- **Where it lands:** workflows. The `docs/ANTIGRAVITY-GUIDE.md` mapping table sends `commands/` to `.agents/workflows/` ("User-invoked slash workflows").
- **Project install:** `scripts/lib/install-targets/antigravity-project.js`.
- **Home install:** `antigravity-home.js`.
  - Destination is `workflows` under the config root.
  - It has a guard: "Refusing Antigravity workflows outside the trusted config root."
- **Transform:** path remap only (`preserve-relative-path` into `workflows/`).
  - No frontmatter rewrite is applied to commands in the code I read.
  - Agents and rules do get rewrites; commands do not.

> [!warning] Dropped or degraded
> - Claude-specific frontmatter and semantics (`agent`, `subtask`, `allowed-tools`, `$ARGUMENTS`) are unverified to be honored.
> - Commands that name Claude-only tools or `~/.claude/...` paths will not work as written.

### 4.6 Cursor

- **Where it lands:** I infer `.cursor/commands/`. Not confirmed by running the installer.
  - `commands-core` includes `cursor`, but `cursor-project.js` has no special `commands` branch.
  - It special-cases `rules`, `agents`, `hooks`, `.cursor`, `mcp-configs`, `AGENTS.md`.
  - The default branch uses `createScaffoldOperation`, so `commands/` is copied by relative path.
- **Transform:** none for commands. By comparison:
  - rules get `cursor-rule-frontmatter` and `.mdc` names
  - agents get `ecc-` names via `scripts/lib/cursor-agent-names.js`
- **Cursor's own source tree:** `.cursor/` contains `hooks`, `rules`, `skills` and no `commands`.

> [!warning] Load behavior unverified
> - README caveat: "Cursor-native loading behavior can vary by Cursor build."
> - Whether Cursor loads Markdown files from `.cursor/commands/` as slash commands is a Cursor behavior I cannot confirm from the repo.

### 4.7 OpenCode

OpenCode has the only first-class, hand-adapted command set.

#### Source files

- `.opencode/commands/*.md`: 35 files, for example `plan`, `tdd`, `e2e`, `eval`, `verify`, `orchestrate`, `security`, `go-*`, `rust-*`, `learn`, `instinct-*`.
- A `command` object in `.opencode/opencode.json`.

#### Format differs from Claude

`.opencode/commands/plan.md`:

```markdown
---
description: Create implementation plan with risk assessment
agent: planner
subtask: true
---
# Plan Command
Create a detailed implementation plan for: $ARGUMENTS
```

and in `opencode.json`:

```json
"plan": {
  "description": "Create a detailed implementation plan for complex features",
  "template": "{file:commands/plan.md}\n\n$ARGUMENTS",
  "agent": "planner",
  "subtask": true
}
```

So OpenCode uses:

- `agent` + `subtask` in frontmatter. Here the keys are core, unlike Claude where only one ECC command uses them.
- `template` with `{file:...}` includes.

#### Install behavior

The adapter `opencode-home.js` (`nativeRootRelativePath: '.opencode'`):

- scaffolds `.opencode` content to the OpenCode config root
- requires compiled artifacts (`.opencode/dist/index.js`, `plugins`, `tools`), built with `node scripts/build-opencode.js` / `npm run build:opencode`
- rewrites `opencode.json` with `contentTransform: 'opencode-home-skills-path'`

Profile `opencode` is "commands, platform configs, and quality workflow support", hooks excluded unless `--modules hooks-runtime`.

#### OpenCode caveats

> [!warning] Two copies of commands
> - The 26 `opencode.json` entries reference `commands/<name>.md` relative to the OpenCode config dir.
> - The `commands-core` module also copies the top-level Claude-format `commands/` directory.
> - Which copy wins for a given name depends on OpenCode's resolution; not verified.

> [!warning] "Full parity" is the repo's own claim
> - `.opencode/MIGRATION.md` claims "Full parity" for commands.
> - Command bodies that mention Claude-only tools, hooks, or scripts will not be at parity.

### 4.8 GitHub Copilot

There are two separate surfaces.

#### Repo-level prompt files

- **Files:** `.github/prompts/*.prompt.md` (5): `build-fix`, `plan`, `refactor`, `security-review`, `tdd`.
- **Origin:** hand-written.
- **Frontmatter:** Copilot's own (`agent: agent`, `description`).
- **Arguments:** the example `.github/prompts/plan.prompt.md` has no `$ARGUMENTS`.
- **README:** ".github/prompts/ contains the reusable `/plan`, `/tdd`, `/security-review`, `/build-f...`" prompts (line truncated in my read).

#### Installer target `copilot-project.js`

- **Explicit comment:** "commands rely on slash-command argument substitution Copilot does not provide, so neither [hooks nor commands] is installed here."
- **Supported prefixes:** `SUPPORTED_SOURCE_PREFIXES = ['agents', 'skills', 'rules']`.
- **What Copilot gets:**
  - agents
  - skills (`.github/skills/`)
  - rules converted to `instructions/ecc/` with `applyTo:`

> [!summary] Net result
> The 99 commands are not installed to Copilot. Only the 5 hand-written prompt files exist, and they ship in the repo's own `.github/`, not via the installer.

### 4.9 Other harnesses the repo treats

#### Qwen CLI

- Installs to `~/.qwen/commands/` (listed in layout).
- *Source:* `docs/QWEN-GUIDE.md`, `qwen-home.js`

#### JoyCode

- Lands in `.joycode/commands/`, structure preserved.
- Install with `--modules rules-core,commands-core,workflow-quality`.
- *Source:* `docs/JOYCODE-GUIDE.md`

#### CodeBuddy, Zed, Hermes, OpenClaw, Kimi (home), AdalCode

- In `commands-core.targets`.
- Generic scaffold into each tool's root (`.zed`, `.hermes`, `.openclaw`, `.kimi-code`, `.adal`).
- Whether each tool executes them as commands is not verified.
- *Source:* `install-modules.json`, adapter files

#### Pi

- Commands are exported as `prompts`: `package.json` `pi.prompts: ["./commands"]`.
- `pi/core/commands/` holds 24 curated files.
- `manifests/pi-core.json` lists 24 `include` entries, plus an `exclude` map giving the reason for every other file. For example:
  - "invokes ECC agent roster"
  - "Claude-Code-only orch-* orchestration"
  - "wraps AgentShield commercial product"
- `scripts/build-pi-core.js` fails if any `commands/*.md` is not classified.
- *Source:* `manifests/pi-core.json`, `scripts/build-pi-core.js`

#### Qoder

- README: upload ZIP root with `.qoder-plugin/` plus `skills/`, `agents/`, `commands/`, `hooks/`, `scripts/`, `.mcp.json`.
- Whether Qoder runs commands is not stated.
- *Source:* `README.md`

#### Devin

- "Devin plugins have no commands surface. The `orch-*` and other workflow skills cover the same flows."
- *Source:* `docs/DEVIN-GUIDE.md`

#### DeepSeek harness

- "Commands (slash-command surface): Not available (Claude Code mechanism); workflows are covered by skills"
- *Source:* `docs/DEEPSEEK-HARNESS-GUIDE.md`

#### Grok

- `grok-home.js` copies module paths to `<root>/plugins/ecc/...`.
- `grok` is not in `commands-core.targets`, so commands are not selected.
- *Source:* `grok-home.js`, `install-modules.json`

#### Kiro, Trae, Continue, Mistral Vibe

- No command install.
- `continue-project.js` is skills only (header comment).
- `skill-only-project.js` documents "no hooks, agents, commands, rules, or config writes".
- Kiro is hooks/steering/agents/skills.
- *Source:* adapter headers, `.kiro/README.md`

#### Generic chat tools

- "Reproducing Commands" section: write a small command registry in the system prompt (`/plan -> use planner-style reasoning...`).
- "You are not implementing real commands. You are giving the harness explicit invocation handles."
- *Source:* `docs/MANUAL-ADAPTATION-GUIDE.md`

### 4.10 Migration of commands to skills

The migration is ongoing and visible in several places.

#### Policy

Skills-first (`AGENTS.md`, `docs/CODEX-NAVIGATION-GUIDE.md`).

#### Description rewrites

Many command descriptions now point to the skill:

- `commands/security-scan.md`: "prefer the security-scan skill for the same AgentShield audit in conversation"
- `commands/cost-report.md` mentions "the cost-tracking skill covers the same metrics log"
- `commands/hookify.md` points to `hookify-rules`

#### Archive

12 shims were moved out of `commands/` to `legacy-command-shims/` and removed from default loading. For example:

- `/tdd` to `tdd-workflow`
- `/verify` to `verification-loop`
- `/eval` to `eval-harness`

#### Command to skill relations

Listed in `docs/COMMAND-AGENT-MAP.md` ("Skills referenced by commands").

#### Harnesses without commands

- `docs/DEVIN-GUIDE.md` and the Pi manifest state that skills cover the same flows.
- Pi's exclude list is effectively a classification of which commands are pure prompt (portable) versus coupled to ECC internals.

## 5. What you must do for commands to function, per harness

### 5.1 Claude Code (plugin)

- Install the `ecc@ecc` plugin through the native plugin flow or the guided setup.
- **Do not stack a manual install on top.** The README says this can duplicate skills, commands, hooks.
- Commands then appear namespaced.
- `plugin.json` `userConfig.hooks_enabled`/`hook_profile` control hooks only; commands load regardless.

### 5.2 Claude Code (manual)

- Run `./install.sh --profile minimal --target claude` (or `full`), or use `--modules commands-core,agents-core,...`.
- Install `agents-core` too for agent-backed commands (`/go-review`, `/build-fix`). `/plan` runs without.
- Commands that run repo scripts need `commands-core` helpers (installed with the module) and Node 18+.

### 5.3 Commands needing extras

These reasons come from the `pi-core.json` exclude map.

| Commands | What they need |
|---|---|
| `/multi-*` | External ccg-workflow runtime (stated in `commands/multi-plan.md`) |
| `/astra-review` | Codex CLI and a ChatGPT login |
| `/security-scan` | AgentShield |
| `/plan-canvas`, `/ui-canvas` | A local canvas server |
| `/epic-*`, `/pr`, `/jira`, `/issue-review` | Authenticated `gh` or Jira API and network |
| `/save-session`, `/resume-session`, `/sessions`, `/checkpoint`, `/cost-report` | Claude Code session data (`~/.claude/session-data`, `.claude/checkpoints.log`) |
| `/hookify*` | Claude Code hooks |

### 5.4 Codex

- No command install.
- Use skills and `.codex/` agents.
- For a command-style flow, open `commands/<name>.md` and ask Codex to follow it (per `docs/CODEX-NAVIGATION-GUIDE.md`).

### 5.5 Gemini CLI

- No command install.
- Use `.gemini/GEMINI.md` and skills.
- Adapt command files to prompts by hand.

### 5.6 Antigravity

1. Run from the project root with `--target antigravity` (project) or `antigravity-home`.
2. Start a new conversation afterwards (`docs/ANTIGRAVITY-GUIDE.md`).
3. Look for commands as workflows in `.agents/workflows/`.
4. Verify each one, since no frontmatter rewrite is applied.

### 5.7 Cursor

- Install with `--target cursor`.
- Confirm in your Cursor build whether `.cursor/commands/` is read (unverified).

### 5.8 OpenCode

1. Run `npm run build:opencode` first. The adapter validates `.opencode/dist` artifacts.
2. Install with the `opencode` profile.
3. Hooks are opt-in via `--modules hooks-runtime`.

### 5.9 GitHub Copilot

- Nothing to install for commands.
- Use `.github/prompts/*.prompt.md` (5 files), which ship in the repo.
- Installing via the ECC target gives agents, skills, instructions only.

### 5.10 Qwen and JoyCode

- Install with `--target qwen` or `joycode` and `commands-core`.
- Layout per their guides.

### 5.11 Pi

- Use the generated `pi/core` package (`npm run` build via `scripts/build-pi-core.js`).
- Only the 24 included commands exist.

### 5.12 Devin, DeepSeek, Continue, Kiro, Trae

Use skills; no command surface.

### 5.13 General gotchas

- **Do not mix installs.** The README warns that installing twice into one harness can duplicate commands.
- **Updates are tracked.** Running the install through `install.sh` and the `ecc` CLI uses an install-state file (`ecc-install-state.json`), so updates replace only ECC-managed files.
- **Names can collide** with a harness's built-ins.
  - ECC's README handles this for Claude via the `ecc:` plugin namespace only.
  - For manual installs, a user-level command with the same name is not mentioned in the repo docs.
- **Paths and tool names need mapping.** Command bodies often reference `${CLAUDE_PLUGIN_ROOT}`-style paths or Claude tool names (for example `Task`). They need manual mapping elsewhere (the Devin guide says this explicitly for skills).

## 6. Portability summary

> [!info] How to read this table
> - **Works:** the repo installs the files to the harness's documented command location and the file format matches that harness.
> - **Degraded:** files are installed or described but not format-adapted, or only a subset is usable.
> - **Absent:** no command surface is installed.

| Harness | Works | Degraded | Absent | Notes |
|---|---|---|---|---|
| Claude Code | yes (all 99) | commands that need extra runtimes or agents | | Reference implementation; plugin and manual routes |
| OpenCode | yes (hand-written 35 files plus 26 `opencode.json` entries) | the other Claude-format commands copied as-is | | Needs build step; different frontmatter and `template` |
| Antigravity | | yes (copied to workflows, no transform) | | Claude-only keys and paths unadapted |
| Cursor | | yes (generic copy, load behavior unverified) | | |
| Qwen, JoyCode, CodeBuddy, Zed, Hermes, OpenClaw, Kimi, AdalCode | | yes (generic copy) | | Execution semantics not verified |
| GitHub Copilot | 5 hand-written prompt files | | installer ships no commands | Prompt files are not the 99 commands |
| Pi | 24 curated prompts | | other 75 excluded with reasons | Most principled filtering |
| Codex | | manual: read file and follow | native commands | Instruction-based per `.codex/AGENTS.md` |
| Gemini CLI | | reference material only | native commands | |
| Grok, Devin, DeepSeek, Continue, Mistral Vibe, Kiro, Trae | | | yes | Skills only (or other surfaces) |
| Generic chat tools | | prompt-simulated registry | real commands | `docs/MANUAL-ADAPTATION-GUIDE.md` |

## 7. Not verified / open questions

### 7.1 Install paths and host behavior

- **Install paths are inferred.** I did not run any installer. Every "lands at" path for Cursor, Qwen, Hermes, Zed, Kimi and others comes from adapter `rootSegments` and the generic scaffold code, not from observed output.
- **Loading is host behavior.** Whether Cursor, Antigravity, Qoder, Qwen and the others actually load the copied Markdown as slash commands is not provable from this repo.
- **Namespaced versus bare names.** Whether `/plan`-style commands called with a namespace (`/ecc:plan`) versus bare (`/plan`) behave identically in Claude Code was not verified against Claude Code itself.
- **Gemini CLI conversion.** Whether custom commands (any TOML or other conversion) are produced anywhere in `scripts/` was not exhaustively searched. I found none in the install-target adapters or docs I read.
- **OpenCode precedence** between the repo-level `commands/` copy and `.opencode/commands/` entries is unverified.
- **OpenCode "Full parity"** in `.opencode/MIGRATION.md` was not tested.

### 7.2 Frontmatter and validator

- **Undocumented keys.** These are not documented in the files I read:
  - the meaning of `command: true` in frontmatter (9 files)
  - the exact semantics of `allowed-tools`, `disable-model-invocation`, and `subtask` outside Claude Code and OpenCode
- **Validator partly read.** I read only the first ~140 lines of `scripts/ci/validate-commands.js`. The agent and skill cross-reference rules are inferred from its header and variable names.

### 7.3 Registry, profiles and counts

- **Profile membership** of `commands-core` was read from the first part of `manifests/install-profiles.json` plus a grep. I did not check every profile body.
- **Registry fields look unreliable.** In `docs/COMMAND-REGISTRY.json`, `type` and the agent/skill fields are many empty, some mis-typed. I sampled only the first ~8 entries, not all 99.
- **Quick ref count.** The `COMMANDS-QUICK-REF.md` count (94) disagrees with the 99 files. I did not diff which commands are missing from the quick ref.

## Related notes

- [[ecc-agents-review]]
- [[ecc-contexts-review]]
- [[ecc-hooks-review]]
- [[ecc-rules-review]]
- [[ecc-scripts-review]]
- [[ecc-skills-review]]
- [[ecc-overview]] and [[ecc-install-guide]] (older, v1.10.0)

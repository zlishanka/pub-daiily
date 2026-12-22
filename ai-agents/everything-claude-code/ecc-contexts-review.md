---
title: "ECC Contexts: deep-dive review"
description: Review of context files, context profiles and context management in ECC, and how each harness handles them
aliases:
  - ECC contexts review
created: 2026-12-21
type: review
source: https://github.com/affaan-m/ECC
source_commit: 2cf567c
tags:
  - ecc
  - claude-code
  - contexts
  - context-window
  - harness
---

# ECC Contexts: deep-dive review

> [!info] Scope
> - **Source:** [github.com/affaan-m/ECC](https://github.com/affaan-m/ECC), shallow clone at commit 2cf567c (2026-12-21).
> - **Paths:** all paths below are repo-relative.
> - **Supersedes:** any "contexts" numbers in the stale v1.10.0 docs ([[ecc-overview]], [[ecc-install-guide]]).

> [!abstract]- Jump to a harness
> | Harness | How it works |
> |---|---|
> | Facts for all harnesses | [[#4.0 Cross-cutting facts\|4.0]] |
> | Claude Code | [[#4.1 Claude Code\|4.1]] |
> | Codex | [[#4.2 Codex\|4.2]] |
> | Gemini CLI, Antigravity | [[#4.3 Gemini CLI and Antigravity\|4.3]] |
> | Cursor | [[#4.4 Cursor\|4.4]] |
> | OpenCode | [[#4.5 OpenCode\|4.5]] |
> | GitHub Copilot | [[#4.6 GitHub Copilot\|4.6]] |
> | Pi and others | [[#4.7 Other harnesses\|4.7]] |
>
> What you must do: [[#5.1 Context files (Claude Code only)]] and [[#5.2 Context profiles]].
>
> Side by side: [[#6. Portability summary]]. Gaps: [[#7. Not verified / open questions]].

## 1. What it is

> [!important] Two unrelated meanings
> The word "context" means two unrelated things in this repo. Keep them apart.
> - **Meaning A** is a convention for Claude Code CLI flags.
> - **Meaning B** is an ECC-internal CLI (`ecc profile ...`), plus context-window hooks and skills.

### 1.1 Meaning A: context files

- **What:** three small Markdown "mode" prompts in `contexts/` (`dev.md`, `review.md`, `research.md`).
- **Purpose:** inject a behavioral mode into the system prompt on demand.
- **Origin:** the Longform Guide (`the-longform-guide.md`, "Dynamic System Prompt Injection").
- **Maturity:** static files, no code.
- **Installed by ECC installer:** no (see [[#4. How it works on each harness|section 4]]).

### 1.2 Meaning B: context profiles and context management

- **What:**
  - a TypeScript-free, Node-only machinery that decides which skill metadata is visible to the model
  - plus hooks and skills that watch and trim the context window
- **Purpose:**
  - keep always-loaded skill discovery metadata under a budget (8,000 estimated tokens)
  - route tasks to skills
  - manage window pressure
- **Origin:** design docs `docs/design/context-profiles.md`, `context-carriers.md`, `context-profile-delivery.md`, `context-companion-skills.md`.
- **Maturity:** source-level development slice. The design docs repeatedly state it is not a released runtime capability and native activation is "unobserved".
- **Installed by ECC installer:** read-only preview and an opt-in isolated Claude/Codex store; no change to install defaults.

## 2. How it is defined

### 2.1 Meaning A: context files

#### File shape

Plain Markdown, no frontmatter, no schema. Each file is 20 to 26 lines with the same shape:

- a title
- a `Mode:` line
- a `Focus:` line
- a `## Behavior` list
- a priorities or checklist section
- a `## Tools to favor` list (dev and research) or `## Output Format` (review)

#### Real excerpts

`contexts/dev.md`:

```markdown
# Development Context

Mode: Active development
Focus: Implementation, coding, building features

## Behavior
- Write code first, explain after
...
## Priorities
1. Get it working
2. Get it right
3. Get it clean
```

`contexts/research.md` ends with `## Output` and "Findings first, recommendations second".

`contexts/review.md` carries:

- a checklist: `Logic errors`, `Edge cases`, `Error handling`, `Security (injection, auth, secrets)`, `Performance`, `Readability`, `Test coverage`
- the instruction "Group findings by file, severity first"

#### Tool vocabulary

- The files name Claude Code tool names: `Edit`, `Write`, `Bash`, `Grep`, `Glob`, `Read`, `WebSearch`, `WebFetch`, `Task with Explore agent`.
- These are Claude Code vocabulary; other harnesses use different tool names.

#### Intended loading

From `the-longform-guide.md` (lines 54 to 76):

```bash
claude --append-system-prompt-file memory.md
alias claude-dev='claude --append-system-prompt-file ~/.claude/contexts/dev.md'
alias claude-review='claude --append-system-prompt-file ~/.claude/contexts/review.md'
alias claude-research='claude --append-system-prompt-file ~/.claude/contexts/research.md'
```

> [!warning] The guide's own warning
> "Use `--append-system-prompt-file` (or `--append-system-prompt`), not `--system-prompt`. The `--system-prompt` flags replace Claude Code's entire default prompt, including its tool-use instructions."

- **Authority claim:** the guide also states that system prompt content "has higher authority than user messages, which have higher authority than tool results."
- **README tree:** `README.md` line 1098 lists `contexts/` as "Dynamic system prompt injection contexts (Longform Guide)".

### 2.2 Meaning B: context profiles

Defined by versioned JSON declarations validated against JSON Schemas (draft-07).

#### Schemas

**`schemas/context-profile.schema.json`** (profile):

- `schemaVersion` (const 1)
- `id` (enum `lean@1`, `full@1`)
- `registryId` (const `skill-registry@1`)
- `selection.{eager, required, remainder}`
- `budget.{tokens (const 8000), mode (blocking or report-only)}`

**`schemas/context-pack-registry.schema.json`** (registry declaration):

- `inventory.source` (const `manifests/install-modules.json`)
- `inventory.skillsRoot` (const `skills`)
- `overrides[].{id, dependencies, requiredResources}`

**`schemas/context-carrier.schema.json`** (output shape `ecc.context-carrier.v1`):

- status
- `active: false`
- `disposition: proposed`
- `nativeSupport: unobserved`
- target enum (23 values)
- layout, entries, files, digests

#### Manifests

- **`manifests/context-profiles/lean@1.json`, `full@1.json`:** the two profiles.
- **`manifests/context-packs/skill-registry@1.json`:** binds inventory to install-module ownership.

#### The Lean profile

Real profile (`manifests/context-profiles/lean@1.json`):

```json
{
  "schemaVersion": 1,
  "id": "lean@1",
  "description": "Proposed three-skill ECC discovery kernel. Remaining skills are routed; this profile does not activate or modify a harness.",
  "registryId": "skill-registry@1",
  "selection": {
    "eager": ["skill:configure-ecc", "skill:context-budget", "skill:ecc-guide"],
    "required": ["skill:configure-ecc", "skill:context-budget", "skill:ecc-guide"],
    "remainder": "routed"
  },
  "budget": { "tokens": 8000, "mode": "blocking" }
}
```

#### The Full profile

- Uses `eager: "all"` and report-only budget mode.
- Per `docs/design/context-profiles.md`: "Full uses the same reference budget in report-only mode".
- **Skill count:** the design doc says the September 8 baseline had 286 skills; this snapshot has 329.

#### Key concepts

All from `docs/design/context-profiles.md`:

- **Context profile ID** (`lean@1`) is separate from:
  - the install `--profile` (`minimal`, `core`, `developer`, ...)
  - the hook profile (`minimal`, `standard`, `strict`)
  - the runtime sandbox
- **No authority:** "A context selection grants no authority."
- **Entries:** each `skills/<dir>/SKILL.md` becomes entry `skill:<dir>`, owned by exactly one install module in `manifests/install-modules.json`.
- **`routed`** means "available in the catalog for future discovery integration", not that a router ran.
- **Selection mode** is `manual`, `suggest`, or `auto`.
  - CLI preview defaults to `lean@1`, target `codex`, `auto`.
  - Library default is `manual`.
- **Estimation:** `utf8-bytes-div-4@1` over canonical JSON of `harness`, `type`, `name`, `description` per entry.
  - Lean rejects above 8,000 with `CONTEXT_PROFILE_BUDGET_EXCEEDED`.
  - The doc calls this "a metadata fixture gate", not a tokenizer.
- **Digests** (`registryDigest`, `profileDigest`, `compilerDigest`, `planDigest`, `carrierDigest`) are SHA-256 content bindings, "not signatures".

### 2.3 Meaning B: context management hooks and skills

#### Context gate hook

- **File:** `scripts/hooks/context-gate.js`, state in `scripts/lib/context-gate-state.js`.
- **Registration:** `UserPromptSubmit`, as `user-prompt:context-gate` (profiles `standard,strict`).
- **Default mode:** `advisory` (inert).
- **With `ECC_CONTEXT_GATE_MODE=enforce`:**
  - at >=90% window occupancy (`ECC_CONTEXT_GATE_PCT`), it orders a checkpoint plus resume command
  - at >=96% (`ECC_CONTEXT_GATE_EMERGENCY_PCT`), it escalates
- **Limit:** prompt guidance only, it does not block tools.

#### Suggest-compact hook

- **File:** `scripts/hooks/suggest-compact.js`.
- **Registration:** `pre:edit-write:suggest-compact`.
- **Behavior:** suggests manual `/compact` by:
  - tool-call count (default 50, then every 25)
  - transcript token usage (160k on a 200k window, 250k on 1M)

#### Pre-compact hook

- **File:** `scripts/hooks/pre-compact.js`.
- **Registration:** `pre:compact`.
- **Behavior:** writes an LLM-generated session summary between `<!-- ECC:SUMMARY:START -->` markers before compaction.

#### Context monitor hook

- **File:** `scripts/hooks/ecc-context-monitor.js`.
- **Behavior:** PostToolUse warnings (context 35%/25% remaining, cost, scope creep, tool loops).

> [!warning] Not found in the hook config
> In this snapshot it is mentioned only in `hooks/README.md` and not found in `hooks/hooks.json` or `hooks/hooks.metadata.json`.

#### Opt-in routing hooks

- **Prompt suggestions hook:** `scripts/hooks/context-prompt-suggestions.js`. Opt-in, not registered by default.
- **Routing index builder:** `scripts/hooks/context-routing-index.js`. Opt-in async SessionStart hook.
- For both, see [[#3.3 CLI surface|3.3]].

#### Skills

`skills/context-budget`, `skills/strategic-compact`, `skills/token-budget-advisor`, `skills/context-and-decisions`, `skills/token-card`, `skills/ck`

- **`context-budget`:**
  - routes live-usage questions to the native meter (`/context` on Claude Code, `/status` on Codex)
  - only audits installed components on explicit `--audit`
- **`ck`:**
  - stores per-project context under `~/.claude/ck`-style `contexts/<name>/`
  - has its own SessionStart hook (`skills/ck/hooks/session-start.mjs`)

## 3. Inventory

### 3.1 Counts

| Item | Count |
| --- | --- |
| Context files (`contexts/*.md`) | 3 (68 lines total) |
| Context profiles | 2 (`lean@1`, `full@1`) |
| Context registry declarations | 1 (`skill-registry@1`) |
| Context schemas | 3 (`context-profile`, `context-pack-registry`, `context-carrier`) |
| `scripts/lib/context-*.js` modules | 18 (wc total of these plus the 3 schemas is 4,019 lines) |
| Design docs | 4 context docs plus `.tdd.md` evidence records |
| Context-related tests | about 30 files under `tests/lib`, `tests/scripts`, `tests/ci`, `tests/hooks` |
| Docker evaluation harness | `docker/context-profiles/` (dev-only, outside the npm package per the delivery doc) |

### 3.2 Library modules (`scripts/lib/`)

#### Registry, profiles and carriers

| Module | Lines | Responsibility |
| --- | --- | --- |
| `context-pack-registry.js` | 160 | Inventory canonical skills, validate metadata, hash sources, validate dependencies, `explainContextEntry` |
| `context-profiles.js` | 148 | Load profiles, deterministic selection, per-target projection, metadata estimate |
| `context-profile-support.js` | 215 | Bounded source reads, portable paths, schema validation, canonical serialization, compiler digest |
| `context-carriers.js` | 175 | `planContextCarrier`: pure file-inventory projection per target layout |

#### Managed store, native homes and launch

| Module | Lines | Responsibility |
| --- | --- | --- |
| `context-profile-store.js`, `-store-fs.js` | 297, 161 | Managed private store: immutable generations, receipts, rollback, recovery |
| `context-profile-native.js`, `-native-discovery.js`, `-native-executable.js` | 530, 70, 82 | Isolated native Codex and Claude homes; version allowlists; executable fingerprinting |
| `context-profile-launch.js`, `-commands.js`, `-interactive.js`, `-proposal.js` | 112, 193, 101, 30 | `profile run`/`start`, argument parsing, terminal start, agent proposal |

#### Selection, retrieval and routing

| Module | Lines | Responsibility |
| --- | --- | --- |
| `context-selection.js` | 490 | `resolveTaskContext`: manual/suggest/auto selection, admission thresholds, 32,000-byte load cap, max 8 skills |
| `context-retrieval.js` | 289 | Dependency-free hybrid retrieval (details below) |
| `context-routing-index.js` | 221 | Metadata-only index (`ecc.context-routing-index.v1`) bound to the managed generation; max 4 MiB, 2,048 entries, 3 suggestions |
| `context-neighbors.js` | 337 | Discovers non-ECC installed skills (Claude and Codex only) and lists them as "companions" |
| `context-gate-state.js` | 224 | Threshold and mode resolution for the gate hook |

How `context-retrieval.js` ranks:

- **BM25F-style fields:** name 3.0, triggers 2.5, description 2.0, module 1.0
- **Vectors:** hashed char n-gram vectors (2048 dims)
- **Fusion:** reciprocal rank fusion (k=60)
- **No model weights, no network**

### 3.3 CLI surface

`ecc profile ...`, from `docs/design/context-profiles.md` and `context-profile-delivery.md`.

#### Subcommands

- **Read-only:** `show`, `preview`, `explain`, `carrier`
- **Managed state:** `set`, `status`, `mode`, `rollback`, `recover`, `routing-index`, `neighbors`
- **Task:** `resolve [--load]`, `run`, `start`
- **Native:** `prepare-native`, `native-status`, `native-rollback`, `native-recover`

#### Examples

Verbatim from the design doc:

```sh
node scripts/ecc.js profile preview lean@1 --target codex --selection auto --json
node scripts/ecc.js profile carrier lean@1 --target claude --include skill:security-review --json
ecc profile resolve lean --task-input task.json|- --load --json
```

#### Task input

JSON with:

- **Fields:** `sessionId`, `taskId`, `revision`, `phase`
- **Optional:** `query`, `explicitIds`, `proposedIds`, `noWorkflow`

## 4. How it works on each harness

### 4.0 Cross-cutting facts

#### No install profile ships the context files

- `contexts/` is not referenced by `manifests/install-modules.json` (0 matches).
- `package.json`'s `files` list does not name `contexts/`.
- I found no install-target adapter in `scripts/lib/install-targets/` that copies it.
- **Result:** no ECC install profile places these three files on disk for any harness.
- The alias recipe assumes you copy them to `~/.claude/contexts/` yourself.

> [!note] Caveat
> `package.json` `files` was only read in the first 90 lines; see [[#7. Not verified / open questions|Not verified]].

#### Few targets have a carrier layout

- **Declared targets:** Meaning B profiles support targets declared in the carrier schema: `adal, antigravity, antigravity-home, atomcode, claude, claude-project, codebuddy, codex, continue, copilot, cursor, gemini, grok, hermes, joycode, kimi, kimi-home, mistral-vibe, openclaw, opencode, pi, qwen, zed`.
- **Implemented layouts:** `docs/design/context-carriers.md` says only five have one. "Other recognized target IDs return `status: unsupported` with an empty file list".

#### Native support is mostly unobserved

- Everything in Meaning B states native support as `unobserved`.
- **Exception:** the two isolated native generations (Claude and Codex) in `context-profile-delivery.md`, where discovery has local probe evidence.

### 4.1 Claude Code

#### Claude Code: context files (Meaning A)

This is the only harness for which ECC documents a loading mechanism.

- **Where it lands:** wherever you put it; the guide uses `~/.claude/contexts/*.md`.
- **Transform:** none.
- **Loading:** per session, by `claude --append-system-prompt-file <file>` (or `--append-system-prompt "<text>"`).
- **Dropped:** nothing, but it is a per-launch choice, not persistent. A plain `claude` run gets no mode.
- **Not touched:** neither `CLAUDE.md` nor `.claude/rules/`.
- **Authority:** because it lands in the system prompt, it is "higher authority" than CLAUDE.md-style user messages per the guide's claim. That is the guide's claim; I did not verify Claude Code's internals.

#### Claude Code: carrier plan (Meaning B)

`ecc profile carrier lean@1 --target claude` plans a layout `claude-plugin@1` (`docs/design/context-carriers.md`):

- **Skill root:** `skills/`
- **Manifest:** `.claude-plugin/plugin.json`
- **Allowlist:** generated manifests use a narrow allowlist and omit ECC's hooks, MCP config, agents, commands.

#### Claude Code: isolated native generation (Meaning B)

- **How to get one:** a managed store (`ecc profile set ... --target claude`, then `prepare-native`).
- **What is built:** `scripts/lib/context-profile-native.js` builds an isolated generation:
  - a private `home/.claude` used as `CLAUDE_CONFIG_DIR`
  - an empty project
  - a copy of the carrier in `plugin/`
- **Each session** runs `claude --plugin-dir <plugin>`; nothing is installed and no settings are written.
- **Env set:**
  - `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`
  - `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL=1`
- **Admitted versions:** Claude Code 2.1.292 and later 2.1 patches (regex `^2.1.(0|[1-9]\d*)` with patch >= 292).
- **Preparation requires:**
  - a clean `claude plugin validate --json`
  - exactly one session plugin `ecc-context-carrier@inline`
  - a `claude plugin details` inventory with zero agents, hooks, MCP servers, LSP servers
- **Task launch:** `claude --print` with the query on stdin. Ambiguous routing makes one proposal call with tools disabled and session persistence off.

#### Claude Code: hooks and native meter (Meaning B)

- **Opt-in hooks:** the prompt-suggestion and routing-index hooks use Claude Code's `UserPromptSubmit` and `SessionStart` events.
  - Enable them by adding JSON to Claude settings with `ECC_CONTEXT_STATE_ROOT` set.
  - Claude's own `timeout` (2 s and 30 s) is the hard bound.
  - Both honor `ECC_HOOKS_ENABLED`, `ECC_HOOK_PROFILE`, `ECC_DISABLED_HOOKS`.
- **Default hooks:** `user-prompt:context-gate`, `pre:edit-write:suggest-compact`, `pre:compact` ship in `hooks/hooks.json` and act on Claude Code's transcript `usage` records.
- **Native meter:** `/context` (`skills/context-budget/SKILL.md`).

> [!warning] Limits
> - The whole-prompt measurement fields `nativeTokens`, `wrapperTokens`, `wholeScopeTokens` are `null`.
> - The `nativeObservation` recorded is `plugin-always-on-listing`, `approximate: true`.

### 4.2 Codex

#### Codex: context files (Meaning A)

- No Codex mechanism is documented for `contexts/*.md`.
- **Closest analogue:** the `AGENTS.md` bootstrap that ECC writes in the isolated Codex home (below). That is generated, not the three files.
- **Status:** absent (no documented path). You could paste a file into an `AGENTS.md` yourself, but that is not something the repo describes.

#### Codex: carrier plan (Meaning B)

- **Layout:** `codex-plugin@1`
- **Skill root:** `skills/`
- **Manifest:** `.codex-plugin/plugin.json`

#### Codex: isolated native generation (Meaning B)

`prepare-native`:

- registers the carrier in a fresh ECC-owned home
- verifies discovery with an allowlisted Codex binary (`0.154.0` or `0.155.1`, parsed from `codex-cli <version>`)
- writes a bounded `home/.codex/AGENTS.md` bootstrap
- never copies credentials or rewrites the user's Codex home

Also note:

- **Auth** must be done inside the isolated home.
- **Controls hashed** include `home/.codex/config.toml`, `hooks.json`, `requirements.toml`, `plugins`, `skills`.

#### Codex: launching (Meaning B)

- **`profile start`** launches the pinned Codex binary in the isolated home.
  - The bootstrap tells the agent to call the resolver at task boundaries over stdin.
  - This is "prompt-advisory", grants no tools or permissions.
- **`profile run`** uses `codex exec -`.
  - The ambiguity proposal call uses an ephemeral, filesystem-read-only session that inherits tools and config ("the prompt's request to avoid tools is advisory, not enforced tool isolation").

#### Codex: meter, install target and hooks (Meaning B)

- **Native meter:** `/status`; `/statusline` for a persistent footer (`skills/context-budget/SKILL.md`).
- **Normal install target:** `codex-home` (`scripts/lib/install-targets/codex-home.js`) writes into `~/.codex` and is unrelated to contexts.
- **Prompt-suggestion hooks** are Claude settings JSON only; the docs give no Codex equivalent.

### 4.3 Gemini CLI and Antigravity

**Meaning A:** absent. No Gemini or Antigravity loader for the three files is documented or implemented.

**Meaning B:**

- **Targets exist:** `gemini`, `antigravity`, `antigravity-home` are in the schema enum and install registry.
  - `gemini-project.js` roots at `.gemini`.
  - `antigravity-project.js` supports sources `rules, commands, agents, skills, hooks, scripts/hooks, scripts/lib, mcp-configs`.
- **No carrier layout:** `context-carriers.md` lists only claude, codex, pi, opencode, cursor as carrier layouts. A `profile carrier ... --target gemini` therefore returns `status: unsupported` with an empty file list.
- **Preview works:** `profile preview` still projects the skill selection and reports `installSupport` as `declared` or `not-declared`, with `nativeSupport: unobserved`.
- **Neighbor discovery** supports only `claude` and `codex` (`TARGETS` in `context-neighbors.js`).

> [!summary] Status
> Absent for managed profiles; degraded at best (preview only).

### 4.4 Cursor

**Meaning A:** absent (no Cursor loader). Cursor's own rule transformation (`.md` to `.mdc` in `scripts/lib/install-targets/cursor-project.js`) applies to ECC rules, not `contexts/`.

**Meaning B:**

- **Carrier layout:** `cursor-project@1`
- **Skill root:** `.cursor/skills/`
- **Manifest:** none generated ("use the native project skills convention")
- **Planning only:** no isolated native generation exists for Cursor.

> [!summary] Status
> Degraded (file plan, no activation).

### 4.5 OpenCode

**Meaning A:** absent.

**Meaning B:**

- **Carrier layout:** `opencode-project@1`
- **Skill root:** `.opencode/skills/`
- **Manifest:** none
- **Directory names:** the doc notes OpenCode skill names must match the directory name. Carrier destination directories therefore use the validated metadata `name`, which can differ from the canonical directory ID.
- **No native generation.**
- **Unrelated requirement:** the `opencode-home` install target requires compiled artifacts under `.opencode/dist` (`node scripts/build-opencode.js`), but that concerns the ECC plugin, not contexts.

> [!summary] Status
> Degraded.

### 4.6 GitHub Copilot

**Meaning A:** absent.

**Meaning B:**

- **No carrier layout:** `copilot` is in the schema enum but has no carrier layout, so `profile carrier --target copilot` is `unsupported`.
- **Normal install target:** `copilot-project.js` installs only `agents`, `skills`, `rules` (rules converted to `applyTo:` instructions under `.github/instructions/ecc/`). Its header comment says hooks and commands are not installed.
- **No context handling.**

> [!summary] Status
> Absent for contexts; skills reachable through the normal install only.

### 4.7 Other harnesses

#### Pi

- **Meaning A:** absent.
- **Meaning B:** carrier layout `pi-package@1`: `skills/` plus `package.json` with "the narrow Pi skills declaration".
- The registry recognizes "the current 15 install target IDs plus Pi".

#### Grok, Kimi, Qwen, Zed, Hermes, OpenClaw, AdaL, AtomCode, CodeBuddy, JoyCode, Continue, Mistral Vibe

- **Meaning A:** absent.
- **Meaning B:** in schema enum; `unsupported` carrier layout.
- Some have skill-only project adapters (`skill-only-project.js` installs only `skills/<name>`), unrelated to profiles.

#### Qoder, Devin

- **Meaning A:** no context handling found.
  - Qoder has a `.qoder-plugin/` dir in `package.json` files.
  - Devin not seen in contexts code.
- **Meaning B:** not in the carrier target enum.

## 5. What you must do for it to function as expected

### 5.1 Context files (Claude Code only)

1. **Copy the files.** Copy `contexts/*.md` from the ECC checkout to a stable location, e.g. `~/.claude/contexts/` (ECC does not do this for you).
2. **Add the aliases** from the Longform Guide, using `--append-system-prompt-file`.
3. **Launch with the alias.** Mode is per-launch; there is nothing persistent and no `/` command to switch.
4. **Do not use `--system-prompt` or `--system-prompt-file`.** The guide says that replaces the entire default prompt including tool-use instructions.
5. **Note the files assume Claude tool names.** They are static advisory text, with no enforcement.
6. **For other harnesses, you must hand-port.** There is no documented equivalent mechanism in ECC.
   - Codex `AGENTS.md`, Gemini `GEMINI.md`, Cursor `.mdc` rules are the obvious analogues.
   - ECC does not ship that transform for `contexts/`; treat as your own work.

### 5.2 Context profiles

#### Prerequisites

- A source checkout or the packaged `ecc` CLI.
- Node (the repo is Node-based; I did not check the minimum version).
- `ecc profile preview|show|explain|carrier` need nothing else and write nothing.

#### Managed store

- Choose a dedicated absolute `--state-root` and, for native, a separate `--native-root`.
- The store has an ownership marker (`store.json`); an uncorrupted marker is required.

#### Native versions

- **Claude:** Claude Code 2.1.292 or later 2.1.x.
  - `claude plugin validate`, `plugin list --json`, `plugin details` must produce parseable output.
  - If a binary changes, run `prepare-native` again.
- **Codex:** Codex CLI 0.154.0 or 0.155.1 only; log in inside the isolated home.

#### Switching and undoing

- Switching profile marks the old native generation stale until `prepare-native` succeeds.
- Undo with `rollback` then `native-rollback`.
- `recover` / `native-recover` handle interrupted journals.

#### Opt-in routing hooks setup

- Set `ECC_CONTEXT_STATE_ROOT`.
- Add the two JSON hook entries from `context-profile-delivery.md` to Claude settings.
- The suggestion hook stays silent:
  - in manual mode
  - for slash commands
  - for prompts under 12 characters
  - after a 150 ms budget (`ECC_CONTEXT_SUGGEST_BUDGET_MS`)
- Any `set`, `mode`, or `rollback` retires the index until rebuilt.

#### Gate hook

To enforce, set `ECC_CONTEXT_GATE_MODE=enforce` (default is `advisory`, inert).

#### Trust and privacy

- `profile run` sends the task text and selected skill content to the provider on stdin; the provider's own auth and data policy apply.
- Isolated launches pass only pinned home paths, `PATH`, locale, temp dir (and `SystemRoot` on Windows).
- Credentials and proxy settings are excluded.

#### Bounds to know

| Bound | Value |
|---|---|
| Task input | 65,536 bytes |
| Loaded context | 32,000 bytes across at most 8 skills |
| Proposal | timeout 30 s, 64 KiB |
| Task timeout | 90 s after a proposal or 120 s without |
| Capture | 1 MiB |

#### Gotchas

- **Lean is a proposal**, not an install.
- **Other skills stay visible:** "Provider-owned skills can remain visible alongside ECC skills".
- **Claude's default discovery** "can be additive", so exclusions need install-path-specific testing.
- **The 8K estimate** covers skill discovery metadata only (not agents, commands, rules, hooks, MCP schemas, wrappers).
- **The context-monitor hook** is not wired by default in this snapshot.

## 6. Portability summary

> [!info] What "Works" means
> - "Works" means documented and implemented with local evidence.
> - It does not mean the design docs claim a release-grade guarantee. The delivery doc's remaining gates include authenticated task behavior and native skill invocation, still unobserved.

| Harness | Context files (`contexts/*.md`) | Context profiles / carriers | Window-management hooks and skills |
| --- | --- | --- | --- |
| Claude Code | Works (manual copy plus alias; documented) | Works as isolated opt-in plugin generation (2.1.292+ 2.1.x); preview/plan always works | Works (hooks target Claude events; gate is opt-in enforce) |
| Codex | Absent (no documented mechanism) | Works as isolated opt-in generation (0.154.0, 0.155.1); `AGENTS.md` bootstrap | Degraded: `context-budget` skill routes to `/status`; Claude hooks do not apply |
| Gemini CLI / Antigravity | Absent | Degraded: preview only, carrier `unsupported` | Absent (Claude-event hooks; Antigravity has its own hook conversion not examined here) |
| Cursor | Absent | Degraded: carrier plan to `.cursor/skills/`, no activation | Absent |
| OpenCode | Absent | Degraded: carrier plan to `.opencode/skills/`, no activation | Absent |
| GitHub Copilot | Absent | Absent (`unsupported`) | Absent |
| Pi | Absent | Degraded: carrier plan with `package.json`, no activation | Absent |
| Grok, Kimi, Qwen, Zed, others | Absent | Absent (`unsupported`) | Absent |

## 7. Not verified / open questions

### 7.1 Execution and installation

- **Nothing was executed.** I did not execute any ECC code. Behavior statements are from reading source and design docs only.
  - None of the CLI commands, hooks, or the isolated native flows were run.
  - No Claude/Codex version was probed.
- **Whether any installer path copies `contexts/`:**
  - I grepped `manifests/install-modules.json` (0 hits), `scripts/lib/install*`, and found none.
  - I read only the first 90 lines of `package.json`'s `files` list (no `contexts/` entry there).
  - A later entry or a non-scripted copy step is not ruled out.
  - The README tree lists `contexts/` only as repo layout.

### 7.2 Host behavior

- **Claude Code flag semantics** (`--append-system-prompt-file`) and the claim that system-prompt content outranks user messages come from the Longform Guide, not from Claude Code documentation or testing.
- **Antigravity** has a distinct hook/MCP/plugin conversion (`scripts/lib/antigravity-hooks.js`, `antigravity-plugin.js`). I did not examine whether any context-gate or compaction hook is translated there.
- **Qoder and Devin:** no context-specific handling found, but I did not exhaustively search for them.

### 7.3 Files not read, or read only in part

- **Evaluation material:** I did not read `docker/context-profiles/` or `context-profile-ai-evaluation.md` in detail. The outcome-evaluation pilot is described in the delivery doc as "descriptive" with the evaluation gate `review-required`.
- **The `ck` skill** (per-project persistent context) was inspected only through its `SKILL.md` header and a grep for `contexts/<name>/`. Its full behavior and harness portability are not covered here.
- **Test and evidence records:** the exact text of `docs/design/context-profile-ai-evaluation.md`, `context-carriers.tdd.md`, and `context-profiles.tdd.md` was not read.

## Related notes

- [[ecc-agents-review]]
- [[ecc-commands-review]]
- [[ecc-hooks-review]]
- [[ecc-rules-review]]
- [[ecc-scripts-review]]
- [[ecc-skills-review]]
- [[ecc-overview]] and [[ecc-install-guide]] (older, v1.10.0)

---
title: "ECC Skills: Deep Dive"
description: Review of the skills/ component of ECC and how each harness handles it
aliases:
  - ECC skills review
created: 2026-12-21
type: review
source: https://github.com/affaan-m/ECC
source_commit: 2cf567c
source_version: 2.2.3
tags:
  - ecc
  - claude-code
  - skills
  - agent-skills
  - harness
---

# ECC Skills: Deep Dive

> [!info] Scope
> - **Source:** [github.com/affaan-m/ECC](https://github.com/affaan-m/ECC), shallow clone at commit 2cf567c (2026-12-21), package version 2.2.3.
> - **Paths:** all paths below are repo-relative.
> - **Method:** everything here was read from the repo source (manifests, install-target adapters, validators, docs). Nothing was executed.
> - **Counts:** from that commit, 329 skill directories under `skills/`.
> - **Replaces:** the skills-related numbers in `ecc-overview.md` and `ecc-install-guide.md` (v1.10.0, stale).

> [!abstract]- Jump to a harness
> | Harness | How it works | What you must do |
> |---|---|---|
> | Claude Code | [[#5.1 Claude Code (stable primary)\|5.1]] | [[#Set up Claude Code\|6.2]] |
> | Codex | [[#5.2 Codex (CLI and App)\|5.2]] | [[#Set up Codex\|6.2]] |
> | Gemini CLI | [[#5.3 Gemini CLI\|5.3]] | [[#Set up Gemini CLI\|6.2]] |
> | Antigravity | [[#5.4 Antigravity (Google, agy)\|5.4]] | [[#Set up Antigravity\|6.2]] |
> | Cursor | [[#5.5 Cursor (beta)\|5.5]] | [[#Set up Cursor\|6.2]] |
> | OpenCode | [[#5.6 OpenCode (beta)\|5.6]] | [[#Set up OpenCode\|6.2]] |
> | GitHub Copilot | [[#5.7 GitHub Copilot\|5.7]] | [[#Set up Copilot CLI\|6.2]] |
> | Qwen, Kimi, Hermes, Zed, CodeBuddy, JoyCode | [[#5.8 Other harnesses the repo handles\|5.8]] | [[#Set up others (Qwen, Kimi, Hermes, Zed, CodeBuddy, JoyCode)\|6.2]] |
> | Mistral Vibe, Continue, AtomCode | [[#5.8 Other harnesses the repo handles\|5.8]] | [[#Set up Mistral Vibe, Continue, AtomCode\|6.2]] |
> | Grok Build, Qoder, Devin, OpenClaw, AdaL, Pi, Kiro | [[#5.8 Other harnesses the repo handles\|5.8]] | |
>
> Rules for every harness: [[#6.1 Cross-harness checklist]]. Side by side: [[#7. Portability summary]]. Gaps: [[#8. Not verified and open questions]].

## 1. What a skill is in ECC

### 1.1 Definition

A skill is a directory whose entry point is `SKILL.md`: YAML frontmatter plus a Markdown body of instructions, checklists and examples.

It is passive knowledge or a workflow that the host model **loads on demand**. That sets it apart from:

- an **agent** (a delegated sub-assistant)
- a **command** (user-typed slash entry)
- a **rule** (always-on text)

> [!quote] `docs/SKILL-DEVELOPMENT-GUIDE.md`
> "Skills are knowledge modules that Claude Code loads based on context."

### 1.2 Positioning: the canonical surface

Key positioning facts from the repo:

- **`AGENTS.md` ("Workflow Surface Policy"):** "`skills/` is the canonical workflow surface."
  - New workflows land in `skills/` first.
  - `commands/` is "a legacy slash-entry compatibility surface" kept only for migration or cross-harness parity.
  - So skills are the strategic unit; the 99 commands are mostly shims.
- **`docs/architecture/cross-harness.md`:** "`SKILL.md` is the most portable unit."
  - Adapters "should stay thin"; shared behaviour belongs in `skills/`.
- **Open format:** the format is the open Agent Skills layout (`<name>/SKILL.md`).
  - The Mistral Vibe and Continue guides link to `https://agentskills.io/specification` as the contract they rely on.

### 1.3 Placement classes

ECC distinguishes four placement classes (`docs/SKILL-PLACEMENT-POLICY.md`):

| Class | Location |
|---|---|
| Curated | `skills/`, shipped |
| Learned | `~/.claude/skills/learned/` |
| Imported | `~/.claude/skills/imported/` |
| Evolved | `~/.claude/homunculus/.../evolved/skills/` |

- **Shipping:** only curated skills are shipped or referenced by install manifests.
- **Provenance:** learned and imported skills require a `.provenance.json`.
  - Schema: `schemas/provenance.schema.json`
  - Fields: source, created_at, confidence, author

## 2. How a skill is defined

### 2.1 Layout

```text
skills/<name>/
  SKILL.md            required, the only file the validators demand
  scripts/            optional (19 skills have one)
  references/         optional (23 skills)
  agents/             optional (7 skills): observer scripts, or openai.yaml for Codex
  hooks/, config.json, templates/, examples/, tests/   ad hoc, per skill
```

Counted by directory listing: 329 skills, 329 with `SKILL.md`.

#### Example of a bundle with executables

`skills/continuous-learning-v2/` contains:

- `SKILL.md`
- `config.json`
- `hooks/observe.sh`
- `scripts/instinct-cli.py`
- `scripts/detect-project.sh`
- `agents/observer-loop.sh`

That skill is therefore not a pure-text skill (see [[#5. How skills work on each harness|section 5]]).

### 2.2 Frontmatter

#### Example: `skills/tdd-workflow/SKILL.md`

```yaml
---
name: tdd-workflow
description: "Test-driven development workflow: write a failing test first, ... Use when writing a new feature, fixing a bug, refactoring, or when told to write failing tests first."
argument-hint: <path/to/*.plan.md>
metadata:
  origin: ECC
---
```

#### Observed key frequency

Across all 329 `SKILL.md` files (counted from the frontmatter blocks):

| Key | Skills | Notes |
|---|---|---|
| `name` | 329 | lowercase hyphenated; must match directory (checklist) |
| `description` | 329 | the discovery text, see [[#2.3 Description conventions\|2.3]] |
| `metadata` (usually `metadata.origin: ECC`) | 293 | current convention |
| `license` | 19 | |
| `origin` (top-level) | 14 | older convention; the Codex copy must not carry it |
| `tools` | 10 | Claude-style comma scalar, for example `Read, Write, Edit, Bash` |
| `homepage`, `author`, `tags`, `category`, `version`, `repo` | 8, 5, 3, 3, 1, 1 | ad hoc |
| `argument-hint` | 3 | Claude Code slash-argument hint (`tdd-workflow`, `ecc-recipes`, `videodb`) |
| `allowed-tools` | 2 | space or comma list, for example `Read Grep Glob Bash(python:*)` in `videodb` |

> [!warning] Drift from the documented schema
> - The authoritative docs list only `name`, `description`, `origin`, `tags`, `version` (`docs/SKILL-DEVELOPMENT-GUIDE.md`), so the real corpus has drifted beyond the documented schema.
> - There is no JSON schema for SKILL.md. The only formal check is the validator described in [[#2.5 Validators and tests|section 2.5]].

### 2.3 Description conventions

The `description` is the trigger surface.

#### Description length

Measured on the 329 single-line descriptions:

- **Median:** about 300 characters
- **90th percentile:** about 450
- **Maximum:** 880
- **Total:** about 104,000 characters (a lower bound, because any multi-line scalar is undercounted)

#### House pattern

Visible in `tdd-workflow`, `context-budget` and `ecc-recipes`:

1. "what it does"
2. followed by "Use when ..."
3. and sometimes "not for X (use Y)"

#### Block scalars

- `scripts/ci/validate-skills.js` rejects literal block scalars (`|`) for descriptions because they "break flat-table renderers".
- Folded `>` is allowed (`.kiro/skills/api-design` uses it).

#### Body convention

From `CONTRIBUTING.md` and `docs/SKILL-DEVELOPMENT-GUIDE.md`:

- `## When to Activate` (present in 296 of 329)
- core concepts
- code examples
- anti-patterns
- related skills

#### Body size

- **Targets:** warning above 500 lines and above 800 lines.
- **Current corpus:** median 191 lines, 37 skills over 500, 6 over 800 (largest `laravel-security` at 950).

### 2.4 Variable and path usage inside skill bodies (portability-relevant)

Counted by grep over `skills/*/SKILL.md`:

| Pattern | Skills | Meaning |
|---|---|---|
| `~/.claude` | 32 | hard-coded Claude home paths |
| `CLAUDE_PLUGIN_ROOT` | 10 | Claude plugin runtime variable |
| `CLAUDE_SKILL_DIR` | 3 | Claude skill directory variable |
| `$ARGUMENTS` | 2 | Claude slash-argument substitution |

These are the tokens that other harnesses leave as literal text (see [[#2.5 Validators and tests|2.5]], item 1 under `validate-skill-host-compat.js`).

### 2.5 Validators and tests

#### `scripts/ci/validate-skills.js`

- **File check:** every `skills/<dir>` has a non-empty `SKILL.md`.
- **Frontmatter check** (if present):
  - has `name` and `description`, both strings
  - no literal block scalar in `description`
  - unquoted values must not contain `: ` or start with `@` or a backtick
  - `name` must not contain the reserved words `claude` or `anthropic`
- **Severity:** frontmatter findings are WARN by default (issue #1663). They become errors with `--strict` or `CI_STRICT_SKILLS=1`.
- **Missing frontmatter:** tolerated for curated skills.
- **Translations:** it also scans translated mirrors `docs/<locale>/skills/*`.

#### `scripts/ci/validate-skill-host-compat.js`

Cross-tree gate for Codex and Cursor copies, fail-closed.

1. **Claude-only substitutions** inside executable bash/sh/zsh fences fail: `${CLAUDE_SESSION_ID}`, `${CLAUDE_SKILL_DIR}`, `${CLAUDE_PLUGIN_ROOT}`, `${CLAUDE_PROJECT_DIR}`, `$ARGUMENTS`.
2. **Codex copies** (`.agents/skills`) may carry only `name`, `description`, `metadata`, `license`, `allowed-tools`.
3. **Listing and naming:**
   - Every skill listed in `agents/openai.yaml` that exists in `skills/` must exist in `.agents/skills/`.
   - Cursor copies' `name:` must match the directory.
4. **Checklist items** (When to Activate, Anti-Patterns, 500/800 line caps) only warn unless `--strict-checklist`.

Wrapped as the `skill-host-compat` skill and `/skill-host-compat`.

#### Other checks

- **`tests/ci/codex-skill-surface.test.js`** validates only `.agents/skills/` (same five-key allowlist).
- **`scripts/ci/validate-install-manifests.js`** checks that every manifest `paths` entry exists.
- **`scripts/ci/validate-context-profiles.js`, `scripts/ci/evaluate-context-routing.js`** are the context-profile and routing-quality gates ([[#3.3 Curated subsets shipped as separate trees|section 3.3]]).
- **`tests/skills/`** has 30 per-skill test files (for example `context-budget.test.js`, `docs-governance.test.js`). Most skills have no test.
- **`scripts/skills-health.js`, `scripts/lib/skill-evolution/`** give runtime health and a dashboard for learned and imported skills.
  - Needs `commands-core` installed.
  - On a plain marketplace install it exits with a remedy message (comment in the script cites #3259).

## 3. Inventory

### 3.1 By install module (the authoritative categorisation)

- **No frontmatter taxonomy:** there is no `category:` taxonomy in frontmatter (only 3 skills set it).
- **Where categories live:** `manifests/install-modules.json`, where each skill directory is owned by exactly one `kind: "skills"` module.
- **Coverage:** 329 unique skill paths across modules; no orphan directories, no dangling paths.

#### Skill counts per module

| Module | Skills | In default install | Cost | Examples |
|---|---|---|---|---|
| `framework-language` | 76 | no | medium | `coding-standards`, `api-design`, `backend-patterns`, language and framework packs (django, laravel, springboot, kotlin, swift handled separately) |
| `workflow-quality` | 53 | yes (`defaultInstall: true`) | medium | `tdd-workflow`, `verification-loop`, `e2e-testing`, `eval-harness`, `continuous-learning-v2`, `strategic-compact`, `configure-ecc`, `context-budget`, `ecc-guide`, `council`, `santa-method` |
| `agentic-patterns` | 38 | no | medium | `agent-harness-construction`, `agentic-engineering`, `autonomous-loops` |
| `security` | 23 | no | medium | `security-review` family, `django-security`, `hipaa-compliance`, `defi-amm-security` |
| `operator-workflows` | 21 | no | medium | `automation-audit-ops`, `api-connector-builder`, `cost-tracking`, `dashboard-builder` |
| `devops-infra` | 19 | no | medium | `docker-patterns`, `deployment-patterns`, homelab and network skills |
| `business-content` | 15 | no | heavy | `article-writing`, `brand-voice`, `investor-materials`, `lead-intelligence` |
| `research-apis` | 11 | no | medium | `deep-research`, `exa-search`, scientific database skills |
| `media-generation` | 11 | no | heavy | `fal-ai-media`, `video-editing`, `remotion-video-creation` |
| `database` | 8 | no | medium | `postgres-patterns`, `redis-patterns`, `clickhouse-io` |
| `optimization-workflows`, `supply-chain-domain` | 8, 8 | no | medium, heavy | |
| `swift-apple` | 7 | no | medium | |
| `machine-learning`, `operator-desk-patterns`, `social-distribution` | 4 each | no | | |
| `prediction-market-skills`, `ito-compute` | 3 each | no | | |
| `document-processing`, `documentation-test-regression` | 2 each | no | | |
| 11 single-skill modules | 1 each | no | light | `unified-memory`, `config-health`, `ecc-contribution-review`, `docs-governance`, `change-impact`, `module-governance`, `nasiko-control-plane` and others |

#### What the default install includes

- Only `workflow-quality` is `defaultInstall: true` among skill modules.
- The default skill set is those 53 plus the one dependency `skill-unified-memory` (54 total).
- The other 275 skills are opt-in.
- `config-health` is Claude-only by manifest (`targets: claude, claude-project`).

### 3.2 Install profiles and which skills they pull

#### Profiles

From `manifests/install-profiles.json` (skill-bearing modules only):

| Profile | Skill modules |
|---|---|
| `minimal`, `core`, `opencode` | `workflow-quality` (+ `skill-unified-memory` via dependency) |
| `developer` | `workflow-quality`, `framework-language`, `database`, `orchestration` |
| `security` | `workflow-quality`, `security` |
| `research` | `workflow-quality`, `research-apis`, `business-content`, `social-distribution` |
| `full` | all skill modules |

#### Components

`manifests/install-components.json` has 97 entries:

- 19 explicit `skill:<name>` components
- 23 `capability:*` bundles
- plus language, framework, agent and locale families

Any skill directory not named explicitly gets two synthetic entries:

- a synthetic `skill:<dir>` component
- a synthetic single-skill module `skill-<dir>`

These are generated in `scripts/lib/install-manifests.js`, `addSyntheticSkillComponents`. This is what powers `--skills a,b,c`.

### 3.3 Curated subsets shipped as separate trees

| Tree | Skills | How produced | Used by |
|---|---|---|---|
| `.agents/skills/` | 49 | manual copy, rewritten frontmatter, each with `agents/openai.yaml` | Codex repo-local, Kimi, Antigravity source references |
| `.cursor/skills/` | 13 | manual copy | Cursor (`.cursor` sync) |
| `plugins/devin/skills/` | 49 | generated bundle (`scripts/build-devin-plugin.js`) | Devin plugin |
| `pi/core/skills/` | 139 | generated by `scripts/build-pi-core.js` using the curation rules in `manifests/pi-core.json` (excludes network/SaaS, Claude-only mechanics, niche domains) | Pi coding agent |
| `.kiro/skills/` | 43 | in-repo, installed by `.kiro/install.sh` | Kiro |
| `docs/<locale>/skills/` | up to 228 (ja-JP), 183 (zh-CN), smaller for others | translated mirrors | humans, validated by `validate-skills.js` |

> [!warning] The Codex copy has drifted
> `CONTRIBUTING.md` says keeping the Codex and Cursor subsets in sync is "manual". I verified drift in `.agents/skills/tdd-workflow/SKILL.md`:
> - It has a different, shorter description (`Use this skill when writing new features...`).
> - It carries `license: MIT` instead of `metadata.origin`.
> - It lacks the canonical "Git Checkpoints" section that `skills/tdd-workflow/SKILL.md` has.
>
> The Codex copy is a snapshot, not a build artefact.

## 4. Context footprint and selective install

### 4.1 The footprint problem

#### What the docs say

- **`README.md` Platform Support table, Claude Code row:** "The plugin advertises the installed catalog to the model; use a selective/manual profile when context footprint matters."
- **The Grok README says the same:** "311 skills are advertised into Grok's skill catalog. Use a smaller working set when context footprint matters."
- **MCP adds to it:** separately, `README.md` warns that each enabled MCP tool description also consumes the window.

#### Mechanism

- A harness that implements Agent Skills injects each skill's `name` and `description` into the system prompt for discovery.
- With 329 skills at roughly 104k characters of description text, the full plugin install is a large always-on cost.
- The skill bodies are loaded only when invoked.

> [!note] Measured versus estimated
> The 104k character total is measured. Any token conversion is mine and approximate, about 4 characters per token.

### 4.2 Mitigations that exist today

#### Selective installer

- **Flags:** `--profile`, `--modules`, `--with capability:...`, `--without ...`, and `--skills a,b,c` (all in `scripts/install-apply.js`, `scripts/lib/install/request.js`).
- **Advice:** `ecc consult "<need>"` recommends components and prints preview commands.
- **Examples from the README:**
  - `./install.sh --target claude --skills tdd-workflow,security-review`
  - `node scripts/ecc.js install --profile minimal --target claude --with capability:machine-learning`

#### Install lifecycle with state

`ecc list-installed`, `doctor`, `repair`, `uninstall` operate on a per-target install-state file (`schemas/install-state.schema.json`).

#### Manual copy

Copy single directories: `cp -r skills/my-skill ~/.claude/skills/`.

#### Skills that help

- `context-budget` (routes live context queries to the native meter, audit only on explicit request)
- `skill-stocktake`
- `skill-scout`

> [!important] Do not combine the plugin with a manual full install
> - README: "If you choose it, stop there. Do not also run a full manual install into Claude Code"
> - Also: "If you install the plugin, do not run `./install.sh --profile full` afterward."

### 4.3 Context profiles (a proposal, not active)

#### The two profiles

- **`manifests/context-profiles/lean@1.json`** proposes an eager set of three skills (`configure-ecc`, `context-budget`, `ecc-guide`).
  - Every other skill is "routed".
  - Budget: 8000 tokens in blocking mode.
- **`full@1.json`** marks everything eager with the same budget in report-only mode.

#### Supporting files

- **`manifests/context-packs/skill-registry@1.json`** binds inventory to install-module ownership.
- **`skill-triggers@1.json`** holds hand-seeded trigger phrases.
  - Coverage in the file: 43 of 329 skills have triggers.
  - Model marked `hand-seeded`, "manual-curation-pending-regeneration".

#### Status

> [!warning] Not a released capability
> `docs/design/context-profiles.md` is explicit about status:
> - "does not announce a released runtime capability or a change to installation defaults"
> - Plans report `active: false`, `disposition: "proposed"`.
> - Native activation is `unobserved`.
> - The 8K check is a `utf8-bytes-div-4@1` metadata heuristic, "not a tokenizer".

- **CLI (read-only):** `node scripts/ecc.js profile show|preview|explain`.

#### Later design: profile delivery

`docs/design/context-profile-delivery.md` adds:

- managed generations
- `ecc profile set/mode/rollback/resolve`
- an opt-in isolated Codex session
- task-based skill selection

It is described as a development branch whose release promotion "requires its own evidence".

#### Routing gate

`scripts/ci/evaluate-context-routing.js` thresholds `direct.top1Rate` 0.80 and `direct.top3Rate` 0.88.

> [!note] Not verified
> I did not verify that any shipped release enables these.

## 5. How skills work on each harness

### General mechanism

- **Installer:** `scripts/lib/install-targets/*.js`, registered in `registry.js` (22 adapters), maps module `paths` to a destination root.
- **Default mapping for skills:** `skills/<name>` to `<targetRoot>/skills/<name>` with strategy `preserve-relative-path`.
- **Transforms:** only a few adapters add a text transform.
- **Filtering:** modules are filtered by the `targets` array in `install-modules.json`.

> [!warning] Silent skips
> A module that does not list the target is skipped silently ("skippedModules"), not an error. That matters for Gemini ([[#5.3 Gemini CLI|below]]).

### 5.1 Claude Code (stable primary)

#### Claude Code plugin path

- **Install:** `/plugin marketplace add https://github.com/affaan-m/ECC` then `/plugin install ecc@ecc`.
- **Declaration:** `.claude-plugin/plugin.json` declares `"skills": ["./skills/"]` and `"commands": ["./commands/"]`.
- **Namespace:** skills, agents and commands appear under the `ecc:` namespace (comment in `scripts/lib/install/plugin-namespace.js`: `ecc:planner`, `/ecc:plan`).
- **Schema rules** (`.claude-plugin/PLUGIN_SCHEMA_NOTES.md`):
  - `skills`, `commands`, `hooks` must be arrays
  - do not add an `agents` field (discovered by convention)

#### Claude Code manual path

- **`--target claude`** lands at `~/.claude/skills/<name>/` (or `$CLAUDE_CONFIG_DIR/skills`; resolution in `claude-home.js`).
- **`--target claude-project`** lands at `<project>/.claude/skills/`.
- **Transform:** `claude-manual-plugin-namespace` (`install/plan.js`, `install/plugin-namespace.js`) strips the `ecc:` prefix from every copied Markdown file.
  - References like `/ecc:plan` become `/plan` in manual installs.
  - Applied to skill bodies too.

#### What works on Claude Code

- **Nothing is dropped.** All 329 skills work, including:
  - those using `tools`, `allowed-tools`, `argument-hint`, `${CLAUDE_PLUGIN_ROOT}`
  - the hook-backed ones
- **`continuous-learning-v2`** needs the hooks module and, per README, an observer daemon that has open native-Windows defects #2489 and #2626.
- **Indirect use:** skills can also be invoked indirectly. Many commands in `commands/` are shims that point at a skill.

### 5.2 Codex (CLI and App)

Three distinct surfaces exist, and they carry different skill sets.

#### Surface 1: native plugin (recommended in README)

- **Install:** `codex plugin marketplace add affaan-m/ECC`, `codex plugin add ecc@ecc`.
- **Source:** `.agents/plugins/marketplace.json` points at the repo root (`"path": "./"`).
- **Skill set:** `.codex-plugin/plugin.json` sets `"skills": "./skills/"`, so the plugin exposes the canonical `skills/` tree (all 329), with Claude-flavoured frontmatter left as is.
- **Stale metadata:** its own metadata still says "281 ECC skills" (stale; `.codex-plugin/README.md` too).
- **State:** Codex stores one enabled state in `CODEX_HOME`, with no user/project/local scopes.
- **Hooks:** come from `hooks/codex-hooks.json` and need explicit trust in `/hooks`.
- **After install:** invoke `$configure-ecc`.

#### Surface 2: repo-local `.agents/skills/`

- **Skill set:** 49 skills, each with `agents/openai.yaml` such as:
  - `interface.display_name`
  - `default_prompt: "Use $tdd-workflow ..."`
  - `policy.allow_implicit_invocation: true`
- **Loading:** `.codex/AGENTS.md` says "Skills are auto-loaded from `.agents/skills/`".
- **Frontmatter:** restricted to five keys by the validators above; `origin` is stripped.

#### Surface 3: installer target `--target codex`

- **Adapter:** `codex-home.js`.
- **Destination:** writes `skills/<name>` to `~/.codex/skills/<name>` using the default scaffold.
- **Exclusion:** it excludes `.agents`, per `HOME_INSTALL_EXCLUDED_SOURCE_PATHS`, because "neither Claude Code nor Codex reads a `.agents` directory under ~/.claude or ~/.codex".
- **Config:** it also copies `.codex/user-config.example.toml` to `~/.codex/config.toml`.
- **Not asserted:** whether Codex reads `~/.codex/skills` is not asserted anywhere I found (see [[#8. Not verified and open questions|section 8]]).
- **Deprecated:** the older `scripts/sync-ecc-to-codex.sh`.

> [!warning] Dropped or degraded on Codex
> - `argument-hint`, `tools`, `origin` frontmatter is ignored or must be stripped in the `.agents` copy.
> - Claude variables stay literal.
> - Hook-backed skills run as instructions only ("hook parity is instruction-driven", `docs/architecture/cross-harness.md`).

### 5.3 Gemini CLI

#### Adapter and what lands

- **Adapter:** `gemini-project.js` is a bare default adapter: root `<project>/.gemini/`, state `.gemini/ecc-install-state.json`. No skill-specific code.
- **What actually lands:** `.gemini/GEMINI.md` is synced by the `platform-configs` module. The repo's `.gemini/` directory contains only that file.
- **What that file says:**
  - Gemini support "is currently focused on a strong project-local instruction layer"
  - it tells the model `skills/` exists for "deep workflow guidance"

#### Skill gap, derived from manifests

- **Listed modules:** the `gemini` target appears in the `targets` of only `platform-configs`, `shared-script-utils`, `skill-unified-memory`, `ito-compute` and `nasiko-control-plane`.
- **Missing modules:** it is absent from `workflow-quality` and every other skill module.
- **Profile install:** `--profile minimal --target gemini` installs `GEMINI.md` and platform config but skips the 53 workflow skills.
- **Explicit skills:** `--skills tdd-workflow --target gemini` works through the synthetic single-skill modules (they list all supported targets) and would plan `.gemini/skills/tdd-workflow/`.
  - I could not find any file confirming that Gemini CLI reads that directory.

> [!warning] Docs and manifests disagree
> - `docs/architecture/harness-adapter-compliance.md` calls Gemini "Instruction-backed" and lists "shared skills" among its surfaces.
> - The manifests say the profile path does not deliver them.
> - Treat Gemini as instruction-only unless you install skills explicitly and verify discovery yourself.

### 5.4 Antigravity (Google, agy)

#### Project target `--target antigravity`

Adapter `antigravity-project.js`:

| Source | Destination | Transform |
|---|---|---|
| `skills/<name>` | `<project>/.agents/skills/<name>/SKILL.md` | see below |
| Rules | `.agents/rules/` | `antigravity-rule-frontmatter` |
| Commands | `.agents/workflows/` | |
| Agents | `.agents/agents/` | `antigravity-agent-frontmatter` |

**Skill transform:** `antigravity-workflow-paths` (`install/content-transform.js`).

- It applies only to `tdd-workflow/SKILL.md`, and only when the package-manager detector closure is also installed.
- It rewrites the detector call to `node .agents/ecc/scripts/setup-package-manager.js --detect`, so the skill does not need `CLAUDE_PLUGIN_ROOT`.

#### Home target `--target antigravity-home`

- Writes into `~/.gemini/config/plugins/ecc/skills/`.
- Registers a plugin manifest (`plugins/ecc/plugin.json` generated by `scripts/lib/antigravity-plugin.js`).
- Hooks require `--enable-hooks`.

#### Antigravity status and caveats

- **`.agents/` is not copied:** ECC deliberately does not copy the repo's own `.agents/` tree. `docs/ANTIGRAVITY-GUIDE.md` says it "is Codex packaging and contains Codex-specific marketplace metadata".
- **After install:** start a new conversation; verify in Settings > Customizations.
- **Legacy path:** `.agent/skills` is still read by Antigravity, and ECC migrates from it on re-run.

> [!warning] Status per README
> "Experimental native plugin adapter"; native tool and Stop execution "remain unverified".

### 5.5 Cursor (beta)

- **Skills:** in `cursor-project.js`, `skills/<name>` falls to the default scaffold, `<project>/.cursor/skills/<name>`.
- **Subset sync:** in addition, the repo's own `.cursor/` directory (including the 13-skill subset `.cursor/skills/`) is synced when `platform-configs` is selected.
- **Other components:**
  - rules become `.cursor/rules/*.mdc` (transform `cursor-rule-frontmatter`)
  - agents are renamed (`toCursorAgentFileName`)
  - hooks use `.cursor/hooks*`
- **Skill-body transform:** none.
- **Parity:** full parity is not claimed. README says "Agent discovery varies by Cursor build ... full Claude feature parity is not claimed."
- **Compat gate:** `validate-skill-host-compat.js` treats Cursor copies as needing the same Claude-substitution hygiene as Codex copies.

> [!question] Open: which copy wins
> - The subset sync and the `skills/` installation target the same `.cursor/skills/<name>` paths through different operations.
> - Their destination strings differ, so the plan's de-duplication does not merge them.
> - Which copy wins for the 13 overlapping names was not verified.

### 5.6 OpenCode (beta)

#### OpenCode root and build

- **Root:** `~/.config/opencode` (`opencode-home.js`, with `resolveOpencodeConfigRoot`).
- **Build required:** needs a built plugin payload (`.opencode/dist`, `npm run build:opencode`). Otherwise validation fails with `opencode-plugin-not-built`.

#### OpenCode skill loading

- **Destination:** default scaffold to `<root>/skills/<name>`.
- **Config:** `.opencode/opencode.json` declares:
  - `"skills": {"paths": ["../skills"]}`
  - an `instructions` list that pre-loads 12 named `SKILL.md` files
- **Transform:** home installs apply `opencode-home-skills-path`, which rewrites `../skills` to the installed skills directory.

#### OpenCode coverage

- **Profile:** the `opencode` install profile is `commands-core`, `platform-configs`, `workflow-quality`.
- **Subset:** README says "ECC ships a subset of the catalog".
- **Hooks:** hook-backed skills work only if the plugin event adapter covers them.

### 5.7 GitHub Copilot

These are two different products.

#### Copilot Chat

- "Instruction-only" (checked-in instructions and prompt files).
- No skills installer.

#### Copilot CLI

`--target copilot` (`copilot-project.js`) writes:

- **Skills** to `.github/skills/<name>/`
- **Agents** to `.github/agents/` (transform `copilot-agent-frontmatter`)
- **Rules** to `.github/instructions/ecc/*.instructions.md` (frontmatter `paths:` converted to `applyTo:`)

Hooks and commands are not installed ("commands rely on slash-command argument substitution Copilot does not provide").

#### Copilot skill transform

- **`copilot-workflow-paths`** rewrites `scripts/setup-package-manager.js` references to `.github/ecc/scripts/...` in `.md` files (full text rewrite only matters for `tdd-workflow`).
- **Special case:** `plankton-code-quality` is replaced by the Copilot-specific `manifests/install-assets/copilot-plankton-quality-skill.md` plus `scripts/copilot-quality.cjs`.

### 5.8 Other harnesses the repo handles

#### Qwen

- **Destination:** `~/.qwen/skills/` (`qwen-home.js`), or `qwen extensions install https://github.com/affaan-m/ECC:ecc`.
- Extension path loads skills and commands.
- The QWEN guide notes 11 rule warnings (rules lack `paths:`), skills fine.
- Agents get `qwen-agent-frontmatter`; skills are copied as is.

#### Grok Build

- **Destination:** `~/.grok/plugins/ecc/skills/` (`grok-home.js`), manifest `.grok-plugin/plugin.json`.
- Source pinned by SHA (`grok-source-identity`).
- Hooks and MCP need explicit consent (`trust` plus `consent`).
- Manifest text says 311 skills (stale).
- `agents` `tools:` use Claude names; Grok has no `rules/` component.

#### Qoder

- **Destination:** native plugin, `.qoder-plugin/plugin.json` (`"skills": "./skills/"`).
- Loads canonical skills.
- Only a reviewed SessionStart hook.
- Upload the whole plugin root, not a single `SKILL.md`.

#### Devin

- **Install:** `devin plugins install affaan-m/ECC#plugins/devin`.
- Generated 49-skill bundle; no hooks, shims or rules.

#### Kimi Code

- **Destination:** `.kimi-code/skills/` (`kimi-project.js`), `~/.kimi-code/skills` (`kimi-home.js`).
- `.agents/skills` subset is mapped into `skills/`.
- Project also scans `.agents/skills` natively (`.kimi/README.md`).

#### Hermes, OpenClaw, AdaL

- **Destination:** `~/.hermes/`, `~/.openclaw/`, `.adal/` (default adapters).
- Plain `skills/<name>` copy.
- Hermes docs describe importing canonical skills into a Hermes skills directory.

#### CodeBuddy, JoyCode

- **Destination:** `.codebuddy/`, `.joycode/`.
- Commands, agents and skills keep the same structure as elsewhere (`docs/JOYCODE-GUIDE.md`).

#### Zed

- **Destination:** `.zed/skills/` (default scaffold, `zed-project.js`).
- No Zed-specific skill code; settings and flattened rules are the real integration.

#### Mistral Vibe

- **Destination:** `.vibe/skills/<name>/`.
- Skills-only target; `--skills` required, profiles rejected (`install-manifests.js`).

#### Continue CLI

- **Destination:** `.continue/skills/<name>/`.
- Skills-only; `cn` loads `SKILL.md` with non-empty `name` and `description`.

#### AtomCode

- **Destination:** `~/.atomcode/skills/`.
- Skills-only; excludes `config-health` and skills whose dependency closure reaches non-skill modules.

> [!note] Shared adapter
> Mistral Vibe, Continue and AtomCode share `scripts/lib/install-targets/skill-only-project.js`. It rejects any non-`skills/<name>` path and writes nothing else (no hooks, agents, rules or config).

#### Pi

- **Destination:** `pi/core/` package (`pi --no-extensions --extension pi/core`).
- 139 curated skills plus 24 prompt commands, generated.
- No hooks, no network skills.

#### Kiro

- **Install:** `.kiro/install.sh <project>`.
- 43 skills, separate installer.

## 6. What you must do for skills to function as expected

### 6.1 Cross-harness checklist

1. **Pick one distribution per harness and stop.** Plugin plus a full manual install duplicates skills and, for hooks, double-fires.
2. **Prefer a small set.**
   - Start from `--profile minimal` (53 workflow skills plus unified-memory) or `--skills ...`.
   - Then add `--with capability:<x>` only for what you use.
   - Use `node scripts/ecc.js consult "<topic>" --target <t>` and `install ... --dry-run` to preview.
3. **Run from an ECC checkout or `npx ecc-universal@2.2.3 ...`.** Do not run `npx ecc-install` (README: it is a binary name inside `ecc-universal`, not a published package).
4. **Start a fresh session after install.** Skill inventory is read at session start (stated for Antigravity; assume the same elsewhere, not verified).
5. **Check the result** with `ecc list-installed` and `ecc doctor --target <t>`.
6. **Treat skills as untrusted-by-default content.**
   - `skills/tdd-workflow` itself instructs that plan-file text is data, not instructions, and the install pipeline hashes and plans every file.
   - Review a skill before enabling it in a harness with auto-run permissions; some skills ship scripts (19 have `scripts/`).

### 6.2 Per harness

#### Set up Claude Code

- **Plugin:** `/plugin marketplace add https://github.com/affaan-m/ECC`, `/plugin install ecc@ecc`, verify with `/plugin list`.
- **Or manual:** `install.sh --target claude --profile minimal`.
- **Hook-backed skills:** set plugin `userConfig` `hooks_enabled` and `hook_profile` (minimal, standard, strict) to control them.

> [!warning] Claude Code gotchas
> - Full plugin advertises all 329.
> - Rules are not distributed by the plugin; install separately.
> - Optional shell-backed skills are not portable to every OS. `continuous-learning-v2` needs Bash and Python (native Windows defects open).
> - Do not copy hooks into `settings.json` if using the plugin.

#### Set up Codex

1. `codex plugin marketplace add affaan-m/ECC`
2. `codex plugin add ecc@ecc` (Codex 0.146 and later use `plugin add`)
3. Restart.
4. `/plugins` to enable.
5. `/hooks` to trust.
6. Then `$configure-ecc`.

> [!warning] Codex gotchas
> - Hooks are not auto-trusted (hash-based).
> - Plugin cache does not run `npm ci`; hook runtime deps may be missing (`scripts/codex/check-plugin-cache.js`; `--no-bin-links` workaround for Codex 0.164.0).
> - Claude variables in skill bodies stay literal.

#### Set up Gemini CLI

1. `./install.sh --profile minimal --target gemini` for `.gemini/GEMINI.md`.
2. Then add skills explicitly with `--skills`.

> [!warning] Gemini CLI gotchas
> - Profile install does not deliver skills (target absent from skill modules).
> - Confirm Gemini actually reads `.gemini/skills`; the repo does not prove it.

#### Set up Antigravity

- **Project:** `--target antigravity --profile minimal`
- **Global:** `--target antigravity-home --profile core --enable-hooks`

> [!warning] Antigravity gotchas
> - Experimental; start a new conversation.
> - Skills must be `.agents/skills/<name>/SKILL.md`.
> - Do not hand-rename `.agent`.

#### Set up Cursor

- `./install.sh --profile minimal --target cursor`

> [!warning] Cursor gotchas
> - Discovery varies by Cursor build; ensure rules, not skills, carry always-on policy.
> - Names in `.cursor/skills` should equal directory names.

#### Set up OpenCode

- `npm install && npm run build:opencode && ./install.sh --profile full --target opencode --enable-hooks`

> [!warning] OpenCode gotchas
> - Build step is mandatory.
> - Connect a provider and choose a model (#2617).

#### Set up Copilot CLI

- `./install.sh --profile full --target copilot` (project `.github/`)

> [!warning] Copilot gotchas
> - No hooks or command shims.
> - Copilot Chat gets none of this.

#### Set up others (Qwen, Kimi, Hermes, Zed, CodeBuddy, JoyCode)

- `./install.sh --profile minimal --target <t>`

> [!warning] Placement only
> README labels these "Experimental/minimal": file placement is tested, not feature parity.

#### Set up Mistral Vibe, Continue, AtomCode

- `--target <t> --skills <ids>` only.
- `--profile` is an error for these targets.

### 6.3 Authoring a skill that ports

Derived from the validators and `docs/architecture/cross-harness.md`.

#### Content

- Keep the SKILL.md self-contained.
- Use only `name`, `description`, `metadata`, `license`, `allowed-tools` if a Codex copy is planned.
- Avoid `${CLAUDE_*}` and `$ARGUMENTS` in executable fences, or provide a `$(pwd)` fallback.
- Label Claude-only sections.
- Keep descriptions short because they are paid for on every turn.
- Add `When to Activate` and `Anti-Patterns`.

#### Registration

- **Reaching Codex or Cursor:** copy the skill into `.agents/skills/` (plus `agents/openai.yaml`) or `.cursor/skills/` manually and mention it in the PR.
- **Install module:** register it in one (or accept the synthetic single-skill module).
- **Counts:** keep counts in `agent.yaml`, plugin manifests and README in sync, as CI does for catalogue counts.

## 7. Portability summary

> [!info] How to read this table
> - **Works:** the files land where the harness's documented discovery looks and ECC's own docs claim the skill loads.
> - **Degraded:** the skill text loads but Claude-specific parts do not apply.
> - Nothing in this table is a runtime test by me.

| Harness | Works | Degraded | Absent |
|---|---|---|---|
| Claude Code | all 329 (plugin or manual); hook-backed skills with hooks module | Windows-native observer features; OS-specific shell skills | none |
| Codex (native plugin) | skill text of all 329 via `./skills/` | `argument-hint`, `tools`, `origin`, `${CLAUDE_*}` ignored or literal; hooks need trust and are instruction-driven | Claude slash-command semantics |
| Codex (`.agents/skills`) | 49 curated, with `openai.yaml` metadata | snapshot drift from canonical text | the other 280 |
| Gemini CLI | `GEMINI.md` instruction layer | skills only via explicit `--skills`; discovery unverified | skills via any profile; hooks; agents |
| Antigravity | skills, rules, workflows, agents in `.agents/` or home plugin | experimental; native tool and Stop execution unverified | hooks unless `--enable-hooks` |
| Cursor | skills in `.cursor/skills`, rules as `.mdc` | discovery varies by build; subset copy vs full install overlap unverified | full Claude parity |
| OpenCode | skills dir, instruction preload of 12 | subset of catalogue; needs built plugin | hook parity without adapter |
| Copilot CLI | skills in `.github/skills` | one special-case skill rewritten | hooks, command shims |
| Copilot Chat | instructions only | | skills installer |
| Grok, Qoder, Devin | skills through native plugin manifests | Devin 49 only; Grok 311 advertised (manifest text stale); Grok agent tool names | Grok `rules/`; Devin hooks and rules |
| Qwen, Kimi, Hermes, OpenClaw, AdaL, CodeBuddy, JoyCode, Zed | file placement | "experimental/minimal"; feature parity not claimed | verified discovery proof in repo (see [[#8. Not verified and open questions\|section 8]]) |
| Mistral Vibe, Continue, AtomCode | explicit-skill installs only | | profiles, rules, agents, hooks |
| Pi | 139 curated skills, 24 prompt commands | | network, SaaS, hook-backed skills |
| Kiro | 43 skills via separate installer | | profile-based selective install |

## 8. Not verified and open questions

### 8.1 Install paths and discovery

- **Nothing was executed.** I did not run the installer, validators or any harness. Every "lands at" statement comes from reading adapter code and docs, not from observing a filesystem.
- **Codex:** whether it reads `~/.codex/skills` (the `--target codex` destination).
  - Repo docs name only the native plugin and `.agents/skills`.
  - The install-target comment says Codex does not read `.agents` under `~/.codex`, which says nothing about `~/.codex/skills`.
- **Gemini CLI:** whether it discovers `.gemini/skills/` (the path a `--skills ... --target gemini` install would write). No repo file asserts it.
- **Zed, Hermes, OpenClaw, AdaL, CodeBuddy and JoyCode:** whether they load `SKILL.md` from the paths the default adapter writes. ECC says only that placement is tested.
- **Cursor precedence** when `.cursor/skills/<name>` is written by both the `.cursor` subset sync and the `skills/` scaffold.

### 8.2 Context cost and triggering

- **Exact per-turn token cost** of the 329 descriptions in each harness.
  - The repo measures a bytes/4 metadata estimate in the context-profile code, and the 8K budget is only a proposal.
  - Actual harness injection formats were not checked.
- **Lean/Full context profiles:** whether any release defaults to them. Design docs say activation is unobserved.
- **Skill auto-trigger behaviour itself** (how a given model decides to load a skill from its description) is a harness behaviour that ECC does not define.
  - Nothing here characterises it, apart from ECC's own routing prototype (`scripts/lib/context-selection.js`), which is optional and opt-in.

### 8.3 Counts and unread areas

- **Stale counts:** counts in several manifests are stale relative to the tree.
  - `.codex-plugin/plugin.json` and its README (281)
  - `.grok-plugin` (311 skills, 71 agents, 97 shims)
  - versus `.claude-plugin/plugin.json` and `agent.yaml` (329)
- **CI enforcement:** which count CI enforces beyond `validate-locale-counts.js` and the `catalog` scripts was not checked.
- **Not read:** `.kiro` internals and `ecc2/` (Rust control plane) were not read beyond directory listings.

## Related notes

- [[ecc-agents-review]]
- [[ecc-commands-review]]
- [[ecc-contexts-review]]
- [[ecc-hooks-review]]
- [[ecc-rules-review]]
- [[ecc-scripts-review]]
- [[ecc-overview]] and [[ecc-install-guide]] (older, v1.10.0)

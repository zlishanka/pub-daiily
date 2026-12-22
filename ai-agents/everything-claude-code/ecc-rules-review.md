---
title: "ECC Rules: deep dive"
description: Review of the rules/ component of ECC and how each harness handles it
aliases:
  - ECC rules review
created: 2026-12-21
type: review
source: https://github.com/affaan-m/ECC
source_commit: 2cf567c
source_version: 2.2.3
tags:
  - ecc
  - claude-code
  - rules
  - harness
---

# ECC Rules: deep dive

> [!info] Scope
> - **Source:** [github.com/affaan-m/ECC](https://github.com/affaan-m/ECC), shallow clone at commit 2cf567c (2026-12-21), version 2.2.3 (`.claude-plugin/plugin.json`).
> - **Paths:** all paths below are repo-relative.
> - **Method:** everything here was read from the repo source. Nothing about Codex, Gemini, Cursor or others is taken from memory (see [[#7. Not verified / open questions|section 7]] for what could not be verified).

> [!abstract]- Jump to a harness
> | Harness | How it works | What you must do |
> |---|---|---|
> | Claude Code | [[#4.1 Claude Code\|4.1]] | [[#5.1 Claude Code\|5.1]] |
> | Codex | [[#4.2 Codex\|4.2]] | [[#5.2 Codex\|5.2]] |
> | Gemini CLI, Antigravity | [[#4.3 Gemini CLI and Antigravity\|4.3]] | [[#5.3 Gemini CLI and Antigravity\|5.3]] |
> | Cursor | [[#4.4 Cursor\|4.4]] | [[#5.4 Cursor\|5.4]] |
> | OpenCode | [[#4.5 OpenCode\|4.5]] | [[#5.5 OpenCode\|5.5]] |
> | GitHub Copilot | [[#4.6 GitHub Copilot\|4.6]] | [[#5.6 GitHub Copilot\|5.6]] |
> | Qwen, Zed, CodeBuddy, JoyCode, Hermes, OpenClaw, Kimi, Adal | [[#4.7 Other harnesses the repo treats\|4.7]] | [[#5.7 Qwen, Zed, CodeBuddy, JoyCode, Hermes, OpenClaw, Kimi, Adal\|5.7]] |
> | Devin, Grok, Mistral Vibe, Continue, Qoder | [[#4.7 Other harnesses the repo treats\|4.7]] | |
>
> Side by side: [[#6. Portability summary]]. Gaps: [[#7. Not verified / open questions]].

## 1. What it is

### 1.1 Definition

Rules are ECC's "always-follow" standards. They are short Markdown files covering:

- coding style
- testing
- security
- git workflow
- patterns
- hook guidance

`README.md` (the "Agents, skills, hooks, and rules explained" section) defines them as "durable project or language standards" that are "always loaded, so install them selectively".

### 1.2 Rules versus skills

> [!quote] `rules/README.md`
> "Rules tell you what to do; skills tell you how to do it."

`docs/capability-surface-selection.md` gives the routing rule:

- **Use a rule** for "deterministic, always-on constraints that should be injected when a path or event matches".
- **Use a skill** for on-demand playbooks.

### 1.3 Key properties

- **Authored once, translated on install.** Rules are plain Markdown, authored once for Claude Code, and translated at install time for other harnesses.
- **They cost context.** They are loaded into every matching session. ECC's own advice is to start with `rules/common` plus one language pack (`README.md`, Claude Code details).
- **They enforce nothing by themselves.** A rule pack is not a harness config. Enforcement of the same ideas lives in hooks (`hooks/`), which the language `hooks.md` rule files merely document.

### 1.4 Plugin limitation

> [!warning] Claude Code plugins cannot ship rules
> `README.md` (line ~305): "Claude Code plugins cannot distribute `rules`, so add only the rule packs you actually want", followed by a manual `cp -R rules/common ~/.claude/rules/ecc/`.

- **No reason given.** The repo does not explain why. It only states the limitation and works around it with the installer or a manual copy.
- **Plugin manifest.** `.claude-plugin/plugin.json` lists `"rules"` only as a keyword, not as a component path. It declares `skills` and other fields instead.

## 2. How it is defined

### 2.1 Layout

`rules/` holds one `common/` pack plus language/framework packs:

- 22 pack directories
- 121 pack Markdown files, plus `rules/README.md`
- 122 `.md` files total, about 9,400 lines

```text
rules/
  README.md            installation documentation, not a rule
  common/              10 files, no frontmatter
  typescript/ python/ golang/ rust/ java/ kotlin/ swift/ ...   5 files each (python 6, web 7, react-native 8)
```

### 2.2 File format

Markdown with optional YAML frontmatter. The only frontmatter key used in the source rules is `paths:` (a glob list).

- **Common rules** have no frontmatter (0 of 10 have `paths:`).
- **Every language file** has it: all 111 pack files outside `common/` carry `paths:`, verified by grep per directory.

#### Example: `rules/python/coding-style.md`

```markdown
---
paths:
  - "**/*.py"
  - "**/*.pyi"
---
# Python Coding Style

> This file extends [common/coding-style.md](../common/coding-style.md) with Python specific content.
```

#### Example with narrower scoping: `rules/python/fastapi.md`

```markdown
---
paths:
  - "**/app/**/*.py"
  - "**/fastapi/**/*.py"
  - "**/*_api.py"
---
# FastAPI Rules
```

### 2.3 Conventions

From `rules/README.md`.

#### Extending the common pack

- Language files "extend" the common counterpart and link to it with a relative path (`../common/...`).
- This is why the README insists on copying whole directories and not flattening with `/*`:
  - files with the same names would overwrite each other
  - the relative links would break

#### Standard five files per language

- `coding-style.md`
- `testing.md`
- `patterns.md`
- `hooks.md` (PostToolUse formatter/linter/type-check hooks)
- `security.md`

#### Extra files in some packs

- `python/fastapi.md`
- `web/design-quality.md`
- `web/performance.md`
- `react-native/accessibility.md`
- `react-native/production-readiness.md`

Common has two extras beyond the classic set: `code-review.md`, `development-workflow.md`, and `agents.md`.

### 2.4 Agent names in the common agents rule

`rules/common/agents.md` contains plugin-namespaced agent names (`ecc:planner`, `Agent(subagent_type: "ecc:planner", ...)`).

For manual Claude installs, the prefix is stripped:

- `scripts/lib/install/plan.js` (line ~337) applies the `claude-manual-plugin-namespace` content transform to copied Markdown files without another transform.
- `scripts/lib/install/plugin-namespace.js` strips the `ecc:` prefix (regex `PLUGIN_NAMESPACE_PREFIX`).
- So the manual copy of this rule refers to bare agent names.

Other targets do not get this strip unless they inherit the same step. Only `claude` and `claude-project` are listed in `plan.js`.

### 2.5 Per-harness native rule files

These ship in the repo and are not generated from `rules/`.

| File | Role | Format |
|---|---|---|
| `CLAUDE.md` (88 lines) | Guidance for working on this repo in Claude Code | Plain Markdown |
| `AGENTS.md` (223 lines) | Cross-harness operating rules for this repo (principles, agent table, workflow) | Plain Markdown |
| `.codex/AGENTS.md` (108 lines) | "supplements the root `AGENTS.md` with Codex-specific guidance": model table, skill discovery | Plain Markdown |
| `.gemini/GEMINI.md` (48 lines) | Baseline workflow, coding standards, security checklist for Gemini CLI | Plain Markdown |
| `.github/copilot-instructions.md` (115 lines) | Always-active baseline for Copilot Chat in VS Code, plus prompt-defense baseline | Plain Markdown |
| `.cursor/rules/*.md` (39 files) | Pre-built Cursor rules: 9 `common-*` + 5 each for typescript, python, golang, swift, php, kotlin | Cursor frontmatter (`description`, `globs`, `alwaysApply`) |
| `.opencode/instructions/INSTRUCTIONS.md` | Consolidated rules for OpenCode, referenced from `.opencode/opencode.json` `instructions` array | Single Markdown file |
| `.qwen/QWEN.md` | Qwen context file | Plain Markdown |

#### Cursor example: `.cursor/rules/python-testing.md`

```yaml
---
description: "Python testing extending common rules"
globs: ["**/*.py", "**/*.pyi"]
alwaysApply: false
---
```

`.cursor/rules/common-coding-style.md` instead has `alwaysApply: true` and no globs.

## 3. Inventory

### 3.1 Packs by group

| Group | Packs | Files per pack | Notes |
|---|---|---|---|
| Common | `common` | 10 | No `paths:`. Files listed below. |
| Mainstream languages | typescript, python, golang, rust, java, kotlin, swift, csharp, cpp, php, ruby, perl, dart, fsharp | 5 (python 6) | Standard five-file set; all scoped by `paths:` |
| Web and frameworks | web (7), react (5), vue (5), nuxt (5), angular (5), react-native (8) | 5 to 8 | Frontend and mobile frameworks |
| Platform | arkts (5) | 5 | HarmonyOS |

**Common files:** agents, code-review, coding-style, development-workflow, git-workflow, hooks, patterns, performance, security, testing.

### 3.2 Totals

- **Pack directories:** 22.
- **Pack files:** 121 (10 common + 111 language/framework), plus `rules/README.md`.
- **The task brief's "23 rule files"** does not match a file count. It matches 22 packs plus README as directory entries.

### 3.3 Hand-authored native copies

- They exist only for Cursor (39 files, 7 packs) and OpenCode (1 consolidated file).
- The installer regenerates Cursor rules for all packs from `rules/` instead.

## 4. How it works on each harness

### Install mechanism

The central piece is the install manifest: `manifests/install-modules.json` module `rules-core`.

- **Module fields:** `kind: rules`, `paths: ["rules"]`, `defaultInstall: true`, `cost: light`.
- **Declared `targets`:** `claude, claude-project, cursor, copilot, antigravity, antigravity-home, codebuddy, joycode, qwen, zed, hermes, openclaw, kimi, kimi-home, adal`
- **Absent targets** (so `rules-core` is not planned for them): `codex`, `gemini`, `opencode`, `grok`, `mistral-vibe`, `continue`.
- **Profiles:** `rules-core` is part of the `core`, `developer` and later profiles in `manifests/install-profiles.json` (and the "Low-context" minimal-style profile description mentions rules).
- **Adapters:** per-target adapters live in `scripts/lib/install-targets/`.
- **Transforms:** content transforms are dispatched from `scripts/lib/install/content-transform.js`.

### 4.1 Claude Code

#### Native format

- `paths:` frontmatter is the "Claude Code convention" (stated in the header comment of `scripts/lib/install/copilot-rule.js`).
- Files **without** `paths:` are always-on.
- Files **with** `paths:` apply to matching files.
- The repo does not document the loader behavior in detail, it only relies on it.

#### Plugin path

`/plugin install ecc@ecc`: rules are NOT installed. This is the limitation in [[#1.4 Plugin limitation|section 1.4]].

#### Installer path

- **User level:** `scripts/lib/install-targets/claude-home.js` (function `getClaudeManagedDestinationPath`) maps `rules/` to `~/.claude/rules/ecc/` (constant `CLAUDE_ECC_NAMESPACE = 'ecc'`).
- **Pack directories are kept:** `~/.claude/rules/ecc/common/coding-style.md`.
- **Project level:** `claude-project.js` does the same under `<project>/.claude/rules/ecc/`.

#### Manual path

- `cp -r rules/common ~/.claude/rules/ecc/` (user level) or `.claude/rules/ecc/` (project level), per `rules/README.md`.
- `rules/install.sh typescript` style usage is also documented there (`./install.sh typescript`).

#### Transform and degradation

- **Transform:** only the `ecc:` namespace strip described in [[#2.4 Agent names in the common agents rule|section 2.4]]. Frontmatter is untouched.
- **Dropped:** nothing. This is the reference format.

### 4.2 Codex

#### Rule packs are not installed

- `codex` is not in the `rules-core` targets.
- `scripts/lib/install-targets/codex-home.js` only scaffolds `.codex/` (plus `config.toml` from `.codex/user-config.example.toml`).

#### What Codex gets instead

Codex gets instruction text through `AGENTS.md`.

- **Files shipped:** root `AGENTS.md` and `.codex/AGENTS.md` ("supplements the root `AGENTS.md`").
- **Config:** `.codex/config.toml` sets `persistent_instructions = "Follow project AGENTS.md guidelines. Use available MCP servers when they can help."`.
- **Reading order:** `docs/CODEX-NAVIGATION-GUIDE.md` tells Codex to read `AGENTS.md`, then `.codex/AGENTS.md`, and to "read language or domain rules before implementation" from `rules/`. That is a manual read, not an automatic load.

#### Transform and degradation

- **Transform:** none.
- **Dropped:** all `paths:` scoping and every language pack unless the agent opens them by hand.
- **Degraded:** to a single always-read file set.

### 4.3 Gemini CLI and Antigravity

#### Gemini CLI

Target `gemini`, `scripts/lib/install-targets/gemini-project.js`.

- **What is installed:** the native `.gemini/` scaffold, which contains `.gemini/GEMINI.md` (48 lines):
  - workflow
  - coding standards
  - security checklist
  - delivery standards
  - pointers to `AGENTS.md`, `skills/`, `commands/`, `mcp-configs/`
- **Status:** `README.md` states Gemini is "Experimental/minimal" with "file placement and instruction portability" tested, not full parity.
- **What is not copied:** `gemini` is not a `rules-core` target, so the `rules/<lang>/` packs are not copied. Only the condensed GEMINI.md reaches Gemini.

#### Antigravity

Targets `antigravity` (project) and `antigravity-home` at `~/.gemini/config/plugins/ecc`. Both are `rules-core` targets.

**Where it lands:**

- `antigravity-project.js` and `antigravity-home.js` flatten `rules/` using `createFlatRuleOperations`.
- Destination is `.agents/rules/` (project) or `<plugin root>/rules/`.
- Names look like `common-coding-style.md` and `typescript-testing.md` (`docs/ANTIGRAVITY-GUIDE.md`, "Expected project tree").

**Transform:** `antigravity-rule-frontmatter` (`scripts/lib/install/antigravity-rule.js`, `adaptAntigravityRule`).

- No frontmatter becomes `trigger: always_on`.
- `paths:` becomes `trigger: glob` with `globs: "<comma-joined>"`.
- A `description` is carried over if present.
- Rules that already have `trigger:` are left alone.

> [!quote] Reason given in the file header
> "Antigravity only attaches a workspace rule when its frontmatter declares an activation trigger (always_on, glob, model_decision or manual)"; without it the files sit on disk "and are never loaded".

**Legacy route:** `--target antigravity` with languages (`scripts/lib/install-executor.js`, around line 395 to 430).

- Copies only `rules/common` plus the selected language packs.
- Files are prefixed `common-` or `<language>-`, with the same transform.

### 4.4 Cursor

#### Where it lands

- **Target:** `cursor` (`scripts/lib/install-targets/cursor-project.js`), root `<project>/.cursor/`.
- **Flattening:** `rules/` goes to `.cursor/rules/<pack>-<file>.mdc` by `createFlatRuleOperations` with `toCursorRuleFileName` (renames `.md` to `.mdc`, skips README).

#### Cursor transform

`cursor-rule-frontmatter` (`scripts/lib/install/cursor-rule.js`, `adaptCursorRule`) outputs this frontmatter:

- **`description`:** the existing one, or the first `# ` heading.
- **`globs: [...]`:** from `paths:`.
- **`alwaysApply: true`:** only when there are no globs and the source is under `rules/common/`; otherwise `alwaysApply: false`.

#### Two competing sources

- Separately, the repo ships 39 hand-maintained `.cursor/rules/*.md` files (7 packs).
- The `.cursor` module path installs those too (flattened, also renamed to `.mdc`), via the same adapter.
- `takeUniqueOperations` de-duplicates by destination.

> [!warning] Name collision
> Two sources compete for the same `.cursor/rules/*.mdc` names for the 6 languages that exist in both places. I did not trace which one wins (see [[#7. Not verified / open questions|section 7]]).

#### Not installed

Root `AGENTS.md`: "Cursor treats nested AGENTS.md files as directory context; do not install ECC's root project identity into a host project's .cursor/" (`cursor-project.js`).

#### README count

- README claims "Rules | 39 | 9 common (alwaysApply) + 30 language-specific".
- That describes the shipped `.cursor/rules`, not what the transform produces from `rules/` (which covers all 22 packs).

### 4.5 OpenCode

Not a `rules-core` target.

#### Instructions array

`.opencode/opencode.json` has an `instructions` array:

- `AGENTS.md`
- `CONTRIBUTING.md`
- `instructions/INSTRUCTIONS.md`
- a list of `skills/*/SKILL.md` files

These are loaded as instruction context by OpenCode's own `instructions` config. The repo relies on this; OpenCode's behavior itself is not verified here.

#### Consolidated `INSTRUCTIONS.md`

- `.opencode/instructions/INSTRUCTIONS.md` is a hand-consolidated summary ("consolidates the core rules and guidelines from the Claude Code configuration") covering security first.
- **Absent:** the `rules/<lang>/` packs and `paths:` scoping.

#### Home install

- **Target:** `~/.config/opencode` (`opencode-home.js`).
- **Transforms:** `scripts/lib/install/content-transform.js` has `opencode-home-skills-path` and hook-disable transforms operating on `opencode.json`, not on rules.

### 4.6 GitHub Copilot

There are two distinct surfaces.

#### Copilot Chat (VS Code)

- **Instruction-only:** `.github/copilot-instructions.md` ("These instructions are always active"), plus `.github/prompts/`.
- **Origin:** hand-written, no conversion from `rules/`.

#### Copilot CLI

Target `copilot` (`scripts/lib/install-targets/copilot-project.js`, root `.github/`).

- **Supported source prefixes:** only `agents`, `skills`, `rules`, plus a few helper scripts.
- **Destination:** each rule file gets one per-file operation to `.github/instructions/ecc/<pack>/<name>.instructions.md` (README.md skipped).

**Transform:** `copilot-rule-frontmatter` (`scripts/lib/install/copilot-rule.js`, `adaptCopilotRule`).

- A `paths:` list becomes `applyTo: "glob1,glob2"` (comma-separated).
- No frontmatter or no `paths` becomes `applyTo: "**"`.
- Relative links between rules are rewritten to the `.instructions.md` names (outside fenced code blocks).
- Only `paths` is read, so other keys are dropped by design ("allowlist").
- An invalid `paths` (empty or non-string) throws.

> [!warning] Doc inconsistency
> - **Says no:** `README.md` (Copilot CLI "Limitations") says "ECC also does not install rules, commands, or hooks for Copilot. The `copilot` target installs skills and agents only".
> - **Says yes:** the same section earlier, the capability table, `copilot-project.js` and `manifests/install-modules.json` (`rules-core` lists `copilot`) all say rules are installed.
> - The code is authoritative here: rules are installed.

### 4.7 Other harnesses the repo treats

#### Qwen

Target `qwen`, `~/.qwen`.

- **`rules-core` target**, with no rule-specific transform (agents get `qwen-agent-frontmatter` only). Packs land as native `rules/` paths under `.qwen`.
- **Extension path** (`docs/QWEN-GUIDE.md`): Qwen warns on `rules/common/*` and `rules/README.md` because they lack `paths:` ("extension rules must be conditional").
- **User rules** in `~/.qwen/rules/` may be baseline.
- ECC deliberately does not add fake `paths: ["**/*"]`.
- *Source:* `qwen-home.js`, `docs/QWEN-GUIDE.md`

#### Zed, CodeBuddy, JoyCode

- Flattened rules (`createFlatRuleOperations`) into `.zed/rules`, `.codebuddy/rules`, `.joycode/rules`.
- No frontmatter transform.
- *Source:* `zed-project.js`, `codebuddy-project.js`, `joycode-project.js`, `docs/JOYCODE-GUIDE.md`

#### Hermes, OpenClaw, Adal

- `rules-core` targets.
- Their READMEs say `rules/ecc/` (Hermes, OpenClaw) or `rules/` (Adal) hold shared coding rules.
- *Source:* `.hermes/README.md`, `.openclaw/README.md`, `.adal/README.md`

#### Kimi

Targets `kimi`, `kimi-home` (`.kimi-code/`).

- `rules-core` target.
- `.kimi/README.md` says shared rules are kept "for portability and reference" and the native invocation surface is Agent Skills.
- So rules are reference material, not auto-loaded.
- *Source:* `.kimi/README.md`

#### Devin

- Plugin bundle `plugins/devin/` ships no rules.
- `docs/DEVIN-GUIDE.md`: Devin reads only top-level `rules/*.md`.
  - Nested language packs would not load.
  - `paths:` does not map to Devin's `trigger:` frontmatter.
- To use packs, copy them to `.devin/rules/` and replace `paths:` with `trigger:`.
- *Source:* `docs/DEVIN-GUIDE.md`

#### Grok

- `grok-home.js` exists; not in `rules-core` targets.
- No rules handling found.
- *Source:* `scripts/lib/install-targets/grok-home.js`

#### Mistral Vibe

- Not a `rules-core` target.
- `docs/MISTRAL-VIBE-GUIDE.md` line 56 mentions rule directories as native Vibe surfaces (context not fully read).
- *Source:* docs

#### Continue

- Skills only.
- "rules, agents, prompts, MCP servers, hooks, and config.yaml are not configured"
- *Source:* `continue-project.js`, `harness-capabilities.js`

#### Qoder

- Plugin loads skills, agents, commands, MCP.
- README does not list rules.
- *Source:* `README.md` harness table

## 5. What you must do for it to function as expected

### 5.1 Claude Code

1. **Do not rely on the plugin for rules.** Do one of:
   - run the installer with a profile that includes `rules-core` (profiles `core`, `developer`, and larger), targeting `claude` (user level, `~/.claude/rules/ecc/`) or `claude-project` (`.claude/rules/ecc/`)
   - copy directories by hand: whole pack directories, never `rules/*`
2. **Avoid a double install.** If you installed the plugin, do not also run `./install.sh --profile full` (README warns against double install).
3. **Start with `common` plus one pack.** Rules are always loaded for matching files, so extra packs cost context. `/context-budget` is the README's remedy when context is heavy.
4. **Check agent names.** `rules/common/agents.md` assumes ECC agents exist.
   - For a manual install, the installer strips the `ecc:` prefix.
   - A hand copy keeps `ecc:planner`-style names that will not resolve unless the plugin is also installed.
   - (Inference from the transform's purpose; not tested.)

### 5.2 Codex

- Ensure the project has `AGENTS.md` (and `.codex/AGENTS.md`).
- The language packs must be read manually or pasted.
- The README says Codex native hooks "require an explicit trust decision", but that is about hooks, not rules.

### 5.3 Gemini CLI and Antigravity

- **Baseline only:** install target `gemini` for `.gemini/GEMINI.md`.
- **Full packs:** use Antigravity's installer (`--target antigravity` or `antigravity-home`) instead.
  - Verify files sit directly in `.agents/rules/` (`docs/ANTIGRAVITY-GUIDE.md` troubleshooting "Rules do not apply").
  - Start a new conversation.

### 5.4 Cursor

- Run `./install.sh --profile minimal --target cursor` (README), then pass language names (`--target cursor python golang`).
- Rules are always visible to the model only if `alwaysApply: true` (common) or the glob matches.

### 5.5 OpenCode

- Run `npm run build:opencode`, then the installer (README row).
- Expect only the consolidated `INSTRUCTIONS.md` and `AGENTS.md`, not the packs.

### 5.6 GitHub Copilot

- **Chat:** use the checked-in `.github/copilot-instructions.md`.
- **CLI:** use `--target copilot`, which yields `.github/instructions/ecc/**.instructions.md`.

### 5.7 Qwen, Zed, CodeBuddy, JoyCode, Hermes, OpenClaw, Kimi, Adal

- Run the installer for that target with a profile including `rules-core`.
- No transform is applied, so any harness-specific activation semantics must be handled by hand.

### 5.8 General

- `install-state` files record what was installed (`ecc-install-state.json`).
- `ecc doctor` / `repair` / `uninstall` operate on that (README commands).

## 6. Portability summary

| Harness | Works | Degraded | Absent |
|---|---|---|---|
| Claude Code | Manual/installer copy to `.claude/rules/ecc/`, full `paths:` semantics | Plugin install gives no rules | |
| Codex | | Only `AGENTS.md` instructions; packs read manually | `paths:` scoping, `rules-core` |
| Gemini CLI | | Single `GEMINI.md` baseline | Language packs (`gemini` not a rules-core target) |
| Antigravity | Packs converted to `trigger: always_on / glob` | Description only carried if present | |
| Cursor | Packs converted to `.mdc` with `globs` and `alwaysApply` | Two sources for same names (unverified which wins) | Root `AGENTS.md` deliberately not installed |
| OpenCode | | Consolidated `INSTRUCTIONS.md` summary only | Packs and path scoping |
| Copilot CLI | Packs converted to `.instructions.md` with `applyTo` | README contradicts itself about this | |
| Copilot Chat (VS Code) | | Static `copilot-instructions.md` | Packs, path scoping |
| Qwen | Copied as-is | No frontmatter adaptation; extension path warns on common rules | |
| Zed, CodeBuddy, JoyCode | Flattened copy | No frontmatter adaptation, activation semantics unverified | |
| Hermes, OpenClaw, Adal, Kimi | Copied for reference | Kimi treats them as reference only | |
| Devin | | Manual copy plus `trigger:` rewrite per docs | Bundle ships no rules |
| Grok, Continue, Mistral Vibe | | | No rules transform found |

## 7. Not verified / open questions

### 7.1 Harness behavior

- **Claude Code's own rule loader** is assumed from ECC's docs and code comments, not from Claude Code documentation. This covers:
  - exact semantics of `paths:`
  - load order
  - whether subdirectories under `.claude/rules/ecc/` are recursively discovered
- **Real consumption was not tested.** I only read ECC's adapters and guides, so how the real harnesses (Codex, Gemini CLI, OpenCode, Cursor, Copilot, Antigravity, Qwen, Zed, Kimi, Devin) actually consume the produced files is untested.
- **Antigravity native loading** is flagged as partly unverified by `docs/ANTIGRAVITY-GUIDE.md` and `README.md` themselves ("authenticated native tool and Stop execution remain unverified").
- **Gemini CLI:** whether it actually reads `.gemini/GEMINI.md`, and how it merges with `AGENTS.md`, is inferred from ECC's own text, not verified.

### 7.2 Installer behavior

- **Cursor source precedence.** I did not trace which of the two competing sources (the generated `rules/` and the shipped `.cursor/rules/`) wins when both map to the same destination. The plan ordering in `cursor-project.js` (`getPriority`) and `takeUniqueOperations` decide this.
- **Grok and Mistral Vibe.** Whether `grok-home.js` or `mistral-vibe-project.js` install any rule-like files via default copy was not fully traced. No explicit rule handling was found.
- **Install script not read.** The `rules/install.sh` mentioned in `rules/README.md` (`./install.sh typescript`) is a root-level script reference. I did not read the script and did not execute anything from the repo.

### 7.3 Repo facts and counts

- **Why plugins cannot distribute rules** is not stated in the repo; only the limitation is. I did not find `.claude-plugin/PLUGIN_SCHEMA_NOTES.md` addressing rules (grep matched only unrelated "rules" wording).
- **File count.** Task brief says "23 rule files"; actual file counts are 121 pack files plus README (122 `.md`), 22 pack directories.

## Related notes

- [[ecc-agents-review]]
- [[ecc-commands-review]]
- [[ecc-contexts-review]]
- [[ecc-hooks-review]]
- [[ecc-scripts-review]]
- [[ecc-skills-review]]
- [[ecc-overview]] and [[ecc-install-guide]] (older, v1.10.0)

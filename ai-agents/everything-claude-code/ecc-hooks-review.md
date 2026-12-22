---
title: "ECC Hooks Review"
description: Review of how hooks are defined in ECC and how each harness handles them
aliases:
  - ECC hooks review
created: 2026-12-21
type: review
source: https://github.com/affaan-m/ECC
source_commit: 2cf567c
tags:
  - ecc
  - claude-code
  - hooks
  - harness
---

# ECC Hooks Review

> [!info] Scope
> - **Covers:** how hooks are defined in the ECC repo ([github.com/affaan-m/ECC](https://github.com/affaan-m/ECC)), what ships, and how each harness receives, transforms, degrades or drops them.
> - **Harnesses:** Claude Code, Codex, Gemini/Antigravity, Cursor, OpenCode, Copilot, and others.
> - **Read from:** a shallow clone at commit 2cf567c, 2026-12-21.
> - **Paths:** all repo paths are relative to the repo root.

> [!note] Method note
> The clone was only read, never executed. Every behavioral statement below comes from reading source, comments, docs and tests, not from running anything.

> [!abstract]- Jump to a harness
> | Harness | How it works | What you must do |
> |---|---|---|
> | Claude Code | [[#4.1 Claude Code (native, full)\|4.1]] | [[#Claude Code (plugin) setup\|Plugin]], [[#Claude Code (installer) setup\|Installer]] |
> | Codex | [[#4.2 Codex CLI (native plugin, reduced to one hook)\|4.2]] | [[#Codex setup\|Setup]] |
> | Gemini CLI | [[#4.3 Gemini CLI\|4.3]] | [[#Gemini CLI setup\|Setup]] |
> | Antigravity | [[#4.4 Antigravity (Google, Gemini-based; experimental)\|4.4]] | [[#Antigravity setup\|Setup]] |
> | Cursor | [[#4.5 Cursor (beta project adapter)\|4.5]] | [[#Cursor setup\|Setup]] |
> | OpenCode | [[#4.6 OpenCode (beta built plugin)\|4.6]] | [[#OpenCode setup\|Setup]] |
> | GitHub Copilot | [[#4.7 GitHub Copilot\|4.7]] | [[#Copilot setup\|Setup]] |
> | Hermes | [[#Hermes\|4.8]] | [[#Hermes setup\|Setup]] |
> | Grok | [[#Grok Build\|4.8]] | [[#Grok setup\|Setup]] |
> | Qoder | [[#Qoder\|4.8]] | [[#Qoder setup\|Setup]] |
> | DeepSeek Harness | [[#DeepSeek Harness\|4.8]] | [[#DeepSeek Harness setup\|Setup]] |
> | All others | [[#4.8 Other harnesses the repo treats\|4.8]] | |
>
> Consent applies everywhere: [[#5.1 Consent is a hard prerequisite everywhere]].
> Side by side: [[#6. Portability summary]]. Gaps: [[#7. Not verified and open questions]].

## 1. What it is

### 1.1 Definition

A hook is a command the host harness runs on a lifecycle event (before a tool call, after a tool call, session start, stop, and so on).

- **Input:** the command receives a JSON payload on stdin.
- **Output:** it can answer in one of two ways:
  - an exit code with stderr text
  - a structured JSON object on stdout

### 1.2 The four jobs hooks do in ECC

1. **Safety gates** that can block a tool call:
   - `block-no-verify`
   - `config-protection`
   - GateGuard (fact-forcing before edits and destructive shell)
   - MCP health pre-check
   - Hookify block rules
2. **Quality automation:**
   - format and typecheck at Stop
   - `console.log` warnings
   - design-quality reminders
   - commit-quality checks
3. **Memory and context:**
   - SessionStart context loading
   - PreCompact summary
   - session-end persistence
   - context gate and context monitor
   - opt-in session capsules
4. **Observation and telemetry:**
   - continuous-learning observations
   - governance capture
   - cost tracker
   - metrics bridge
   - skill-run tracker

> [!important] Hooks run code on your machine
> Hooks are the one ECC component that is executable code on the user's machine. They carry an explicit consent model ([[#5. What you must do for it to function as expected, per harness|section 5]]) that rules, skills and agents do not.

### 1.3 Claude Code native, reduced elsewhere

The hook graph is Claude Code native. Every other harness gets one of:

- a hand-written projection of a small subset
- an adapter that translates its events into the Claude shape
- nothing

The repo's own compliance matrix says this plainly (`docs/architecture/harness-adapter-compliance.md`):

- "Claude-native hooks do not imply parity in other harnesses"
- Its Gemini row is "Instruction-backed... No full ECC hook parity".

### 1.4 Key files

| File | Role |
|---|---|
| `hooks/hooks.json` | The canonical Claude hook graph (31 commands, 8 events) |
| `hooks/hooks.metadata.json` | Sidecar with stable `id`, `description`, `fingerprint` per entry, aligned by event and index |
| `hooks/README.md` | Operator documentation (349 lines) |
| `hooks/codex-hooks.json` | Codex projection (SessionStart only) |
| `hooks/antigravity-hooks.json`, `.antigravity-plugin/hooks.json` | Antigravity projection (byte-identical, one `config-protection` entry) |
| `hooks/qoder-hooks.json` | Qoder projection (SessionStart only) |
| `hooks/hermes/*.py` | Two Python hooks for Hermes |
| `hooks/memory-persistence/` | Human-readable lifecycle contract (`hooks.json` + `README.md`) |
| `.cursor/hooks.json`, `.cursor/hooks/*.js` | Cursor adapter (14 events, 16 files including `adapter.js`) |
| `.opencode/plugins/ecc-hooks.ts`, `.opencode/plugins/lib/ecc-runtime.ts` | OpenCode plugin |
| `.pi/extensions/index.ts`, `.pi/extensions/hook-runtime.js` | Pi adapter |
| `scripts/hooks/` | 70-odd Node implementations plus `observe.sh` and one Python script (`insaits-security-monitor.py`) |
| `scripts/lib/hook-flags.js` | Profile and disable-list logic shared by all adapters |

## 2. How it is defined

### 2.1 Claude format: `hooks/hooks.json`

This is Claude Code's own schema:

- Top level is a single `hooks` key.
- Under it, one array per event.
- Each element is a matcher group with a `hooks` list.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit|MultiEdit",
        "hooks": [ { "type": "command", "command": "node -e \"...bootstrap...\" node scripts/hooks/run-with-flags.js pre:config-protection scripts/hooks/config-protection.js standard,strict", "timeout": 5 } ]
      }
    ]
  }
}
```

#### Fields actually used in the file

- **`matcher`:** regex on tool name, or `.*`, or omitted for UserPromptSubmit
- **`type: "command"`**
- **`command`**
- **`timeout`:** seconds
- **`async: true`:** for non-blocking background jobs

> [!note] No identity metadata here
> No `description` or `id` is allowed in the file itself. `hooks/README.md` states that Claude Code reports any other key as unknown at load time, so identity metadata lives in the sidecar.

### 2.2 The sidecar and drift protection

`hooks/hooks.metadata.json` (`$schema: ../schemas/hooks-metadata.schema.json`) has `entries.<Event>[i]` with `id`, `description`, `fingerprint`. Example:

```json
{ "id": "pre:config-protection",
  "description": "Block modifications to linter/formatter config files. Steers agent to fix code instead of weakening configs.",
  "fingerprint": "b75c69a065b7" }
```

- **Fingerprint:** a hash of matcher plus commands.
- **Merge:** `scripts/lib/hooks-config.js` merges sidecar and graph for the installer, validator and dashboard.

CI checks (per `hooks/README.md`):

- `scripts/ci/validate-hooks.js` fails on drift or reorder without a sidecar update (`--update-fingerprints` refreshes).
- `scripts/ci/check-hooks-schema-keys.js` fails if `hooks.json` or `hooks/codex-hooks.json` carry keys outside the loader's documented set.

### 2.3 The command string and the bootstrap

Every command is a long inline `node -e "..."`. It works in three steps:

1. Resolve the ECC root.
2. `require` `scripts/hooks/plugin-hook-bootstrap.js`.
3. That launches either a dispatcher or `run-with-flags.js`.

#### Root resolution order

Read from the inline code:

1. `CLAUDE_PLUGIN_ROOT`
2. `CLAUDE_CONFIG_DIR` (default `~/.claude`, with WSL drive conversion), probed through `scripts/lib/resolve-ecc-root`
3. Well-known plugin directories (`plugins/ecc`, `plugins/marketplaces/...`, `plugins/cache/ecc/...`)

For Stop, SessionEnd and a few other events the wrapper also prints a one-line "Running hook" marker to stderr.

#### Why it looks like this

- **Reason:** portability across plugin install, manual install, Windows and WSL, without a shell script.
- **Cost:** the file is not human-editable. `hooks/README.md` tells users not to paste it into `settings.json`.

### 2.4 Profile gating: `run-with-flags.js` and `hook-flags.js`

Usage documented in the script header: `node run-with-flags.js <hookId> <scriptRelativePath> [profilesCsv]`. `scripts/lib/hook-flags.js` decides:

| Control | Values | Default | Notes |
|---|---|---|---|
| `ECC_HOOKS_ENABLED` | true/false (also 1/0, yes/no, on/off) | true | Master switch. Falls back to `CLAUDE_PLUGIN_OPTION_HOOKS_ENABLED`, then managed `ecc/setup.json` |
| `ECC_HOOK_PROFILE` | `minimal`, `standard`, `strict` | `standard` | Invalid values fall back to `standard`. Fallbacks: `CLAUDE_PLUGIN_OPTION_HOOK_PROFILE`, managed config |
| `ECC_DISABLED_HOOKS` | comma-separated hook ids | empty | Case-insensitive match on the id |
| `ECC_DRY_RUN` | `1` | off | Suppresses execution in adapters (Antigravity bridge checks it) |
| `ECC_HOOK_CONFIG` | path | `<plugin root>/ecc/setup.json` | Managed install fallback for enabled and profile |

#### Precedence

Highest first:

1. Explicit `ECC_*` env
2. Claude plugin `userConfig` (`hooks_enabled`, `hook_profile` in `.claude-plugin/plugin.json`)
3. The managed `setup.json`

#### When a hook runs

A hook runs only if all of these hold:

- hooks are enabled
- its id is not in the disabled list
- the active profile appears in the hook's profile list (default list if omitted: `standard,strict`)

#### Profile semantics

From `hooks/README.md`:

- **`minimal`** is essential lifecycle and safety only.
- **`standard`** is balanced.
- **`strict`** adds reminders and stricter guardrails.

Setting `off` is a setup-time value (`ecc setup`) and not a runtime profile.

### 2.5 Dispatchers consolidate many hooks into one process

To cut Node startup cost, several logical hooks run inside one command. Each keeps its own id and profile list.

#### `scripts/hooks/pre-bash-dispatcher.js`

Calls `PRE_BASH_HOOKS` in `scripts/hooks/bash-hook-dispatcher.js`:

- `block-no-verify` (minimal, standard, strict)
- `tmux-reminder` (strict)
- `git-push-reminder` (strict)
- `commit-quality` (strict)
- `gateguard-fact-force` (standard, strict)
- `auto-tmux-dev`

Each entry declares `mayRunChildProcess`, so the in-process caller can route git or linter work to a supervised child with a timeout.

#### `scripts/hooks/posttooluse-dispatcher.js`

| List | Members | `PostToolUse` entry |
|---|---|---|
| `SYNC_HOOKS` (8) | hookify, design-quality, edit accumulator, console-warn, governance-capture, session-activity-tracker, metrics-bridge, context-monitor | `post:dispatcher:sync` (timeout 30) |
| `ASYNC_HOOKS` (5) | post-bash dispatcher, quality-gate, observe, skill-track, capsule-recorder | `post:dispatcher:async` (async, timeout 45) |

> [!warning] Documentation mismatch
> `hooks/README.md` lists tmux reminder and git push reminder in the PreToolUse table without a profile, while the dispatcher gates them to `strict`. The code is the authority.

### 2.6 Output and blocking contract

From `hooks/README.md`, `docs/hook-bug-workarounds.md` and the scripts:

| Signal | Meaning in Claude Code |
|---|---|
| exit 0, empty stdout | Allow, no opinion. Hooks must not echo the input payload as a no-op response |
| exit 2 + stderr | Block (PreToolUse). `block-no-verify`, `config-protection`, hook-input-truncated fail-closed paths use this |
| other non-zero | Error, logged, does not block |
| stdout JSON `hookSpecificOutput.permissionDecision: "deny"` + `permissionDecisionReason` | Structured block with exit 0. GateGuard uses this (`denyResult()` in `scripts/hooks/gateguard-fact-force.js`) |
| stdout JSON `additionalContext` | Inject context. `scripts/hooks/pretooluse-visible-output.js` builds the PreToolUse form |
| `async: true` | Cannot block; background only |
| `stop_hook_active` in Stop payload | Hooks must not re-request continuation (Hookify and format-typecheck honor it) |

#### Operational rules

`docs/hook-bug-workarounds.md` adds:

- Consume stdin first.
- Keep stdout quiet for simple allow/block hooks.
- Send diagnostics to stderr.
- Restart the session after editing hooks (no hot reload).

#### Upstream issues that are not ECC bugs

That page also lists upstream Claude Code issues:

- false "Hook Error" labels
- early compaction
- MCP auth appearing live after compaction
- `529 Overloaded` pressure

### 2.7 Fail-closed input handling

#### Bounded stdin

`scripts/hooks/hook-input.js` bounds stdin:

- **Size cap:** `ECC_HOOK_INPUT_MAX_BYTES`, default and maximum 1048576.
- **Idle deadline:** `ECC_HOOK_INPUT_IDLE_TIMEOUT_MS`, default 3000.

#### Blocking on truncation

- **`run-with-flags.js`** keeps a `FAIL_CLOSED_ON_TRUNCATION_HOOKS` set: the three GateGuard ids plus `pre:mcp-health-check`.
  - If input exceeded the cap, these return exit 2 with "BLOCKED: Hook input exceeded N bytes".
- **The Bash dispatcher** (`runEntry` in `pre-bash-dispatcher.js`) also blocks on truncation and on any thrown error (exit 2).
- **Escape hatches** are narrow and per hook:
  - `ECC_GATEGUARD=off` or `GATEGUARD_DISABLED=1`
  - `ECC_MCP_HEALTH_FAIL_OPEN=yes`

#### Watchdog

- `scripts/hooks/hook-watchdog.js` kills orphaned hook processes.
- Hard deadline 330 s, parent poll every 2 s.
- Written for a Windows bash.exe wrapper leak.

## 3. Inventory (Claude graph, 31 commands)

### 3.1 Counts per event

Computed from `hooks/hooks.json`:

| Event | Commands |
|---|---|
| PreToolUse | 10 |
| UserPromptSubmit | 2 |
| PreCompact | 1 |
| SessionStart | 3 |
| PostToolUse | 2 |
| PostToolUseFailure | 3 |
| Stop | 8 |
| SessionEnd | 2 |

> [!warning] Stale figure
> `docs/HERMES-HOOKS.md` says "24 commands"; that number is stale.

### 3.2 The hook graph

| Event | Matcher | Hook id | Profiles | Can block |
|---|---|---|---|---|
| PreToolUse | `Bash` | `pre:bash:dispatcher` (block-no-verify, tmux, push, commit-quality, GateGuard, auto-tmux-dev) | per sub-hook | yes |
| PreToolUse | `PowerShell` | `pre:powershell:gateguard-fact-force` | standard, strict | yes |
| PreToolUse | `Write` | `pre:write:doc-file-warning` | standard, strict | no (warn) |
| PreToolUse | `Edit\|Write` | `pre:edit-write:suggest-compact` | standard, strict | no |
| PreToolUse | `.*` (async) | `pre:observe:continuous-learning` | standard, strict | no |
| PreToolUse | `Bash\|PowerShell\|Write\|Edit\|MultiEdit` | `pre:governance-capture` | standard, strict | no (inert unless `ECC_GOVERNANCE_CAPTURE=1`, per sidecar) |
| PreToolUse | `Write\|Edit\|MultiEdit` | `pre:config-protection` | standard, strict | yes (exit 2) |
| PreToolUse | `^mcp__` | `pre:mcp-health-check` | standard, strict | yes (fail-closed on truncation) |
| PreToolUse | `Edit\|Write\|MultiEdit\|NotebookEdit` | `pre:edit-write:gateguard-fact-force` | standard, strict | yes (deny JSON) |
| PreToolUse | `.*` | `pre:hookify-runtime` | minimal, standard, strict | yes (rule-defined) |
| UserPromptSubmit | none | `prompt:hookify-runtime`, `user-prompt:context-gate` | min+ / standard, strict | gate is advisory by default |
| PreCompact | `.*` | `pre:compact` | standard, strict | no |
| SessionStart | `.*` | `session:start`, `session-start:plan-canvas-sessions`, `session:start:capsule-recorder` | min+ / standard, strict / min+ | no |
| PostToolUse | `.*` | `post:dispatcher:sync`, `post:dispatcher:async` | see [[#2.5 Dispatchers consolidate many hooks into one process\|2.5]] | no |
| PostToolUseFailure | `^mcp__`, `Skill`, `.*` | `post:mcp-health-check`, `post:skill:track`, `post:failure:capsule-recorder` | standard, strict (capsule: all) | no |
| Stop | `.*` | `stop:hookify-runtime`, `stop:plan-canvas-pending`, `stop:format-typecheck` (timeout 300), `stop:check-console-log`, `stop:session-end` (async), `stop:evaluate-session`, `stop:cost-tracker` (async), `stop:desktop-notify` (async, standard+) | mixed | format-typecheck can request another turn |
| SessionEnd | `.*` | `session:end:marker`, `session:end:capsule-recorder` (both async) | all | no |

### 3.3 Notable hooks in more detail

#### GateGuard

*Source:* `scripts/hooks/gateguard-fact-force.js`, `docs/gateguard/`

- **What it denies**, until the model shows evidence of investigation:
  - first touch of a file via Edit/Write/MultiEdit/NotebookEdit
  - destructive Bash/PowerShell commands
- **Evidence it wants:** importers, public API, data schemas, rollback plan, quote of the user's instruction.
- **Rationale (from the header):** asking "are you sure?" gets a reflexive yes, demanding facts forces investigation.
- **How it denies:** with `permissionDecision: deny`.
- **Transcript use:** it reads the session transcript to credit prior searches. A Read alone is not evidence, per `docs/gateguard/design-notes.md` index.
- **State:** per-session, under `~/.gateguard` (`GATEGUARD_STATE_DIR` overrides; 30 minute idle window).
- **Supporting modules:** `scripts/lib/gateguard-*.js` (target class, turn scan, change profile, search evidence, read-only shell, state, metrics).
- **Trivial edits** pass via the change profile (`docs/gateguard/change-profile.md`: only removes questions; unknown profile asks everything).
- **Tuning env vars seen in source:**
  - `ECC_GATEGUARD=off`
  - `GATEGUARD_DISABLED=1`
  - `GATEGUARD_EXEMPT_GLOBS`
  - `GATEGUARD_BASH_ROUTINE_DISABLED=1`
  - `GATEGUARD_BASH_EXTRA_DESTRUCTIVE` (regex)
- **Not examined:** the file says a fuller package exists as `pip install gateguard-ai` (zunoworks/gateguard).

#### config-protection

*Source:* `scripts/hooks/config-protection.js`

- **Blocks:** exit 2 when an Edit/Write targets an existing ESLint, Prettier, Biome, Ruff, shellcheck or markdownlint config.
- **Also covers:** lint ratchet baselines, per `docs/HERMES-HOOKS.md`.
- **Allowed:** creating a config from scratch.
- **Deliberately excluded:** `pyproject.toml`.

#### block-no-verify

*Source:* `scripts/hooks/block-no-verify.js`

- **Blocks:** `--no-verify`, `-c core.hooksPath=` and related git config redirects.
- **How:** it parses shell statically (`scripts/hooks/lib/shell-scan`), including echo/printf piped to `sh`.
- **Limits:** the header lists what it cannot catch (runtime-built strings, `base64 -d`, numeric escapes): "it does not prove that none can run".

#### Hookify runtime

*Source:* `scripts/hooks/hookify-runtime.js`

- **Evaluates:** project-local `.claude/hookify.*.local.md` rules for events `bash`, `file`, `prompt`, `stop`, `all`.
- **Bounded:** 64 KiB per rule, 100 rules, 512-char patterns, 25 ms regex timeout.
- **Trust control:** rules tracked by git are ignored unless `ECC_HOOKIFY_ALLOW_TRACKED=1`, because "opening a repository must not activate repository-authored instructions".
- **Skipped with a diagnostic:** symlinked, oversized, malformed or unsafe-regex rules.

#### Context gate

*Source:* `scripts/hooks/context-gate.js`

- **Event:** UserPromptSubmit.
- **Default:** `ECC_CONTEXT_GATE_MODE=advisory` is inert.
- **`enforce`:**
  - injects an order at 90 percent context (escalating at 96 percent) to reach a clean stopping point and write a checkpoint under the sessions resume directory
  - makes `suggest-compact` and `ecc-context-monitor` stand down
- **Requirement:** its header says it only works if auto-compact is disabled or raised, since auto-compact fires around 83.5 percent.

#### Stop quality

*Source:* `stop-format-typecheck.js`, `check-console-log.js`

- **What it does:** batch format and `tsc` over files accumulated by `post-edit-accumulator.js`.
- **Opt-in repair:** `ECC_STOP_BUILD_FIX=1` asks for one `/build-fix` pass.
- **Unverified:** README states a live Claude repair loop remains unverified (tests use simulated compiler output).

#### Pre-compact and session end

*Source:* `pre-compact.js`, `session-end.js`, `scripts/lib/llm-summary.js`

- **Summary path:** shells out to `claude --model haiku -p` (model from `ECC_LLM_SUMMARY_MODEL`).
- **Recursion guard:** `ECC_SKIP_LLM_SUMMARY=1`.
- **Disclosure:** this is the "transcript-derived LLM egress" capability that the install consent screen discloses.

#### Continuous learning observation

*Source:* `observe-runner.js` -> `skills/continuous-learning-v2/hooks/observe.sh`

- **Runs on:** PreToolUse and PostToolUse (async).
- **Skips when:**
  - `ECC_HOOK_PROFILE=minimal`
  - `ECC_SKIP_OBSERVE=1`
  - in non-CLI entrypoints (`CLAUDE_CODE_ENTRYPOINT`)
  - for subagents (`agent_id` present)
- **Writes:** project-scoped observations.
- **Scrubbing:** `observe.sh` scrubs secrets before persisting, including in the cwd field and the parse-error fallback. It covers:
  - PEM blocks
  - key/secret/token assignments
  - DSNs, including truncated ones

#### Secret handling elsewhere

- **`governance-capture.js`** detects (does not redact) AWS keys, generic secrets, private keys, JWTs and GitHub tokens in tool I/O. It records `secret_detected` events, only when `ECC_GOVERNANCE_CAPTURE=1`.
- **`post-bash-command-log.js`** has redaction logic (matched by grep, not read in full).
- **Cursor's `before-submit-prompt.js`** only warns on `sk-`, `ghp_`, `AKIA`, `xox*` and private key patterns.

#### Session capsules

*Source:* `scripts/hooks/capsule-recorder.js`, `scripts/lib/capsule-recording`

- **Opt-in:** `ECC_CAPSULE_RECORDING=1`. Listed under all three profiles but inert without the env var.
- **Journals:** session boundaries and completed or failed tool calls into one `capsule-envelope/v1` capsule per session.
- **Purpose:** so `scripts/eval-harness.js` can verify, project, receipt or group it.
- **Never blocks:** every refusal is a stderr `[CapsuleRecorder]` line and exit 0.
- **Size cap:** `ECC_CAPSULE_MAX_BYTES`, default 2 MiB, about 3,000 tool calls.
- **Async on PostToolUse** because each append re-verifies the journal.

#### MCP health

*Source:* `mcp-health-check.js`

- **PreToolUse** probes the target MCP server (HTTP or process) with a TTL cache and backoff.
- **PostToolUseFailure** marks it unhealthy and attempts reconnect.
- **Auth-gated HTTP codes** (401, 403, 404, 405, 406...) count as reachable because the probe has no OAuth token.

#### Other hooks

- `insaits-security-monitor.py` and `insaits-security-wrapper.js`: optional security monitor, not wired into `hooks.json`
- `session-start.js`: bounded context load
  - `ECC_SESSION_START_MAX_CHARS` default 8000
  - `ECC_SESSION_START_CONTEXT=off`
- `ecc-statusline.js`
- `desktop-notify.js`
- `cost-tracker.js`
- `plan-canvas-*.js`

## 4. How it works on each harness

### 4.1 Claude Code (native, full)

> [!warning] Do not combine the two deliveries
> `README.md` warns that copying plugin hooks into `settings.json` duplicates execution.

#### Delivery A: plugin

- Claude Code v2.1+ auto-loads `hooks/hooks.json` from an installed plugin.
- `.claude-plugin/PLUGIN_SCHEMA_NOTES.md` has a section titled "The `hooks` Field: DO NOT ADD" and cites a regression test. Declaring it in `plugin.json` produces "Duplicate hooks file detected".
- Plugin options `hooks_enabled` and `hook_profile` come from `userConfig` and surface as `CLAUDE_PLUGIN_OPTION_*` env.

#### Delivery B: installer

- **Command:** `./install.sh --target claude --modules hooks-runtime --enable-hooks`
- **Merge:** `planClaudeHooksOperations()` in `scripts/lib/install-targets/helpers.js` merges `hooks/hooks.json` (plus sidecar ids) into `~/.claude/settings.json`.
  - Strategy is `merge-hook-ids`: idempotent, user entries preserved, ECC entries tracked by stable id for uninstall.
- **Copy:** other files under `hooks/` and `scripts/hooks`, `scripts/lib` go into `~/.claude/`.
- **Project scope:** `claude-project.js` does the same project-scoped.
- **Separate asset:** `manifests/install-assets/config-health-hooks.json` carries the `config-health` module's own SessionStart hook, so that module does not drag in the whole graph.

#### Transform and environment

- **Transform:** none to the schema, only root-path rewriting for manual installs.
- **Dropped:** nothing. Everything in [[#3. Inventory (Claude graph, 31 commands)|section 3]] is intended for this harness.
- **Env passthrough:** `CLAUDE_PLUGIN_ROOT`, `CLAUDE_CONFIG_DIR`, `CLAUDE_SESSION_ID` are consumed by the scripts.
- **Transcript:** several hooks read the transcript at `transcript_path`.

### 4.2 Codex CLI (native plugin, reduced to one hook)

> [!summary] Net effect
> GateGuard, config-protection, block-no-verify, observation and Stop automation do not run on Codex. `docs/architecture/harness-adapter-compliance.md` classifies Codex as "Instruction-backed: Treat hooks as policy text".

#### Codex source and install location

- **Source:** `hooks/codex-hooks.json`, referenced by `.codex-plugin/plugin.json` as `"hooks": "./hooks/codex-hooks.json"`.
- **Contents:** one `SessionStart` entry (matcher `.*`, id `session:start`) running `session-start-bootstrap.js`.
- **Root handling:** the inline code first requires `PLUGIN_ROOT` (the Codex-provided variable) and copies it to `CLAUDE_PLUGIN_ROOT`, throwing if missing.
- **Lands:** inside Codex's plugin cache after `codex plugin marketplace add affaan-m/ECC` and `codex plugin add ecc@ecc`.
- **State:** stored once in `CODEX_HOME` (normally `~/.codex`), no user/project/local scopes (`.codex-plugin/README.md`).

#### Dropped on Codex

Everything except SessionStart. From `.codex-plugin/README.md`:

- "handlers that block tools, use unsupported events, run asynchronously, or fail Codex's hook protocol stay out of the native bundle"
- No profiles: "Claude hook profiles are not Codex hook profiles".

#### Codex trust model

- Codex "does not silently authorize commands".
- Open `/hooks` in a new session, review and trust the definition.
- Trust is recorded against each definition's hash, so any change requires re-review.
- `/plugins` (enablement) and `/hooks` (trust) are separate controls.

#### The legacy installer path installs no hooks

- The `hooks-runtime` module in `manifests/install-modules.json` does not list `codex` among its targets (`claude`, `claude-project`, `cursor`, `opencode`, `codebuddy`, `antigravity`, `antigravity-home`).
- So the legacy `--target codex` installer path does not install hooks.
- `.codex/AGENTS.md` and `.codex/config.toml` contain no hook definitions.
- `.codex/AGENTS.md` says hooks are a "reviewed native subset with explicit trust". It tells the agent to treat hooks as one layer next to instructions and the sandbox (`sandbox_mode = "workspace-write"`).

### 4.3 Gemini CLI

- **Adapter:** `scripts/lib/install-targets/gemini-project.js` is a bare adapter: root `.gemini`, install-state file, no hook logic.
- **Module:** `hooks-runtime` does not list `gemini`.
- **Compliance matrix row:** "Instruction-backed... No full ECC hook parity".
- **Dropped:** all hooks. Guidance arrives only as instruction files, rules and skills.
- I found no Gemini CLI hook definition anywhere in the repo.

### 4.4 Antigravity (Google, Gemini-based; experimental)

> [!warning] Treat as unproven until you test it
> - `README.md` platform table: "Experimental native plugin adapter... CLI 1.3.5 validates local import; authenticated native tool and Stop execution remain unverified."
> - The plugin manifest description says "native acceptance pending".

There are two deliveries, which differ.

#### Antigravity delivery 1: static plugin file

- **File:** `.antigravity-plugin/hooks.json` (identical to `hooks/antigravity-hooks.json`).
- **Namespace:** `ecc-guardrails`.
- **Entry:** one PreToolUse entry, running `... -- --hook config-protection`.
- **Matcher:** `run_command|write_file|edit_file|write_to_file|replace_file_content|multi_replace_file_content`

The inline bootstrap is defensive. It denies (`{"decision":"deny"}`) if:

- stdin is not complete JSON within 3 s or over 1 MiB
- `workspacePaths` is missing
- it cannot bind a trusted external bridge runtime

It only accepts a runtime that meets all of these:

- its real path is outside every workspace root and outside the workspace's git common dir
- it is resolved from one of:
  - `ANTIGRAVITY_PLUGIN_ROOT`, `ECC_PLUGIN_ROOT`, `CLAUDE_PLUGIN_ROOT`
  - `~/.gemini/config/plugins/ecc`, `.../antigravity-suite`
  - `~/.claude/plugins/...`, `~/.agents/plugins/ecc`
- `runtime.protocol === 'ecc.antigravity-cli.v1'`

**Rationale:** a repo being opened must not be able to supply its own safety runtime.

#### Antigravity delivery 2: installer-generated config

`scripts/lib/antigravity-hooks.js` `buildAntigravityHooksConfig()` writes namespace `ecc-guard`:

| Event | Tools | Hooks |
|---|---|---|
| PreToolUse | `run_command` | `pre:bash:dispatcher` |
| PreToolUse | file tools | `pre:edit-write:gateguard-fact-force` and `pre:config-protection` |
| PreToolUse | write tools | `pre:write:doc-file-warning` |
| PostToolUse | | `post:edit:accumulator` |
| Stop | | `stop:format-typecheck`, `stop:check-console-log` |

- **Each calls:** `scripts/hooks/antigravity-hook-bridge.js --mode <pre-tool-use|post-tool-use|stop> --hook <id>`
- **Targets:** `antigravity-home` (`~/.gemini/config/plugins/ecc/`) and `antigravity` (project `.agents/`).
- **Config:** a `hooks: { enabled, profile }` block is merged into `ecc/setup.json` using `getHookProfile()`.

#### Antigravity bridge transform

*Source:* `scripts/hooks/antigravity-hook-bridge.js`

**Input.** Antigravity sends protojson-style camelCase (`toolCall.name`, `toolCall.args`, `conversationId`, `workspacePaths`). The bridge maps tool names:

| Antigravity tool | Claude tool |
|---|---|
| `run_command` | Bash |
| `write_file`/`write_to_file`/`create_file` | Write |
| `replace_file_content`/`multi_replace_file_content`/`edit_file` | Edit |

It also normalizes `CommandLine`/`TargetFile`/`Path`/`CodeContent`/`Content` into `command`, `file_path`, `content`.

**Execution.** It runs the shared ECC functions in-process: `runPreBash`, `runGateGuard`, `runDocFileWarning`, `runPostEditAccumulator`.

**Output.** It converts the result into `{decision: "allow"|"deny", reason}`.

- A deny is any non-zero exit code or `permissionDecision: deny`.
- Fails closed on PreToolUse (invalid or truncated input denies), fails open on others.
- At Stop, a non-empty stderr from format-typecheck becomes `{decision: "continue", reason}` (asks the agent to keep working).
- `fullyIdle === false` short-circuits to allow.

**Second adapter.** An experimental CLI adapter, `scripts/antigravity/hook-bridge.js`, accepts only `config-protection`, `gateguard-fact-force`, `block-no-verify`, `pre-bash-commit-quality`.

#### Dropped on Antigravity

- observation
- session memory hooks
- hookify
- context gate
- MCP health
- every event other than PreToolUse/PostToolUse/Stop

#### Antigravity controls

*Source:* `docs/ANTIGRAVITY-GUIDE.md`

- `--enable-hooks` / `--no-hooks`
  - Reinstalling with `--no-hooks` deactivates previously installed ECC hooks, including legacy bridges, and preserves other hook namespaces.
- `ECC_HOOK_PROFILE`
- `ECC_DISABLED_HOOKS`
- `ECC_DRY_RUN=1`
- `--profile minimal --no-hooks` is the documented low-footprint path.

### 4.5 Cursor (beta project adapter)

> [!warning] Status
> README table says "Beta project adapter... hook events use profile-gated dispatchers, but full Claude feature parity is not claimed".

#### Cursor source and install

- **Source:** `.cursor/hooks.json` (`"version": 1`, per-event arrays of `{command, event, description, timeout?}`) and `.cursor/hooks/*.js`.
- **Installer:** `scripts/lib/install-targets/cursor-project.js`, module `hooks-runtime`, copies `.cursor/hooks` and `.cursor/hooks.json` to the project's `.cursor/`.
- **No double handling:** the generic `.cursor` copy step excludes them.
- **Install state:** project scoped.

#### Cursor events registered (14)

- **Session:** sessionStart, sessionEnd, preCompact, stop (timeout 300)
- **Shell:** beforeShellExecution, afterShellExecution
- **Files:** afterFileEdit, beforeReadFile
- **MCP:** beforeMCPExecution, afterMCPExecution
- **Prompt:** beforeSubmitPrompt
- **Subagents:** subagentStart, subagentStop
- **Tab:** beforeTabFileRead, afterTabFileEdit

Several have no Claude analogue (Tab events, beforeReadFile, subagent events).

#### Cursor adapter transform

- **Mapping:** `.cursor/hooks/adapter.js` `transformToClaude()` maps Cursor stdin to Claude's `tool_input`/`tool_output`/`session_id`.
  - Cursor fields: `command`, `file_path`/`path`/`file`, `output`/`result`, `conversation_id`, `workspace_roots`.
  - The original is kept under `_cursor`.
- **Execution:** it then shells out (`runExistingHook`) to the same `scripts/hooks/*.js` files (for example `block-no-verify.js`, `pre-bash-dev-server-block.js`, `post-edit-accumulator.js`).
- **Profile fallback:** `fallbackHookEnabled()` reimplements the profile logic if the shared lib is not found.
- **Runtime root:** `.cursor/` for installed layout or the repo root for the source layout.

> [!note] Design detail from `before-shell-execution.js`
> Cursor "may execute only the first hook registered for an event", so one event-level dispatcher runs every blocking shell guard in sequence.

#### What blocks on Cursor

- **`beforeShellExecution`:** block-no-verify, dev-server block on non-Windows.
  - Exits 2 on truncated or unreadable stdin when a blocking guard is enabled.
- **`beforeTabFileRead`:** exit 2 on `.env`, `.key`, `.pem`, credentials, secret paths.
  - Also fails closed.

Advisory only:

- **`beforeReadFile`** warns.
- **`beforeSubmitPrompt`** warns about secret patterns; fail-open on malformed input.
- **tmux reminder:** strict, non-Windows, only outside tmux.

#### Dropped relative to Claude

- GateGuard, config-protection, MCP health, hookify, context gate, capsules, observation hooks in the Cursor graph
  - I did not find them in `.cursor/hooks.json`; not exhaustively verified.
- PowerShell matcher
- async semantics

### 4.6 OpenCode (beta built plugin)

> [!warning] No enforcement on OpenCode
> There is no GateGuard, no config-protection and no block-no-verify on OpenCode. `.opencode/README.md` states the tool-before callbacks "provide bookkeeping and advisory reminders. They do not run ECC's canonical Bash guards or reject commands such as `git commit --no-verify`. Native OpenCode permission rules remain the execution boundary."

#### OpenCode source and event maps

- **Source:** `.opencode/plugins/ecc-hooks.ts` plus `.opencode/plugins/lib/ecc-runtime.ts`.
- **Exports:** a V1 factory `ECCHooksPlugin` and a V2 definition `{ id: "ecc-hooks", setup(ctx) }`.
- **Guard:** a per-directory guard prevents double registration.

V2 registration maps:

| Event | V2 registration |
|---|---|
| `tool.execute.before` | `ctx.tool.hook("execute.before")` |
| `tool.execute.after` | `execute.after` (V2 `shell` tool matched as V1 `bash`) |
| `file.edited` | derived from completed write/edit |
| `session.*`/`todo.updated`/`file.watcher.updated` | via `ctx.event.subscribe` |
| `shell.env` | `ctx.shell.hook("create.before")` |
| compaction | `ctx.session.hook("compaction")` |
| `permission.ask` | `ctx.permission.hook("evaluate")` |

#### OpenCode build and consent

- **Build first:** `npm run build:opencode` writes `.opencode/dist/`.
- **Missing build:** `scripts/install-apply.js --target opencode` fails fast, because OpenCode otherwise "detects the slash commands but silently skips plugin hooks and tools" (`.opencode/README.md`).
- **Off by default:** the default OpenCode profile intentionally excludes `hooks-runtime` (`manifests/install-profiles.json`).
- **Opt in:** `--modules hooks-runtime --enable-hooks`.
- **Without consent:** `scripts/lib/install/hook-consent.js` rewrites the plugin registration so the plugin loads inert. It uses the `opencode-disable-ecc-hooks` and `opencode-disable-plugin-entrypoint` transforms.

#### OpenCode is a reimplementation

- This is a reimplementation in TypeScript, not a call into `scripts/hooks/`.
- The runtime comment at `ecc-runtime.ts` line 108 notes the `posttooluse-dispatcher.js` is never invoked by OpenCode.
- It honors `ECC_HOOK_PROFILE` (ordered minimal < standard < strict) and `ECC_DISABLED_HOOKS`.

#### OpenCode permission handling

- Its `permission.ask` handler auto-approves read-only tools (`read`, `glob`, `grep`, `search`, `list`) and, per README, "safe operations".
- On handler error it denies.

#### Extras not in Claude

- 20+ OpenCode events
- custom tools (`run-tests`, `security-audit`, `changed-files`, and others)

### 4.7 GitHub Copilot

- **Hooks:** absent.
- **Copilot Chat:** instruction-only, hooks not adapted (README table).
- **Copilot CLI:** `scripts/lib/install-targets/copilot-project.js` header comment: "ECC's hooks target Claude Code's event model, and commands rely on slash-command argument substitution Copilot does not provide, so neither is installed here."
- **Supported source prefixes:** only `agents`, `skills`, `rules`.
- **Tool permissions:** the compliance doc adds that Copilot CLI governs them at session level with `--allow-tool` and `--deny-tool`.

### 4.8 Other harnesses the repo treats

#### Hermes

- Two Python hooks only (`config-protection.py`, `check-console-log.py`) via module `hermes-hooks`.
- **Install:** copies them to `~/.hermes/hooks/hermes/` and never edits `~/.hermes/config.yaml`.
- **User steps:**
  - append a `hooks:` block keyed by `pre_tool_call` / `post_tool_call` with absolute paths (Hermes does not expand `~`)
  - approve a first-use consent prompt (`hermes hooks test ...`)
- **Blocking:** block is a JSON `{"decision":"block"}`, post hooks cannot block, malformed payload fails open.
- *Source:* `docs/HERMES-HOOKS.md`, `hooks/hermes/`

#### OpenClaw

- Same `hermes-hooks` module lists it as a target.
- *Source:* `manifests/install-modules.json`

#### Grok Build

- Hooks are materialized only if the installer is trusted and `consent.hooks === true`.
- `hooks/hooks.json` gets a `grok-hooks` content transform that:
  - maps matcher `Bash`/`PowerShell` to `run_terminal_command`
  - prefers `GROK_PLUGIN_ROOT`
  - pins the Node executable on Windows
- Native Grok discovery opts hooks out via empty plugin manifest fields.
- The compliance doc says Claude `userConfig` profiles are ignored in Grok and `ECC_HOOK_PROFILE` applies.
- *Source:* `scripts/lib/install-targets/grok-home.js`, `scripts/lib/install/content-transform.js` (`transformGrokHooks`), compliance doc

#### Qoder

- One reviewed SessionStart bootstrap using `${QODER_PLUGIN_ROOT}` and exec-form `args`, matcher `startup|resume|clear|compact|new`.
- Blocking tool hooks, async stop jobs and Claude matchers are explicitly out.
- *Source:* `hooks/qoder-hooks.json`, README Qoder section

#### Pi

- Adapter maps Pi `session_start` and `session_shutdown` to ECC `session:start` and session-end hooks.
- They run through `run-with-flags.js`, so profile controls work.
- Skills and commands alone do not include the hook adapter.
- *Source:* `.pi/README.md`, `.pi/extensions/index.ts`

#### DeepSeek Harness

- Uses DSH's built-in Claude Code hooks bridge.
- `scripts/dsh/generate-hooks-config.js`:
  - keeps events SessionStart, UserPromptSubmit, PreToolUse, PostToolUse, Stop, SubagentStart, SubagentStop
  - lower-cases tool names
  - skips PreCompact, PostToolUseFailure, SessionEnd
- Manual config, no installer target.
- *Source:* `scripts/dsh/`, `docs/DEEPSEEK-HARNESS-GUIDE.md`

#### Devin

- "Without the Claude Code hooks"
- *Source:* README Devin section

#### Zed, Qwen, Kimi, AtomCode, Mistral Vibe, JoyCode, ADAL, Continue

- No hooks installed.
- **Qwen:** compliance doc says "Claude hook runtime parity is not claimed or installed".
- **AtomCode:** installs skills only.
- **Continue:** `continue-project.js` comment says hooks are not written.
- **Kimi:** README line says ECC hooks are not configured.
- *Source:* compliance doc, install-target files

#### CodeBuddy

- Listed as a `hooks-runtime` target in the manifest.
- I did not read what the CodeBuddy installer does with it.
- *Source:* `manifests/install-modules.json`

## 5. What you must do for it to function as expected, per harness

### 5.1 Consent is a hard prerequisite everywhere

Any install whose profile or modules would materialize `hooks-runtime` requires an explicit decision.

- **No flag:** without `--enable-hooks` or `--no-hooks` the installer prints a capability disclosure and stops before writing anything (`README.md`; `resolveHookConsentFlags()` in `scripts/lib/install/hook-consent.js`).
- **Conflict:** `--no-hooks` combined with an explicit `--modules hooks-runtime` is an error.

The disclosed capability groups (`HOOK_CAPABILITY_GROUPS`) are:

1. Automatically format or modify project source files.
2. Rewrite requested commands and start, replace or terminate processes.
3. Send transcript-derived conversation text to an external LLM.
4. Probe MCP endpoints and launch, reconnect or terminate MCP processes.
5. Automatically deny or alter Edit, Write, Bash and configuration operations.
6. Persist session, observation, governance, notification and cost records.

> [!warning] Read these before saying yes
> Items 2, 3 and 4 are the ones most likely to surprise.

### 5.2 Per harness checklist

#### Claude Code (plugin) setup

- Install the plugin; do not also copy hooks into `settings.json`.
- Set `hooks_enabled` and `hook_profile` via plugin options or `ecc setup --mode claude-plugin`, or export `ECC_HOOK_PROFILE`.
- Restart the session after any hook change (no hot reload).
- Node.js must be on PATH (all hooks are `node`).

#### Claude Code (installer) setup

- Run `./install.sh --target claude --modules hooks-runtime --enable-hooks` (PowerShell: `install.ps1`).
- Use `--no-hooks` or `--profile ... --without baseline:hooks` for a no-hooks core.

#### Codex setup

1. `codex plugin marketplace add affaan-m/ECC`
2. `codex plugin add ecc@ecc`
3. Restart.
4. Open `/hooks`, review and trust the SessionStart definition.

What to expect:

- Re-prompting after upgrades, because trust is hash-bound.
- Do not expect any blocking hook. Rely on AGENTS.md text and the sandbox.
- Needs Codex that supports plugin hooks. README cites 0.146 for `plugin add`; the SessionStart projection is "verified against Codex 0.146".

#### Gemini CLI setup

- Nothing to configure for hooks; none exist.
- Use `--target gemini` for instructions, rules and skills only.

#### Antigravity setup

- **Global:** `./install.sh --target antigravity-home --profile core --enable-hooks`
- **Project:** `--target antigravity`
- Make sure the bridge directory is outside the workspace, because the static plugin refuses workspace-local runtimes.
- `ECC_HOOK_PROFILE=... ` at install time picks the written profile.
- `ECC_HOOKS_ENABLED=false` makes the bridge answer allow.
- Validate natively before relying on it.

#### Cursor setup

- Run `./install.sh --target cursor --profile ... --enable-hooks`.
- Then confirm hooks are enabled in Cursor's own settings (the repo does not document that UI step; not verified).
- Needs `node` on PATH and the project's `.cursor/scripts` and `.cursor/hooks` present together.

#### OpenCode setup

1. `npm install && npm run build:opencode`
2. `./install.sh --profile full --target opencode --enable-hooks`

- Without `.opencode/dist/index.js` hooks silently do not load.
- Restrict real enforcement with OpenCode's own `permission` config; the ECC hooks do not enforce.

#### Copilot setup

- Nothing for hooks.
- Use Copilot's `--allow-tool` and `--deny-tool`.

#### Hermes setup

1. `./install.sh --target hermes --modules hermes-hooks --enable-hooks`
2. Append the `hooks:` block to `~/.hermes/config.yaml` with absolute paths.
3. Restart and approve consent.
4. Check with `hermes hooks list` and `hermes hooks doctor`.

#### Grok setup

- Run `node scripts/grok-install.js` with hook consent.
- `grok plugin install` alone is "discovery only; not ECC consent" and leaves hooks off.

#### Qoder setup

- Run `qoder plugins install .` (or ZIP of repo root including `hooks/` and `scripts/`).
- Node 18+ on the non-interactive PATH.

#### DeepSeek Harness setup

1. Generate with `node scripts/dsh/generate-hooks-config.js --ecc-root /path/to/ECC --out ~/.dsh/ecc/hooks-dsh.json`.
2. Mount through a bare `insert:` entry in `cordis.patch.yml`.
3. The config embeds the checkout path, so regenerate after moving the repo.

### 5.3 Gotchas worth knowing

#### Root resolution can break

- Hook command strings are one-liners with embedded resolvers. Moving or renaming the plugin cache can break root resolution.
- The resolver searches several locations before giving up.
- `session-start-bootstrap.js` emits a warning and no stdout rather than failing the session.

#### Edit tools differ

- GateGuard matches `Edit|Write|MultiEdit|NotebookEdit`.
- Harnesses with different tool names only work because a bridge maps them (Antigravity, Grok, DSH).
- A tool name no map covers is simply unguarded.

#### GateGuard depends on the Claude transcript

- It reads the transcript to credit searches (`transcriptPathFor` in `scripts/lib/gateguard-turn-scan`).
- On harnesses without that transcript shape the gate can only be reached through the Antigravity bridge.
- That bridge passes no transcript path as far as I could see (not verified end to end).

#### What `minimal` turns off

- `ECC_HOOK_PROFILE=minimal` disables observation, GateGuard, config-protection and most reminders.
- It keeps block-no-verify, Hookify, session-end persistence, capsule recorder, metrics bridge.

#### Smaller gotchas

- **Context gate** enforcement needs auto-compact off or raised (see [[#Context gate|section 3]]).
- **Windows native:** shell-backed pieces (`observe.sh`) need Git Bash or WSL. README lists open native-Windows defects for continuous learning (#2489, #2626).
- **Hookify rules in a tracked file** are ignored by default (trust model), which surprises teams that commit rules.
- **Hook edits** are not hot-reloaded on Claude Code.

## 6. Portability summary

| Harness | Works | Degraded | Absent |
|---|---|---|---|
| Claude Code | Full graph: 8 events, 31 commands, profiles, GateGuard, config-protection, Stop automation, memory, observation, capsules | Windows native shell-backed features | none |
| Codex | SessionStart context bootstrap after `/hooks` trust | Profiles, trust is hash-bound, Codex support level depends on version | All blocking hooks, Stop/PostToolUse/PreToolUse automation, observation, GateGuard |
| Gemini CLI | none | none | All hooks (instruction-only target) |
| Antigravity | PreToolUse config-protection (static plugin); bash dispatcher, GateGuard, config-protection, doc warning, edit accumulator, Stop format/console-log (installer config) | Event model reduced to PreToolUse/PostToolUse/Stop; whole adapter flagged experimental, native acceptance unverified | Memory, observation, Hookify, context gate, MCP health, session capsules |
| Cursor | Shell guards (block-no-verify, dev-server block), Tab sensitive-file block, session start/end, stop quality batch, MCP audit | Advisory-only secret and sensitive-read warnings; hook execution depends on Cursor honoring its event semantics | GateGuard, config-protection, Hookify, context gate, capsules, PowerShell and async semantics |
| OpenCode | Advisory reminders, session context, compaction context, notifications, formatting (strict) | Reimplemented in TypeScript, drift risk vs scripts; permission auto-approve instead of ECC policy | Canonical Bash guards, GateGuard, config-protection, block-no-verify enforcement |
| Copilot (CLI and Chat) | none | none | All hooks |
| Hermes | config-protection (block), console.log warning | Manual registration, two hooks only | Everything else |
| Grok | Full graph if hook consent granted, with matcher mapping | `userConfig` profiles ignored; native discovery leaves hooks off | Without consent: all |
| Qoder | SessionStart bootstrap | single hook | Blocking and async hooks |
| Pi | Session start and end | adapter is lifecycle-only | Tool-level hooks |
| DeepSeek Harness | 23 commands on 5 of 7 bridged events (per compliance doc) | Manual generated config | PreCompact, PostToolUseFailure, SessionEnd |
| Zed, Qwen, Kimi, AtomCode, Devin, Continue, others | none | none | All hooks |

## 7. Not verified and open questions

### 7.1 Limits of this review

- **Nothing was executed.** Test names and README claims (for example "tests exercise the Stop response") were read, not run.
- **Unverified upstream too.** The README itself notes this for a live Claude repair loop for `ECC_STOP_BUILD_FIX`, and for Antigravity authenticated native tool and Stop execution.
- **Not every file was read.** I did not read every one of the roughly 70 files in `scripts/hooks/`, nor the `scripts/lib/gateguard-*.js` modules in depth.
- **GateGuard descriptions** come from the main hook file's header and `docs/gateguard/*`.

### 7.2 Hook behavior

- **Bash log redaction:** whether `post-bash-command-log.js` redacts secrets before writing (grep matched "redact" but I did not read the logic). Governance capture detects but does not redact.
- **Dev-server blocker:** whether Claude's dispatcher still ships one. The README and code appear to have diverged:
  - `hooks/README.md` lists one with exit 2
  - `PRE_BASH_HOOKS` contains `auto-tmux-dev` instead
  - Cursor still calls `pre-bash-dev-server-block.js`
- **Memory persistence file:** whether `hooks/memory-persistence/hooks.json` is consumed by any loader or is documentation only (the README calls it a "stable, human-readable lifecycle definition surface").
- **The `insaits-security-*` hooks:** present in `scripts/hooks/` but not wired into `hooks/hooks.json`; their activation path was not traced.

### 7.3 Harness questions

- **Cursor:**
  - How hooks are enabled in the Cursor product (settings or version gating).
  - Whether Cursor runs only the first hook per event as the in-repo comment states. The statement is from an ECC code comment, not Cursor docs.
  - Which Cursor build is required is not stated.
- **Codex:** the exact Codex hook event set and protocol beyond SessionStart. The repo only ships SessionStart and says others fail Codex's protocol; I did not find the Codex-side specification in the repo.
- **Gemini CLI:** whether Gemini CLI has any native hook mechanism. The repo does not use one; I did not derive anything about it.
- **CodeBuddy:** what its installer does with `hooks-runtime`.
- **Hermes and OpenClaw:** hook semantics beyond what `docs/HERMES-HOOKS.md` states.

### 7.4 Numeric drift

- `docs/HERMES-HOOKS.md` and the compliance doc quote "24 commands" and DSH "23 commands".
- The current `hooks.json` has 31.
- The counts in this review were computed directly from the JSON.

## Related notes

- [[ecc-agents-review]]
- [[ecc-commands-review]]
- [[ecc-contexts-review]]
- [[ecc-rules-review]]
- [[ecc-scripts-review]]
- [[ecc-skills-review]]
- [[ecc-overview]] and [[ecc-install-guide]] (older, v1.10.0)

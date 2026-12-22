---
title: "Everything Claude Code (ECC): Repository Overview"
description: Overview of the ECC repository at v1.10.0, module by module
aliases:
  - ECC overview
  - Everything Claude Code
created: 2026-04-23
type: overview
source: https://github.com/affaan-m/ECC
source_version: 1.10.0
tags:
  - ecc
  - claude-code
  - agents
  - skills
  - harness
---

# Everything Claude Code (ECC): Repository Overview

> [!info] Version 1.10.0
> A production-ready Claude Code plugin providing agents, skills, commands, rules, hooks, and scripts for AI-assisted software development.

> [!warning] Older snapshot
> The counts below are for v1.10.0. The newer review notes, read at commit 2cf567c (2026-12-21), replace them where they differ.

> [!abstract]- Jump to a module
> | Module | In this note | Newer review |
> |---|---|---|
> | Agents | [[#1. Agents (48 agents)\|1]] | [[ecc-agents-review]] |
> | Skills | [[#2. Skills (183 skills)\|2]] | [[ecc-skills-review]] |
> | Commands | [[#3. Commands (79 slash commands)\|3]] | [[ecc-commands-review]] |
> | Rules | [[#4. Rules (89 files)\|4]] | [[ecc-rules-review]] |
> | Hooks | [[#5. Hooks (~20 active hooks)\|5]] | [[ecc-hooks-review]] |
> | Scripts | [[#6. Scripts (136+ files)\|6]] | [[ecc-scripts-review]] |
> | Tests | [[#7. Tests (127 test files)\|7]] | |
> | Contexts | [[#8. Contexts (3 files)\|8]] | [[ecc-contexts-review]] |
> | Assets | [[#9. Assets (37 files)\|9]] | |
>
> Reference: [[#Key Configuration Files]], [[#Key Documentation]].

## Mental Model

### What ECC provides

ECC is a complete **agent harness system** layered on top of Claude Code. It provides:

- Specialized **agents** for delegation
- Reusable **skills** for domain knowledge
- User-facing **commands** (slash commands) to trigger workflows
- Always-follow **rules** by language
- Event-driven **hooks** for automated quality gates
- Cross-platform **scripts** powering the runtime engine

### Core philosophy

1. Agent-first delegation
2. Plan before code
3. Test-driven (80%+ coverage)
4. Security-first
5. Hooks enforce quality automatically

## IDE Support

First-class integrations:

| Tool | Folder |
|---|---|
| Claude Code | `.claude/` |
| Cursor | `.cursor/` |
| CodeX | `.codex/` |
| OpenCode | `.opencode/` |
| Gemini | `.gemini/` |
| Trae | `.trae/` |
| Kiro | `.kiro/` |
| CodeBuddy | `.codebuddy/` |

## Module Breakdown

### 1. Agents (48 agents)

- **What they are:** specialized subagents that handle domain-specific tasks via delegation.
- **Format:** each is a markdown file with YAML frontmatter (name, description, tools, model).

#### Workflow and operations agents

- **Core workflow:** `planner`, `code-reviewer`, `tdd-guide`, `architect`, `doc-updater`
- **Autonomous ops:** `loop-operator`, `harness-optimizer`

#### Build agents

- `build-error-resolver`
- **Per language or framework:** `cpp-build-resolver`, `go-build-resolver`, `kotlin-build-resolver`, `java-build-resolver`, `rust-build-resolver`, `pytorch-build-resolver`

#### Review and quality agents

- **Language reviewers:** `typescript-reviewer`, `python-reviewer`, `go-reviewer`, `rust-reviewer`, `java-reviewer`, `kotlin-reviewer`, `cpp-reviewer`, `csharp-reviewer`
- **Code quality:** `code-explorer`, `code-simplifier`, `comment-analyzer`, `refactor-cleaner`, `silent-failure-hunter`
- **Security:** `security-reviewer`
- **Database:** `database-reviewer`
- **Testing:** `e2e-runner`

#### Specialized agents

- `seo-specialist`

### 2. Skills (183 skills)

- **What they are:** reusable domain knowledge and workflow patterns.
- **Format:** each lives in `skills/<name>/SKILL.md` with YAML frontmatter.

The lists below are examples.

#### Workflow and architecture skills

- **Dev workflows:** `tdd-workflow`, `verification-loop`, `e2e-testing`, `ai-regression-testing`, `continuous-agent-loop`
- **Architecture:** `api-design`, `api-connector-builder`, `architecture-decision-records`, `blueprint`, `mcp-server-patterns`
- **Agentic/AI-first:** `agentic-engineering`, `ai-first-engineering`, `autonomous-loops`, `claude-api`, `continuous-learning-v2`, `council`

#### Language skills

- **TypeScript/JS:** `nestjs-patterns`, `frontend-patterns`, `backend-patterns`, `apollo-client-patterns`
- **Python:** `python-patterns`, `django-patterns`, `django-security`, `django-tdd`
- **Go:** `golang-patterns`, `golang-testing`
- **Rust:** `rust-patterns`, `rust-testing`
- **Java:** `java-coding-standards`, `jpa-patterns`, `springboot-patterns`, `springboot-security`, `springboot-tdd`
- **Kotlin:** `kotlin-patterns`, `kotlin-ktor-patterns`, `kotlin-coroutines-flows`, `kotlin-exposed-patterns`
- **PHP:** `laravel-patterns`, `laravel-security`, `laravel-tdd`
- **Swift:** `swift-actor-persistence`, `swiftui-patterns`, `swift-concurrency-6-2`

#### Domain skills

- **Healthcare:** `healthcare-phi-compliance`, `hipaa-compliance`
- **Finance:** `finance-billing-ops`, `customer-billing-ops`
- **Operations:** `google-workspace-ops`, `project-flow-ops`, `automated-audit-ops`, `terminal-ops`, `knowledge-ops`

#### Content and integration skills

- **Content/Publishing:** `article-writing`, `content-engine`, `market-research`, `brand-voice`, `social-graph-ranker`, `manim-video`, `remotion-video-creation`
- **Integrations:** `github-ops`, `jira-integration`, `exa-search`, `fal-ai-media`, `videodb`

### 3. Commands (79 slash commands)

User-facing `/command` shortcuts that orchestrate agents and skills into workflows.

#### General commands

- **Core workflow:** `/plan`, `/tdd`, `/code-review`, `/build-fix`, `/verify`, `/quality-gate`
- **Advanced:** `/harness-audit`, `/loop-start`, `/loop-status`, `/evolve`, `/gan-build`
- **Utility:** `/checkpoint`, `/devfleet`, `/docs`, `/eval`, `/feature-dev`, `/aside`, `/agent-sort`

#### Testing and language commands

- **Testing:** `/e2e`, `/test-coverage`, `/go-test`, `/kotlin-test`, `/rust-test`, `/cpp-test`
- **Language review:** `/python-review`, `/go-review`, `/typescript-review`, `/rust-review`, `/java-review`, `/kotlin-review`, `/cpp-review`
- **Language build:** `/cpp-build`, `/go-build`, `/kotlin-build`, `/java-build`, `/rust-build`, `/flutter-build`

### 4. Rules (89 files)

Always-follow guidelines organized by language. Common rules apply universally; language-specific rules extend them.

#### Common rules

These live in `rules/common/` and are universal.

- **`security.md`**
  - No hardcoded secrets
  - Input validation
  - SQL injection / XSS / CSRF prevention
- **`testing.md`**
  - 80% minimum coverage
  - Unit + integration + E2E required
  - TDD mandatory
- **`coding-style.md`**
  - Immutability (critical)
  - Files <800 lines
  - Functions <50 lines
  - No deep nesting
- **`git-workflow.md`**
  - Conventional commits
  - Small focused PRs
- **`development-workflow.md`**
  - Plan before code
  - Delegate to agents
  - Validate at boundaries
- **Also included:** `agents.md`, `hooks.md`, `patterns.md`, `performance.md`, `code-review.md`

#### Language-specific rule sets

`typescript`, `python`, `golang`, `java`, `kotlin`, `rust`, `cpp`, `csharp`, `dart`, `swift`, `php`, `perl`, `web`, `zh` (Chinese)

### 5. Hooks (~20 active hooks)

Event-driven automations that fire before/after tool executions. Enforces quality gates without user intervention.

#### PreToolUse hooks

| Hook | Purpose |
|---|---|
| dev-server blocker | Prevents `npm run dev` outside tmux |
| pre-commit quality check | Lints staged files, validates commit messages |
| secret detection | Blocks accidental secret commits |
| config protection | Blocks modifications to linter/formatter configs |
| governance capture | Tracks policy violations |
| MCP health check | Validates MCP server connectivity |
| pre-bash dispatcher | Consolidated quality/tmux/push/GateGuard checks |

#### PostToolUse hooks

| Hook | Purpose |
|---|---|
| prettier format | Auto-formats JS/TS files after edits |
| TypeScript check | Runs `tsc --noEmit` after edits |
| build analysis | Background build error analysis |
| PR logger | Logs PR creation and review command |
| console.log warning | Warns about debug statements left in code |
| design quality check | Warns about generic/template UI drift |

#### Lifecycle hooks

| Hook | Purpose |
|---|---|
| SessionStart / SessionEnd | Session boundary tracking |
| Stop | End-of-response processing |
| PreCompact | Before context compaction |

### 6. Scripts (136+ files)

Cross-platform Node.js utilities powering installation, orchestration, validation, and hook runtime. The key scripts are below.

#### Install and maintenance scripts

- **Install/Setup:** `install.sh`, `install.ps1`, `install-plan.js`, `install-apply.js`, `setup-package-manager.js`
- **Validation:** `catalog.js`, `harness-audit.js`, `doctor.js`, `repair.js`, `uninstall.js`
- **CLI entry:** `ecc.js`, `status.js`, `list-installed.js`, `skills-health.js`

#### Runtime scripts

- **Orchestration:** `orchestrate-worktrees.js`, `sessions-cli.js`, `tmux-worktree-orchestrator.js`, `orchestration-status.js`
- **Hook runtime:** `pre-bash-dispatcher.js`, `doc-file-warning.js`, `governance-capture.js`, `mcp-health-check.js`
- **Shared libs:** `lib/utils.js`, `lib/package-manager.js`, `lib/project-detect.js`, `lib/session-manager.js`

#### CI validators

`validate-agents.js`, `validate-commands.js`, `validate-rules.js`, `validate-skills.js`, `validate-hooks.js`

### 7. Tests (127 test files)

- **Languages:** multi-language test suite (Node.js + Python).
- **Runner:** Node's native `assert` module with a custom `test(name, fn)` runner.

#### Test directories

| Directory | Count | What's tested |
|---|---|---|
| `tests/lib/` | 27 | Agent compression, install workflows, session management, package manager, orchestration, skill operations |
| `tests/hooks/` | 25 | Hook behavior: bash dispatcher, config protection, quality gate, session tracking, dev server blocking, governance capture |
| `tests/scripts/` | 30 | install-plan/apply, repair, doctor, uninstall, skill-create-output, harness-audit, catalog, session-inspect |
| `tests/ci/` | 3 | CI validators, GitHub Actions security (workflow_run event), agent YAML schema |
| `tests/integration/` | 1 | End-to-end hook integration |
| `tests/docs/` | 2 | continuous-learning-v2 docs schema, install identifiers |
| **Root Python tests** | 4 | LLM message construction, tool execution (ToolRegistry/ToolExecutor), resolution logic, type definitions |

#### Testing patterns

- Subprocess validation via `spawnSync`/`execFileSync`
- Temp directory isolation
- JSON schema validation
- Path traversal prevention
- Exit code verification

### 8. Contexts (3 files)

Mode-specific behavioral guides that shape Claude's operating mode.

#### Active Development mode

*File:* `contexts/dev.md`

- Code first, explain after
- Run tests after changes
- Atomic commits

#### Exploration mode

*File:* `contexts/research.md`

- **Sequence:** read wide → clarify → hypothesize → verify → summarize
- No code until understood

#### Code Review mode

*File:* `contexts/review.md`

- **Severity-first:** critical → high → medium → low
- **Covers:** logic, security, performance, coverage

### 9. Assets (37 files)

Visual and media resources for documentation and marketing.

#### Short-form images

`assets/images/shortform/`: 14 files of social/short-form content.

- Feature demos (command chaining, PostToolUse hooks, tmux `.mp4`)
- IDE integrations (Zed, VS Code)
- Hackathon announcement

#### Long-form images

`assets/images/longform/`: 10 files of long-form doc graphics.

- Session storage
- Model selection
- Pricing table
- mgrep benchmark
- Parallel execution
- 25k stars milestone

#### Security images

`assets/images/security/`: 10 files of security guide visuals.

- Attack vectors/chain
- Sandboxing concepts
- Sanitization flows
- Observability architecture

#### Guides and root files

- `assets/images/guides/`: 2 files, quick reference cards (shorthand guide, longform guide)
- **Root:** `hero.png` (main banner), `ecc-logo.png`

## Key Configuration Files

| File | Purpose |
|---|---|
| `CLAUDE.md` | Claude Code project guidance |
| `AGENTS.md` | Agent instructions and orchestration guide |
| `package.json` | NPM package metadata (v1.10.0, ecc-universal) |
| `.mcp.json` | MCP server configurations |
| `eslint.config.js` | ESLint flat config |
| `.prettierrc` | Prettier formatter config |
| `commitlint.config.js` | Conventional commit validation |
| `schemas/` | JSON schema definitions |
| `manifests/` | Installation manifests per IDE target |
| `mcp-configs/` | MCP server configuration templates |

## Key Documentation

| File | Description |
|---|---|
| `README.md` (68 KB) | Main docs with language translations |
| `the-shortform-guide.md` | Quick setup and philosophy |
| `the-longform-guide.md` | Token optimization, memory, evals |
| `the-security-guide.md` | Attack vectors and sandboxing |
| `COMMANDS-QUICK-REF.md` | Command reference |
| `CONTRIBUTING.md` | Contribution guidelines |
| `TROUBLESHOOTING.md` | Common issues and fixes |
| `CHANGELOG.md` | Version history |

## Related notes

- [[ecc-install-guide]] (also v1.10.0)
- [[ecc-agents-review]]
- [[ecc-commands-review]]
- [[ecc-contexts-review]]
- [[ecc-hooks-review]]
- [[ecc-rules-review]]
- [[ecc-scripts-review]]
- [[ecc-skills-review]]

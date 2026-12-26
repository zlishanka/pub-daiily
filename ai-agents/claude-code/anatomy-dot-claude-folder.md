---
title: "Anatomy of the .claude Folder"
description: What each file in a project's .claude folder does, when it loads, and whether to commit it, checked against the current Claude Code docs
aliases:
  - .claude folder
  - Anatomy of the .claude folder
created: 2026-03-22
updated: 2026-12-25
type: reference
tags:
  - claude-code
  - configuration
  - skills
  - subagents
  - claude
---

# Anatomy of the `.claude/` Folder

> [!abstract] In short
> - `.claude/` is the control center of a Claude Code project: settings, rules, skills, and subagents live there.
> - Commit most of it so the team shares one setup. Keep `settings.local.json` and `CLAUDE.local.md` out of git.
> - `CLAUDE.md`, rules, and skills are **guidance**. Permissions and hooks in `settings.json` are **enforced**.

> [!info] Sources
> I checked the original notes against Anthropic's docs on 2026-12-25, cited [1] to [9]. Section 10 lists what I corrected. Text in quotation marks is copied from the cited page.

![[anatomy-dot-claude-folder.jpg|600]]

> [!warning] The picture is slightly out of date
> - Commands now run as `/deploy`, not `/project:deploy` [3].
> - It leaves out newer items such as `.mcp.json`, `output-styles/`, and `workflows/`.

## 1. The folder at a glance

```text
your-project/
├── CLAUDE.md                    # Team instructions
├── CLAUDE.local.md              # Your own notes (gitignored)
├── .mcp.json                    # Team MCP servers
└── .claude/
    ├── settings.json            # Permissions, hooks, env vars
    ├── settings.local.json      # Your own overrides (gitignored)
    ├── rules/                   # Instructions split by topic
    │   ├── code-style.md
    │   ├── testing.md
    │   └── api-conventions.md
    ├── skills/                  # Reusable workflows
    │   ├── security-review/SKILL.md
    │   └── deploy/SKILL.md      → /deploy
    ├── commands/                # Older single-file commands
    │   └── fix-issue.md         → /fix-issue
    ├── agents/                  # Subagents
    │   ├── code-reviewer.md
    │   └── security-auditor.md
    ├── output-styles/           # How Claude responds
    ├── workflows/               # Scripts that run many subagents
    └── agent-memory/            # Notes saved by subagents
```

### What loads when

| Item | Commit? | When it loads [1] |
|---|---|---|
| `CLAUDE.md` | Yes | Session start |
| `CLAUDE.local.md` | No | Session start |
| `.mcp.json` | Yes | Session start, after you approve its servers |
| `settings.json` | Yes | Session start; most edits apply right away |
| `settings.local.json` | No | Same as `settings.json` |
| `rules/*.md` | Yes | Session start, or on demand if the rule has `paths:` |
| `skills/<name>/SKILL.md` | Yes | Description at start, full text when used |
| `commands/*.md` | Yes | When used |
| `agents/*.md` | Yes | When the subagent is started |
| `output-styles/*.md` | Yes | Startup |
| `workflows/*.js` | Yes | Startup, if workflows are on |
| `agent-memory/<name>/` | Yes | When that subagent runs |

### Project or global

- `.claude/` in a project applies to that project.
- `~/.claude/` in your home folder applies to all your projects on this machine [1].
- `~/.claude.json` is a separate file. It holds app state and your personal MCP servers [1].

## 2. `CLAUDE.md` and `CLAUDE.local.md`

| File | Commit? | Purpose |
|---|---|---|
| `CLAUDE.md` | Yes | Team instructions: build commands, architecture, coding standards |
| `CLAUDE.local.md` | No | Your own notes for this project |
| `~/.claude/CLAUDE.md` | Not in a repo | Your preferences for all projects |

### Load order

Files load from broadest to most specific [2]:

1. Managed policy, set by your organization
2. `~/.claude/CLAUDE.md`
3. Project `CLAUDE.md` or `.claude/CLAUDE.md`
4. `CLAUDE.local.md` in the project root

> [!note] This is an order, not a ranking
> The files are joined together, and none overrides another. If two of them conflict, "Claude may pick one arbitrarily" [2], so keep them consistent.

### What goes in `CLAUDE.md`

- Keep it **under 200 lines** [2].
- Be concrete. Write "use 2-space indentation with Prettier", not "format code nicely".

```markdown
# MyApp Project

## Build & Test
- Dev server: `npm start` (http://localhost:3000)
- Tests: `npm test`
- Build: `npm run build`

## Architecture
- Frontend: React + TypeScript in `src/components/`
- Backend: Node/Express in `src/api/`
- Database: PostgreSQL with migrations in `db/migrations/`

## Coding Standards
- TypeScript strict mode
- PascalCase for components, camelCase for utilities
- 2-space indentation, Prettier formatting enforced

## Deployment
- Always run `npm test` before committing
- Merge to main triggers CI/CD pipeline

## Import additional detail
@docs/git-instructions.md
```

> [!tip] Imports tidy the file but don't save context
> A file imported with `@path/to/file` loads together with `CLAUDE.md`. To save context, use a rule with `paths:` instead [2].

## 3. `settings.json` and `settings.local.json`

| File | Scope | Commit? | Use for |
|---|---|---|---|
| `.claude/settings.json` | Project | Yes | Team permissions, hooks, env vars |
| `.claude/settings.local.json` | Project | No | Your own overrides on this machine |
| `~/.claude/settings.json` | All projects | No | Your personal defaults |

### Which one wins

Highest first [4]:

| Rank | Source |
|---|---|
| 1 | Managed settings from your organization |
| 2 | Command line (`--settings`), for one session |
| 3 | `.claude/settings.local.json` |
| 4 | `.claude/settings.json` |
| 5 | `~/.claude/settings.json` |

- For a single value such as `model`, the highest source wins.
- Most lists, such as `permissions.allow`, are combined from all files [4].

### Example `settings.json`

```json
{
  "permissions": {
    "allow": ["Bash(npm *)", "Bash(git status *)", "Bash(git diff *)", "Read", "Edit"],
    "deny": ["Bash(rm -rf *)"]
  },
  "env": {
    "NODE_ENV": "development"
  },
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\""
      }]
    }]
  }
}
```

- **Hook input:** a command hook gets JSON on stdin, so it needs `jq` to read the file path [6].
- **Rule order:** deny is checked first, then ask, then allow [5].
- **Broad rules:** `Bash(git *)` allows every git command, including `git push`. List the ones you want instead.

> [!warning] A deny rule is not a security boundary
> `Bash(rm *)` stops `rm -rf build/` but not `/bin/rm -rf build/` [5]. To limit file and network access whatever the command says, use sandboxing. To check each command with your own logic, use a `PreToolUse` hook [5].

## 4. `rules/`: instructions by topic

Rules split a large `CLAUDE.md` into focused files:

- **Without `paths:`** the rule loads at session start, like `CLAUDE.md`.
- **With `paths:`** it loads only when Claude reads, writes, or edits a matching file [2].

```text
.claude/rules/
├── code-style.md        # Always loaded (no paths field)
├── testing.md           # Loads with test files
├── api-conventions.md   # Loads with API files
└── security.md          # Loads with auth and API files
```

### Example: `rules/testing.md`

```markdown
---
paths:
  - "src/**/*.test.ts"
  - "tests/**/*.ts"
---

# Testing Standards

- Use Jest for unit tests
- Descriptive names: `should validate email format correctly`
- Mock external services with Jest mocks
- Minimum 80% coverage
- Each test file under 50 lines
```

### Example: `rules/api-conventions.md`

```markdown
---
paths:
  - "src/api/**/*.ts"
  - "src/handlers/**/*.ts"
---

# API Design Rules

- Validate all user input at the handler level
- Use standard error response format: `{ error: string, code: string }`
- Include OpenAPI documentation comments on every endpoint
- Return consistent JSON structure with `data` and `meta` fields
```

## 5. `skills/`: reusable workflows

A skill is a folder with a `SKILL.md` file. You run it with `/skill-name`, or Claude picks it when the task matches its description [3].

```text
.claude/skills/
├── security-review/
│   ├── SKILL.md        # Required
│   └── examples/       # Optional
└── deploy/
    ├── SKILL.md
    └── scripts/
        └── validate.sh
```

### Main frontmatter fields

All fields are optional, but `description` is recommended [3].

| Field | Purpose |
|---|---|
| `name` | Command name; defaults to the folder name |
| `description` | What the skill does and when to use it |
| `when_to_use` | Extra trigger phrases |
| `allowed-tools` | Tools Claude may use **without asking** |
| `disallowed-tools` | Tools blocked while the skill is active |
| `disable-model-invocation` | `true`: Claude can't start it on its own |
| `user-invocable` | `false`: only Claude can use it |
| `context: fork` | Run in a separate subagent |
| `agent` | Which subagent type to use with `context: fork` |
| `model`, `effort` | Override the model or effort level |
| `paths` | Offer the skill only for matching files |
| `argument-hint` | Hint shown while you type |

> [!warning] `allowed-tools` grants permission; it doesn't restrict
> Claude can still use tools that aren't listed, under your normal permissions. To block tools, use `disallowed-tools`. Check this field in any repository you didn't write, because a skill can give itself broad access [3].

### Arguments

| Placeholder | Meaning [3] |
|---|---|
| `$ARGUMENTS` | Everything you typed after the command |
| `$0`, `$1` | First and second argument (counting starts at 0) |

### Example: `skills/security-review/SKILL.md`

```yaml
---
name: security-review
description: Perform a security audit on code changes. Use proactively after auth or API changes.
allowed-tools: Read, Grep, Glob
context: fork
---

# Security Review

Analyze the provided files for security vulnerabilities:

1. Check for SQL injection risks (raw queries, string interpolation)
2. Check for XSS vulnerabilities in user-rendered output
3. Verify input validation on all user-supplied data
4. Confirm secrets are not logged or exposed
5. Review authentication and authorization logic

Files to review: $ARGUMENTS
```

- **Separate context:** with `context: fork` the skill can't see your conversation, so its instructions must be complete [3].
- **Name clash:** Claude Code has its own `/security-review` [7]. In a local terminal, your skill can replace it [3]. Pick another name if you want both.

### Example: `skills/deploy/SKILL.md`

```yaml
---
name: deploy
description: Deploy the application to the specified environment
disable-model-invocation: true
allowed-tools: Bash(npm *) Bash(git *) Bash(aws *)
argument-hint: [environment]
---

# Deployment Workflow

Deploying to: $ARGUMENTS

1. Run tests: `npm test`
2. Build: `npm run build`
3. Deploy: `aws s3 sync dist/ s3://mybucket-$0/`
4. Validate deployment is live
```

**Run it with** `/deploy production` or `/deploy staging`.

## 6. `commands/`: the older format

Each `.md` file here becomes a slash command. It still works, but the docs recommend skills for new work [3].

| File | Command [3] |
|---|---|
| `commands/fix-issue.md` | `/fix-issue` |
| `commands/deploy.md` | `/deploy` |
| `commands/frontend/component.md` | `/frontend:component` |

- If a skill and a command share a name, the skill runs [3].
- `/review` is already built in, as another name for `/code-review` [7].
- Commands accept the skill frontmatter fields except `name` and `paths` [3].

### Example: `commands/test-coverage.md`

````markdown
---
description: Run tests and show coverage report
---

Run the test suite with coverage:

```bash
npm test -- --coverage
```

Analyze uncovered high-risk areas and suggest improvements.
````

## 7. `agents/`: subagents

A subagent is a specialist that Claude hands work to. It has its own context window, instructions, tools, and model [8].

### Main frontmatter fields

Only `name` and `description` are required [8].

| Field | Purpose |
|---|---|
| `name` | Unique identifier |
| `description` | When Claude should delegate to it |
| `tools` | The only tools it may use; leave out to inherit all |
| `disallowedTools` | Tools to remove |
| `model` | `sonnet`, `opus`, `haiku`, `fable`, a full model ID, or `inherit` |
| `permissionMode` | `default`, `acceptEdits`, `auto`, `dontAsk`, `bypassPermissions`, or `plan` |
| `memory` | Saved notes: `user`, `project`, or `local` |
| `skills` | Skills loaded in full at the start |
| `mcpServers` | Extra MCP servers for this subagent |
| `isolation` | `worktree`: work in a separate copy of the repo |

> [!warning] `memory` adds write access
> Turning on `memory` gives the subagent Read, Write, and Edit, and "they work outside the memory directory too" [8]. Leave it off for reviewers that should only read.

### Example: `agents/code-reviewer.md`

```yaml
---
name: code-reviewer
description: Expert code review specialist. Use proactively after code changes to check quality, security, and best practices.
tools: Read, Grep, Glob, Bash
model: sonnet
---

You are a senior code reviewer. When invoked:

1. Run `git diff` to see recent changes
2. Review modified files for:
   - Code clarity and naming
   - Security vulnerabilities
   - Performance issues
   - Missing test coverage
   - Duplicated logic

3. Organize feedback by priority:
   - **Critical**: must fix before merging
   - **Warning**: should fix
   - **Suggestion**: consider improving

Include specific code examples and recommended fixes.
```

It has no Write or Edit tool, but Bash can still change files. Your permission rules apply to those commands.

### Example: `agents/security-auditor.md`

```yaml
---
name: security-auditor
description: Security specialist for auditing auth flows, API endpoints, and data handling
tools: Read, Grep, Glob
model: opus
---

You are a security auditor. Focus exclusively on:

- Authentication and authorization flows
- Input validation and sanitization
- Secrets and credentials management
- SQL injection and XSS vectors
- OWASP Top 10 vulnerabilities

Provide a structured report with severity ratings (Critical / High / Medium / Low).
```

## 8. Newer items

| Item | What it does [1] |
|---|---|
| `.mcp.json` (project root) | MCP servers for the whole team. See [[claude-mcp-server-guide\|MCP server guide]] |
| `.worktreeinclude` (project root) | Lists gitignored files, such as `.env`, to copy into new worktrees |
| `.claude/output-styles/` | Instruction sets that change how Claude works and responds |
| `.claude/workflows/` | Saved scripts that coordinate many subagents, run as `/<name>` |
| `.claude/agent-memory/` | Notes from subagents that use `memory: project` |
| `AGENTS.md` | Read in place of `CLAUDE.md` when the project has none |

To share a whole setup across projects, package it as a **plugin** [9].

## 9. What goes where

| You want to... | Put it in... |
|---|---|
| Share team coding standards | `CLAUDE.md` |
| Keep personal notes on a project | `CLAUDE.local.md` |
| Add rules for one topic or file type | `.claude/rules/*.md` |
| Allow `npm` commands for the team | `.claude/settings.json` |
| Allow a tool only for yourself | `.claude/settings.local.json` |
| Block an action, whatever Claude decides | A hook or deny rule in `settings.json` |
| Create a reusable `/deploy` command | `.claude/skills/deploy/SKILL.md` |
| Define a code reviewer | `.claude/agents/code-reviewer.md` |
| Share an MCP server with the team | `.mcp.json` |
| Set your defaults for all projects | `~/.claude/settings.json` |

**To check what loaded**, run `/context all` for memory files, `/status` for settings, or `/doctor` for problems.

## 10. What I corrected

| Original note | Current docs |
|---|---|
| Commands run as `/project:review` | They run as `/review`, with no prefix [3] |
| `settings.json` ranks above `settings.local.json` | The local file ranks higher [4] |
| `CLAUDE.md` files ranked from highest to lowest priority | They are joined, broadest first; none overrides [2] |
| `.claude/CLAUDE.local.md` | It belongs in the project root [2] |
| `settings.json` holds MCP servers | Project servers go in `.mcp.json` [1] |
| Prettier hook used `$FILE` | Hooks get JSON on stdin; I used the docs' `jq` version [6] |
| `@` imports keep `CLAUDE.md` from getting bloated | They still load, so no context is saved [2] |
| `allowed-tools`: "Tools this skill can use" | Tools it can use without asking [3] |
| `Bash(npm *, git *, aws *)` | One rule per command, as in the docs' examples [3] |
| `name` field in a command file | Commands don't support it [3] |
| Subagents labelled beta | The docs show no beta label [8] |

I also changed three examples:

- Narrowed `Bash(git *)` in the settings example.
- Removed `memory: project` from the code reviewer, because it blocked Write and Edit at the same time.
- Removed `disallowedTools` from both subagents, because their `tools` lists already leave those tools out.

## References

Anthropic documentation, read 2026-12-25:

1. [Explore the .claude directory](https://code.claude.com/docs/en/claude-directory)
2. [How Claude remembers your project](https://code.claude.com/docs/en/memory)
3. [Extend Claude with skills](https://code.claude.com/docs/en/skills)
4. [Settings files and precedence](https://code.claude.com/docs/en/settings)
5. [Permissions](https://code.claude.com/docs/en/permissions)
6. [Hooks guide: auto-format code after edits](https://code.claude.com/docs/en/hooks-guide#auto-format-code-after-edits)
7. [Commands](https://code.claude.com/docs/en/commands)
8. [Create custom subagents](https://code.claude.com/docs/en/sub-agents)
9. [Plugins](https://code.claude.com/docs/en/plugins)

## Related notes

- [[Claude.Code.Memory.Architecture.Explained.md|Claude Code memory explained]]
- [[claude-mcp-server-guide|Claude Code MCP server guide]]
- [[claude.code.workflow.cheatsheet.md|Claude Code workflow cheatsheet]]
- [[claude.code.hidden.commands.md|Claude Code hidden commands]]
- [[ecc-overview|Everything Claude Code overview]]

---
title: "Claude Skills vs MCP"
description: What Agent Skills are, how Claude loads them, and when to use a skill, an MCP server, or both
aliases:
  - Claude Skills vs MCP
  - Agent Skills basics
created: 2026-01-10
updated: 2026-12-25
type: concept
tags:
  - claude
  - claude-skills
  - mcp
  - context-window
---

# Claude Skills vs MCP

> [!abstract] In short
> - **A skill** is a folder of instructions. It teaches Claude *how* to do a task.
> - **An MCP server** is a connection. It gives Claude *access* to an outside system.
> - They work well together: MCP connects to the database, and the skill explains your schema.
> - Both are open standards, and both now load on demand in Claude Code.

> [!info] Sources
> I checked the original notes against the current docs on 2026-12-25. Numbers like [1] point to [[#References]]. Section 8 lists what I corrected.

## 1. What a skill is and why to use one

- **Specific, repeatable tasks.** Example: "Design a nice frontend".
- **Saves context.**
    - Before: everything went into Claude rules or the system prompt.
    - With skills: Claude picks the right skill and loads only that one.
- **Easy to share.** A skill is like an SOP (standard operating procedure) for AI.

### Ways to share a skill

| Where you use it | How to share |
|---|---|
| **claude.ai** | Upload the skill as a zip file [1] |
| **Claude Code, one project** | Commit `.claude/skills/` to the repo [2] |
| **Claude Code, many projects** | Put it in a plugin [2] |
| **Claude API** | Upload it once; everyone in the workspace can use it [1] |
| **Subagents** | List the skill in the subagent's `skills` field, and it loads when the subagent starts [3] |

> [!warning] Skills do not sync
> A skill uploaded to claude.ai is not available in the API or in Claude Code. Each place needs its own copy [1].

## 2. Architecture

- Skills are folders on a computer that Claude can use.
- Claude has file access, bash, and code execution there.
- It reads a skill with the same bash commands you would use to look through files [1].

![[claude.agent+skills+computer.jpeg|600]]

> [!tip] How to read the diagram
> - **Left:** the agent's settings, which list the equipped skills and MCP servers.
> - **Right:** the agent's computer, where the skill folders live.
> - **MCP servers** sit elsewhere, on the internet.

## 3. What is inside a skill

### Folder layout

```text
skill-name/
├── SKILL.md              # Required: metadata + instructions
├── references/           # Extra instructions, read when needed
│   ├── forms.md
│   ├── how-to-x.md
│   └── database-schema.sql
├── assets/               # Templates and other resources
│   └── template.html
└── scripts/              # Code that Claude runs
    └── foo.py
```

- Only `SKILL.md` is required.
- `references/`, `assets/`, and `scripts/` are the folder names in the open standard [4].
- Other files and folders are allowed too, such as `config/settings.json` or a `FORMS.md` next to `SKILL.md` [4].

### The two parts of `SKILL.md`

```markdown
---
name: skill-name
description: What it does, and when to use it.
---

# Instructions

1. Do this first.
2. For forms, read `references/forms.md`.
3. Run `python scripts/foo.py` and check the output.
```

| Part | What it is | Rules |
|---|---|---|
| **Metadata** | `name` and `description` | `name`: up to 64 characters, only lowercase letters, numbers, and hyphens. `description`: up to 1,024 characters [1] |
| **Body** | The instructions, in Markdown | Keep the file under 500 lines [4] |

> [!tip] The description matters most
> Claude compares your request with it to decide whether to use the skill. Say **what** the skill does and **when** to use it [1].

## 4. How Claude loads a skill

1. **Your request matches** the skill's description.
2. **Claude reads `SKILL.md`** with bash, so its instructions enter the context window.
3. **Claude reads extra files** only if the instructions point to them, such as `how-to-x.md`.
4. **Claude runs scripts** with bash. Only the output enters the context: "the script code itself never enters context" [1].

### Progressive disclosure

The idea: give Claude just enough context for the next step.

| Level | What loads | When | Cost [1] |
|---|---|---|---|
| **1. Metadata** | `name` and `description` | At startup, always | About 100 tokens per skill |
| **2. Instructions** | The body of `SKILL.md` | When the skill is used | Under 5,000 tokens |
| **3. Resources** | Other files and script output | As needed | Nothing until used |

There is no practical limit on how much a skill can bundle, because unused files cost no context [1].

![[claude.agent+skills+contextWindow.jpg|600]]

## 5. Skills vs MCP

| Aspect | Skills | MCP |
|---|---|---|
| **Purpose** | Teach Claude how to do something | Connect Claude to an outside system |
| **Provides** | Knowledge, workflows, reference material [3] | Tools and data access [3] |
| **Compatibility** | Open standard, used by many agent products [4] | Open standard |
| **Context in Claude Code** | Descriptions at start, full content when used [3] | Tool names at start, full schemas on demand [3] |
| **What you need** | A folder with a Markdown file | A running server, and often a login |
| **Examples** | Code review checklist, deploy workflow, API style guide [3] | Slack, database queries, browser control [3] |

### Which one do I need?

- **Claude can't reach the system** → MCP.
- **Claude can reach it but does the task badly or differently each time** → skill.
- **Both** → use both.

### Using them together

> "MCP provides the connection; a skill teaches Claude how to use it well" [3]

- **Example:** MCP connects to your database, and a skill documents your schema and query patterns [3].
- **New:** an MCP server can now ship its own skills. In Claude Code they are named `<server>:<skill>` and need version 2.1.331 or later [5].

## 6. Useful skills

| Skill | What it is for | Where |
|---|---|---|
| `frontend-design` | Distinctive UI design | Anthropic's skills repo [6] |
| `skill-creator` | Creating and improving skills | Anthropic's skills repo [6] |
| `mcp-builder` | Building MCP servers | Anthropic's skills repo [6] |
| `webapp-testing` | Testing web apps | Anthropic's skills repo [6] |
| `docx`, `xlsx`, `pptx`, `pdf` | Office files and PDFs | Built into claude.ai and the API [1]; also in the skills repo [6] |
| `payment-processing` | Payments, such as a Stripe integration | From my original note; I have no source for it |

### Install Anthropic's skills in Claude Code

The document skills are not built into Claude Code [1]. Add them as plugins [6]:

```text
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

More plugins are in the official directory, `claude-plugins-official` [7].

## 7. Safety

> [!warning] Treat a skill like software
> A skill can tell Claude to run code and call tools. Use skills you wrote yourself or got from Anthropic. Read every file, including scripts, before using anything else [1].

- **Watch for outside links.** Content that a skill downloads can contain harmful instructions [1].
- **Network access differs.** Skills in Claude Code have full network access. Skills in the API have none [1].

## 8. What I corrected

| Original note | Current |
|---|---|
| Skills "Only work for Claude" | Agent Skills became an open standard on 2025-12-18 [8]. Other agent products use it too [4] |
| MCP: "All tools + metadata added at start" | Claude Code now loads tool names at start and full schemas on demand [3]. Other MCP clients may differ |
| Skills and MCP have the same purpose | They solve different problems: know-how versus access [3] |
| Folders named `config/` and `templates/` | Still allowed, but the standard names are `scripts/`, `references/`, and `assets/` [4] |
| `script/foo.py` in the text, `scripts/` in the tree | `scripts/foo.py` |
| Claude Code plugins link | Anthropic now develops its plugins in `claude-plugins-official` [7] |
| Video title "Agent Skills vs MCP: When to use each" | Now "Agent Skills vs MCP: What's the difference?" |

## References

1. [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview), Claude docs
2. [Extend Claude with skills](https://code.claude.com/docs/en/skills), Claude Code docs
3. [Features overview](https://code.claude.com/docs/en/features-overview), Claude Code docs
4. [Agent Skills specification](https://agentskills.io/specification), with the [home page](https://agentskills.io) on who uses it
5. [MCP in Claude Code](https://code.claude.com/docs/en/mcp), section "Use skills from MCP servers"
6. [anthropics/skills](https://github.com/anthropics/skills), GitHub
7. [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official), GitHub
8. [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills), Anthropic engineering blog

### Videos and articles from the original note

- [Agent Skills vs MCP: What's the difference?](https://www.youtube.com/watch?v=6wdvSH61xGw), Shaw Talebi
- [Claude Skills Explained in 23 Minutes](https://www.youtube.com/watch?v=vEvytl7wrGM), Shaw Talebi
- [Claude Skills Explained: 4 Skills to 10x Your Coding Workflow](https://www.youtube.com/watch?v=bFC1QGEQ2E8), Eric Tech
- [CLAUDE CODE FULL COURSE 4 HOURS: Build & Sell (2026)](https://www.youtube.com/watch?v=QoQBzR1NIqI), Nick Saraev
- [What are agent skills](https://medium.com/@tahirbalarabe2/what-are-agent-skills-c7793b206daf), Medium
- [Claude Code plugins](https://github.com/anthropics/claude-code/tree/main/plugins), the older GitHub folder

## Related notes

- [[skills.vs.mcp.md|Skills vs MCP]]: another note on the same comparison
- [[agent.vs.skills.md|Agent vs skills]]
- [[top.skills.md|Top skills]] and [[skills.websites.md|Skills websites]]
- [[create.claude.skills.using.cursor.md|Create Claude skills using Cursor]]
- [[superpowers.skills.md|Superpowers skills]]
- [[claude-mcp-server-guide|Claude Code MCP server guide]] and [[mcp-basics|MCP basics]]
- [[anatomy-dot-claude-folder|Anatomy of the .claude folder]]

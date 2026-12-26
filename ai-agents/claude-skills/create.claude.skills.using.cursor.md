---
title: "Create Claude Skills Using Cursor"
description: How to build a Claude skill in Cursor (now Grok Build), test it, and use it in Claude Code
aliases:
  - Create Claude skills with Cursor
  - Create Claude skills with Grok Build
created: 2026-01-10
updated: 2026-12-25
type: how-to
tags:
  - claude-skills
  - cursor
  - grok-build
  - how-to
---

# Create Claude Skills Using Cursor

> [!abstract] In short
> - A skill is just a folder with a `SKILL.md` file, so any coding agent can write one.
> - The original trick: open an empty folder in Cursor and give the agent the skill docs.
> - Today it is easier: type `/create-skill`.
> - Save the skill in `.claude/skills/` and both tools can use it.

> [!info] Sources
> The original note had only a title and a video link. I filled it in on 2026-12-25 from the video [1] and the current docs. Items marked 🧪 I tested myself.

> [!important] Cursor is now called Grok Build
> SpaceX bought Cursor and renamed it Grok Build on 2026-11-30 [2]. The docs moved to `docs.grok.com`, but the folder is still named `.cursor/` [3].

## 1. The method in the video

1. **Create an empty folder** on your computer.
2. **Open it** in Cursor.
3. **Open a chat** and paste this prompt, with a link to the skill docs:

    ```text
    Create me an agent/skill for creating Claude skills. Here are the docs.
    https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
    ```

4. **Let the agent work.** In the video it made a to-do list, then wrote:
    - the main `SKILL.md`
    - example skills
    - template files
    - a validation script

The result is a skill that creates other skills.

> [!note] Why the author preferred Cursor
> - It took about 3 minutes, against about 10 in the Claude web app [1].
> - The files were saved to the folder. In the web app, the author "didn't get the files" [1].
> - This is one person's experience with older versions.

## 2. The easier way today

### In Grok Build (Cursor)

Type `/` in the agent chat and choose one [3]:

| Skill | What it does |
|---|---|
| `/create-skill` | Creates a skill, with its structure and `SKILL.md` |
| `/migrate-to-skills` | Turns existing rules and slash commands into skills |

### In Claude

Use Anthropic's `skill-creator` skill. It is in the `anthropics/skills` repo [4]. For the install command, see [[claude.skills.vs.mcp.md#6. Useful skills|Useful skills]].

## 3. Where to save the skill

| Folder | Claude Code | Grok Build |
|---|---|---|
| `.claude/skills/` (project) | ✅ [5] | ✅ for compatibility [3] |
| `~/.claude/skills/` (personal) | ✅ [5] | ✅ for compatibility [3] |
| `.cursor/skills/` | Not in its docs [5] | ✅ [3] |
| `.agents/skills/` | Not in its docs [5] | ✅ [3] |

**Best choice for both tools:** `.claude/skills/`.

> [!note] Desktop app only
> This table covers the Grok Build desktop app (the Agents Window). The terminal version looks in `.grok/skills/` and `~/.agents/skills/` instead [3].

## 4. A small example

Save this as `.claude/skills/meeting-notes/SKILL.md`:

```markdown
---
name: meeting-notes
description: Turns rough meeting notes into a clean summary with decisions and action items. Use when the user pastes meeting notes or asks for a meeting summary.
---

# Meeting notes

1. List the decisions first.
2. List action items as: owner, task, due date.
3. If an owner or date is missing, write "not set". Do not guess.
```

### Rules to follow

- **`name`** must match the folder name [6].
- **`name`** can use only lowercase letters, numbers, and hyphens [6].
- **`name`** can't contain `claude` or `anthropic` on Claude's platform [7]. So use `create-skill`, not `create-claude-skill`.
- **`description`** should say what the skill does and when to use it.
- **`SKILL.md`** should stay under 500 lines. Move details to other files [6].

## 5. Check and test it

1. **Check the format** in Claude Code [5]:

    ```bash
    claude plugin validate .claude/skills
    ```

    🧪 With Claude Code 2.1.358, the example above passed. This check is lenient: it warned about a missing description, but it accepted a `name` that didn't match its folder. Check the name rules yourself, or use the standard's own checker [6]:

    ```bash
    skills-ref validate .claude/skills/meeting-notes
    ```

2. **Ask normally.** Paste some meeting notes and see whether the skill starts.
3. **Call it by name.** Type `/meeting-notes`.
4. **Fix the description** if it starts too often or not at all.

> [!warning] Read what the agent wrote
> A skill can run code on your computer. Read every file before you use it, above all the scripts.

## References

1. [How to create Claude Skills using Cursor (instead of Claude)](https://www.youtube.com/shorts/oextzazYQpM), How I AI
2. [Cursor is now Grok Build](https://driveteslacanada.ca/news/cursor-now-grok-build/), Drive Tesla, 2026-11-30
3. [Agent skills](https://docs.grok.com/build/agents-window/skills), Grok Build docs (`cursor.com/docs/skills` now leads here)
4. [anthropics/skills](https://github.com/anthropics/skills), GitHub
5. [Extend Claude with skills](https://code.claude.com/docs/en/skills), Claude Code docs
6. [Agent Skills specification](https://agentskills.io/specification)
7. [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview), Claude docs, with [best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)

## Related notes

- [[claude.skills.vs.mcp.md|Claude Skills vs MCP]]: how skills load and what goes in the folder
- [[anatomy-dot-claude-folder|Anatomy of the .claude folder]]
- [[skills.websites.md|Skills websites]]: where to find existing skills

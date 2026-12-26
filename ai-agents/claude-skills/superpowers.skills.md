---
title: "Superpowers Plugin for Claude Code"
description: What the Superpowers plugin does, its workflow, its 15 skills, and how to install and use it today
aliases:
  - Superpowers
  - Superpowers skills
created: 2026-04-17
updated: 2026-12-25
type: tool-review
tags:
  - claude-code
  - claude-skills
  - plugin
  - workflow
  - tdd
---

# Superpowers Plugin for Claude Code

> [!abstract] In short
> - Superpowers is a free plugin by Jesse Vincent and Prime Radiant [1].
> - It makes the agent follow a process: clarify, design, plan, code, verify.
> - It has **15 skills** that start on their own when they fit the task.
> - The old commands `/brainstorm`, `/write-plan`, and `/execute-plan` are **gone**. Use the skills instead.

> [!info] Sources
> I checked the original notes against the Superpowers repo on 2026-12-25. The latest release was v7.1.0. Times like (1:56) point to the first video [4]. Section 8 lists what I corrected.

## 1. The five phases

| Phase | What happens | Video |
|---|---|---|
| **1. Clarify** | The agent makes sure it understands the request before acting | |
| **2. Design** | It brainstorms with you, and can show mockups in a browser | 1:56 |
| **3. Plan** | It writes a detailed plan with exact file paths and tasks | 2:46 |
| **4. Code** | It builds, often with subagents | 2:59 |
| **5. Verify** | It tests, debugs, and checks the result against the plan | 3:33 |

## 2. The workflow, step by step

This is the "Basic Workflow" in the current README [1].

| Step | Skill | What it does |
|---|---|---|
| 1 | `brainstorming` | Asks questions, plays back what it understood, and writes a design doc |
| 2 | `writing-plans` | Breaks the work into small tasks with file paths and checks |
| 3 | `using-git-worktrees` | Creates a separate workspace on a new branch |
| 4 | `subagent-driven-development` or `executing-plans` | Carries out the plan (see below) |
| 5 | `test-driven-development` | Writes a failing test first, then the code |
| 6 | `requesting-code-review` | Reviews the work against the plan; critical issues block progress |
| 7 | `finishing-a-development-branch` | Checks tests, offers merge, PR, or keep, then cleans up |

> [!important] These steps are not optional
> The README calls them "Mandatory workflows, not suggestions." [1] Your own instructions, such as `CLAUDE.md`, still take priority over the skills [3].

### Two hard rules

- **No building before approval.** "Nothing gets built until your human partner approves the design" [3].
- **The Iron Law of TDD.** "NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST" [3].

### Two ways to carry out the plan

| | `subagent-driven-development` | `executing-plans` |
|---|---|---|
| **Who does the work** | A new subagent for each task | The current session |
| **Reviews** | After each task, then the whole branch | One, at the end |
| **Best for** | The most thorough result [1] | The lowest cost [1] |

## 3. All 15 skills

### Start and orchestrate

- **`using-superpowers`** (1:27): the master skill. It checks your request and picks the skills that fit.

### Design

- **`brainstorming`** (1:58, 4:18): clarifies what you want and offers options before any code.

### Plan

- **`writing-plans`** (2:46): writes the detailed plan.

### Execute

- **`executing-plans`** (3:08): works through the plan in order, in the current session.
- **`subagent-driven-development`** (3:16): gives each task to a new subagent and reviews each result.
- **`dispatching-parallel-agents`** (3:23): sends independent problems to several agents at once.
- **`using-git-worktrees`**: keeps the work apart from your main branch.
- **`finishing-a-development-branch`**: helps you merge, open a PR, or keep the branch.

### Check quality

- **`test-driven-development`** (3:36): write the test, watch it fail, then write just enough code to pass.
- **`systematic-debugging`** (3:44): four phases:
    1. Investigate the root cause.
    2. Compare patterns.
    3. Form and test a hypothesis.
    4. Fix it.
- **`verification-before-completion`** (3:51): runs the checks before saying the work is done.
- **`requesting-code-review`**: asks a reviewer to check the work.
- **`receiving-code-review`**: checks feedback before acting on it, instead of agreeing blindly.

### Extend and repair

- **`writing-skills`** (4:00): creates new skills, using the TDD approach.
- **`diagnosing-superpowers`**: finds out why a session went wrong. Added in v6.4.1 [2].

## 4. How to use it

You usually do nothing: the skills start on their own. To start one yourself, name it:

| Old command | Use now |
|---|---|
| `/brainstorm` | `superpowers:brainstorming` |
| `/write-plan` | `superpowers:writing-plans` |
| `/execute-plan` | `superpowers:executing-plans` |

The old commands were deprecated in v5.0.0 and removed in v5.1.0, on 2026-04-30 [2].

### The visual companion

- During brainstorming, the agent can open a browser tab with mockups and diagrams.
- It asks first, so you can say no.
- It "can be token intensive", according to the first video [4].
- If the agent doesn't pick up your click, type your choice in the terminal [5].

## 5. Install and update

### Claude Code

From Anthropic's official marketplace [1]:

```text
/plugin install superpowers@claude-plugins-official
```

Or from the project's own marketplace [1]:

```text
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

> [!note] My machine
> Version 7.0.2 was installed when I checked, so it was behind v7.1.0. Open `/plugin` to update it.

### Other tools

It also works in Cursor (now Grok Build), Codex, Copilot CLI, Gemini CLI, OpenCode, and others. The README has the steps for each [1].

## 6. When it misbehaves

Ask the agent [1]:

```text
figure out what went wrong with superpowers in this session
```

This starts `diagnosing-superpowers`. It reads the session record and shows what happened. It can also prepare a cleaned-up bug report.

> [!note] Privacy
> The visual companion loads a logo from Prime Radiant's website, and that request includes the Superpowers version. To turn it off, set `SUPERPOWERS_DISABLE_TELEMETRY` [1].

## 7. Is it worth it?

The first video compared 12 runs, half with Superpowers and half without [4]:

| Task size | Result with Superpowers |
|---|---|
| **Simple** | About 8% more overhead; the author says to skip it |
| **Medium and complex** | Cheaper, with fewer tokens |
| **Overall** | About 9% lower cost and 14% fewer tokens |

- The author calls this "directional data, not proof" [4].
- It used Opus 4.6 and an older version of the plugin, so results today may differ.
- **My take:** use it for features and larger changes. Skip it for small, clear edits.

## 8. What I corrected

| Original note | Current |
|---|---|
| 14 skills, with 10 listed | 15 skills, all listed. The 15th is `diagnosing-superpowers` |
| Three core commands | Removed in v5.1.0 [2]; use the skills |
| "The 7-Phase Workflow": brainstorm, spec writing, spec review, mockup, implementation, TDD, final review | The README's seven steps are in section 2. Spec writing, spec review, and mockups are now part of `brainstorming` |
| "2-5 minute segments" in plans | The `writing-plans` skill in v7.1.0 gives no time per task [3] |
| Executing Plans has "safety stops" | It now runs all tasks without pausing between them, with one review at the end [3] |
| "Hyper-detailed Planning", "Verification" | The skill names are `writing-plans` and `verification-before-completion` |

## References

1. [obra/superpowers](https://github.com/obra/superpowers), README on GitHub (MIT license)
2. [Superpowers release notes](https://github.com/obra/superpowers/blob/main/RELEASE-NOTES.md)
3. [Superpowers skill files, v7.1.0](https://github.com/obra/superpowers/tree/v7.1.0/skills)
4. [This One Plugin Just 10x'd Claude Code](https://www.youtube.com/watch?v=4XqVR6xI6Kw), Nate Herk
5. [The Claude Code Plugin Every Developer Must Learn (Superpowers)](https://www.youtube.com/watch?v=yEzzBxhkUw4), GritAI Studio

## Related notes

- [[claude.skills.vs.mcp.md|Claude Skills vs MCP]]: how skills work
- [[top.skills.md|Top skills]]
- [[claude.code.full.stack.md|Claude Code full stack]] and [[ecc-overview|ECC overview]]: a larger alternative
- [[ai.agent.llm.workflows.md|LLM workflows]]

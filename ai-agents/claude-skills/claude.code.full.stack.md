---
title: "Claude Code Full Stack: ECC"
description: Short pointer to ECC, a full collection of Claude Code agents, skills, hooks, commands, and rules
aliases:
  - Claude Code full stack
  - everything-claude-code
created: 2026-02-01
updated: 2026-12-25
type: reference
tags:
  - claude-code
  - ecc
  - claude-skills
  - plugin
---

# Claude Code Full Stack: ECC

> [!abstract] In short
> - **ECC** (once called `everything-claude-code`) is a large, ready-made setup for Claude Code.
> - It is free and open source, under the MIT license [1].
> - This note is a pointer. My detailed notes start at [[ecc-overview|ECC overview]].

> [!info] Sources
> I checked this against the ECC README on 2026-12-25. The latest release was v2.2.3.

## 1. What it contains

| Part | Count [1] | Detailed note |
|---|---|---|
| **Agents** | 72 | [[ecc-agents-review\|Agents review]] |
| **Skills** | 329 | [[ecc-skills-review\|Skills review]] |
| **Commands** | 99, kept for older setups | [[ecc-commands-review\|Commands review]] |
| **Hooks and memory** | No count given | [[ecc-hooks-review\|Hooks review]] |
| **Rules** | Pick by language or project | [[ecc-rules-review\|Rules review]] |

- It also includes MCP settings and AgentShield, a security scanner [1].
- The author says he won the Anthropic x Forum Ventures hackathon in September 2025 [1]. I did not check that elsewhere.
- My detailed notes were written for an older version, so their counts may differ.

## 2. Install it

Choose **one** method. The README warns: "Do not stack install methods." [1]

**Guided setup**, which the README recommends:

```bash
npx ecc-universal@2.2.3 setup
```

**Or inside Claude Code:**

```text
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc@ecc
```

> [!warning] Before you install
> - Installing twice in the same tool can duplicate skills, commands, and hooks [1].
> - Hooks run commands on your computer, so read them first.
> - Use only the official sources in the README.

## 3. Is it for me?

- **Good fit:** you want a complete setup and will spend time choosing the parts you need.
- **Lighter choice:** [[superpowers.skills.md|Superpowers]] has 15 skills and one clear workflow.
- **Smallest choice:** add single skills as you need them. See [[claude.skills.vs.mcp.md#6. Useful skills|Useful skills]].

## 4. What I corrected

| Original note | Current |
|---|---|
| Repo `affaan-m/everything-claude-code` | Renamed to `affaan-m/ECC` |
| "agents, skills, hooks, commands, rules, MCPs" | Still true, and now includes memory and security scanning |
| "Battle-tested configs from an Anthropic hackathon winner" | The author's own claim; the README names the event |

## References

1. [affaan-m/ECC](https://github.com/affaan-m/ECC), README on GitHub

### Video from the original note

- [CLAUDE CODE FULL COURSE 4 HOURS: Build & Sell (2026)](https://www.youtube.com/watch?v=QoQBzR1NIqI), Nick Saraev: a general Claude Code course

## Related notes

- [[ecc-overview|ECC overview]] and [[ecc-install-guide|ECC install guide]]
- [[ecc-harness-and-loop-operation-use-cases|ECC harness and loop use cases]]
- [[anatomy-dot-claude-folder|Anatomy of the .claude folder]]

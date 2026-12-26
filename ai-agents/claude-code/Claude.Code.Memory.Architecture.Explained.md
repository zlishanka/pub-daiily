---
title: "Claude Code Memory Architecture Explained"
description: How Claude Code remembers across sessions, with each claim from the original post checked against Anthropic's current docs
aliases:
  - Claude Code memory
  - Claude Code auto memory
created: 2026-04-17
updated: 2026-12-25
type: concept
tags:
  - claude-code
  - agent-memory
  - auto-memory
  - context-engineering
  - claude
---

# Claude Code Memory Architecture Explained

> [!abstract] In short
> - Every session starts with an empty context window. Two things carry knowledge over: **CLAUDE.md** (you write it) and **auto memory** (Claude writes it).
> - Only a short index, `MEMORY.md`, loads at startup. The detail sits in topic files that are read when needed.
> - Memory is context, not enforcement. To block an action, use a hook or a permission rule.

> [!info] Sources
> The original notes summarize a post by 万有引力AI [1]. On 2026-12-25 I compared them with Anthropic's docs [2] to [13] and with write-ups of the source code that leaked in March 2026 [14] to [18]. Text in quotation marks is copied from the cited page.

> [!warning] How far to trust each part
> Each claim from the post carries one of these labels:
> - ✅ **Documented**: Anthropic's docs say the same.
> - 🔄 **Outdated or inexact**: the docs now say something different.
> - ❓ **Not documented**: I found it only in third-party write-ups, or nowhere. It may be real, but it can change without notice.
>
> Section 7 has the full list.

## 1. The layers at a glance

The post describes five layers:

| Layer | Who writes it | What it holds | Lasts | Status |
|---|---|---|---|---|
| **CLAUDE.md** | You | Coding style, preferences, standard procedures | Until you edit it | ✅ |
| **Auto memory** | Claude | Your role, preferences, corrections, project context | Until you or Claude edits it | ✅ |
| **Conversation history** | Claude Code | Transcript of each session, as JSONL | 30 days by default | 🔄 |
| **Session memory** | Background agent | Running summary of the current session | Not documented | ❓ |
| **Team memory** | Claude, for a group | Notes shared across a team | Depends on the product | 🔄 |

How they fit together, using the documented parts:

```mermaid
flowchart TD
    A[CLAUDE.md and rules] -->|loaded at start| C[Context window]
    B[MEMORY.md index] -->|first 200 lines or 25KB| C
    T[Topic files] -->|read on demand| C
    C -->|Claude saves a memory| T
    T -.->|one line per memory| B
    C -->|near the limit| S[Compaction summary]
    S --> C
    C -->|every message| J[Session transcript .jsonl]
```

## 2. CLAUDE.md: what you write

### Where it lives

Files load from the broadest scope to the most specific [2]:

| Scope | Location | Shared with |
|---|---|---|
| **Managed policy** | macOS: `/Library/Application Support/ClaudeCode/CLAUDE.md` | Everyone in the organization |
| **User** | `~/.claude/CLAUDE.md` | Only you, all projects |
| **Project** | `./CLAUDE.md` or `./.claude/CLAUDE.md` | The team, through git |
| **Local** | `./CLAUDE.local.md` (add it to `.gitignore`) | Only you, this project |

### How it loads

- **At launch:** files in the working directory and every directory above it. They are joined together; none overrides another [2].
- **On demand:** files in subdirectories, once Claude works with a file there [2].
- **Not quite raw text:** `@path` imports are expanded and block-level HTML comments are stripped first [2].
- **As a user message:** the content arrives "as a user message after the system prompt, not as part of the system prompt itself" [2].

### Tips

- Keep each file under 200 lines. Longer files use more context and are followed less reliably [2].
- Put rules for one part of the code in `.claude/rules/` with a `paths:` field, so they load only for matching files [2].
- **New since the post:** Claude Code reads `AGENTS.md` when the project has no `CLAUDE.md` or `CLAUDE.local.md` (v2.1.277 or later) [2].

## 3. Auto memory: what Claude writes

Auto memory is the core of the system. It is on by default in local sessions [2]. It first appears in the changelog in February 2026 (v2.1.32, then v2.1.59 with `/memory`) [7].

### What gets saved

Each memory has one of four types, stored in its frontmatter [2]:

| Type | What it covers |
|---|---|
| `user` | Your role, expertise, and working preferences |
| `feedback` | Corrections you give and approaches you confirm |
| `project` | Ongoing work, deadlines, and decisions that aren't in the code or git history |
| `reference` | Where to find things outside the project, such as an issue tracker |

Claude skips two things [2]:

- Anything it can work out from the code, such as architecture or file paths
- Anything CLAUDE.md already says

### Where it is stored

```text
~/.claude/projects/<project>/memory/
├── MEMORY.md             # index, one line per memory, loaded at session start
├── user_role.md          # one memory
├── feedback_testing.md   # one memory
└── ...
```

- Files are plain Markdown on your machine. You can read, edit, or delete them [2].
- All worktrees and subdirectories of one git repository share a single memory folder [2].
- To move the folder, set `autoMemoryDirectory` [2].
- Subagents can have their own memory folder through the `memory` field: `user`, `project`, or `local` [6].

### How it is retrieved

1. **Index at startup.** The first 200 lines or 25KB of `MEMORY.md` load, whichever comes first [2]. If Claude writes past the limit, it gets an error telling it to shorten the index [9].
2. **Topic files later.** They don't load at startup. "Claude reads them on demand using its standard file tools when it needs the information" [2].

The post adds two details about step 2:

- ❓ **Top 5 filter.** A Sonnet model picks up to five relevant memories for each query. Two write-ups of the leaked code describe this [15][17]. The docs don't, although the changelog mentions "memory recall" and, for Claude Tag, a "default Sonnet model" [7].
- ❓ **Auto-exclusion.** Memories already shown in the session are left out. One write-up describes something narrower: skipping reference documents for tools used recently [15].

> [!note] About "Claude 3.5 Sonnet"
> The post names this exact version. No other source I read ties it to memory; they only say "Sonnet". I would treat the version number as a mistake or long out of date.

## 4. The life of a memory

The post describes three stages.

### Stage 1: Extraction

- **Post:** after each round, a background agent picks out high-value information.
- **Docs:** "Claude doesn't save something every session. It decides what's worth remembering based on whether the information would be useful in a future conversation" [2].
- The changelog does mention "auto-memory extraction" [7], but the docs don't say when it runs.
- You can also ask directly: "remember that the API tests require a local Redis instance" [2].

### Stage 2: Consolidation (autoDream)

❓ I found no mention of autoDream in the Claude Code docs or changelog. Third-party write-ups describe it like this:

- **Purpose:** merge duplicates, fix outdated facts, and trim the index [14][16].
- **Trigger:** at least 24 hours since the last run, and at least 5 sessions in between [15][16].
- **Limits:** it can edit only files in the memory folder [16].
- **Status:** The Batch lists it among unreleased features [14]. In March 2026, Tessl reported an unofficial toggle under `/memory` [18].

What the docs do describe is simpler: when `MEMORY.md` nears its limit, Claude Code reminds Claude to shorten it and to "merge or drop stale entries" [2].

> [!tip] The official version of "dreaming"
> Anthropic documents **Dreams** for Claude Managed Agents, as a research preview. A dream reads a memory store and 1 to 100 past sessions, then writes a new store with duplicates merged and stale entries replaced. The original store is never changed, so you can review the result first [10].

### Stage 3: Conflicts and expiry

- ✅ **No expiry date.** The cleanup that deletes old transcripts skips memory files. They stay "until you or Claude edits or deletes them" [2].
- 🔄 **Contradiction isn't the only trigger.** Claude may also merge or drop entries to keep the index short, and you can edit files yourself [2].
- **Age is tracked.** Claude Code records a `modified` time in each memory's frontmatter, so Claude can judge how current a fact is [2].

## 5. Memory inside one session

### Conversation history

The post combines two different files [5]:

| File under `~/.claude/` | What it holds | Kept for |
|---|---|---|
| `projects/<project>/<session>.jsonl` | Full transcript: messages, tool calls, and results | 30 days by default (`cleanupPeriodDays`) |
| `history.jsonl` | Only the prompts you typed, for up-arrow and `Ctrl+R` | Until you delete it |

❓ I found no "100 items per project" cap in the docs.

> [!warning] Transcripts are plain text
> Neither file is encrypted. If a tool reads a `.env` file, the secret ends up in the transcript [5].

### Compaction

When the conversation nears the limit, Claude Code replaces it with a summary. The trigger is no longer a flat 85%:

| Setup | Compacts at about | Share of the window |
|---|---|---|
| 1M-context model, default `auto` window of 400K | 367K tokens [4] | 92% |
| 1M-context model, set with `/autocompact 1M` | 967K tokens [4] | 97% |

The percentages are my own arithmetic. An example log in the subagent docs shows a compaction at 167,189 tokens [6]. If that was a 200K window, it is about 84%, which could be where the post's 85% comes from.

**What survives compaction** [3]:

- **Reloaded from disk:** the project-root CLAUDE.md, rules without `paths:`, and auto memory
- **Reloaded on demand:** rules with `paths:` and CLAUDE.md files in subdirectories
- **Only summarized:** anything you said in the conversation, so put lasting rules in CLAUDE.md

### Session memory

❓ In the leaked code, a background agent keeps a running summary in a Markdown file, and compaction can reuse it [15]. The current docs don't describe this feature. An early changelog entry mentions "session memory" once, without explaining it [7].

## 6. Shared memory and guardrails

### Team memory

🔄 Local auto memory isn't a team feature: it is kept per repository in your own home folder [2]. The leaked code had a team memory feature behind a flag [15][17]. These are the documented ways to share:

| Option | How it is shared |
|---|---|
| **Project CLAUDE.md** and `.claude/rules/` | Through git [2] |
| **Subagent memory**, `project` scope | Through git, in `.claude/agent-memory/` [6] |
| **Claude Tag** in Slack | Notes per channel, plus workspace-wide notes [13] |
| **Memory stores** in Managed Agents | One store attached to many sessions, read-only if you choose [11] |

### Guardrails

❓ The post lists three defenses: path locking, permission interception, and sandbox whitelisting. The docs don't use these names. What they do describe:

- **No prompt for memory writes.** Claude can edit its own auto memory files without asking you [8].
- **Folder trust.** A repository can set `autoMemoryDirectory`, but it follows the same trust rule as hooks [2].
- **Read limits.** With `permissions.blockReadsOutsideWorkingDirectories` on, a memory folder chosen by a repository's settings isn't used [2].
- **Injection cleanup.** Invisible characters and fake Claude Code markup are neutralized before memories reach Claude (v2.1.284) [7].
- **Guidance only.** Since v2.1.348, `MEMORY.md` "is no longer presented to Claude as instructions it must follow exactly" [7].

> [!warning] Memory can be poisoned
> The Managed Agents docs warn that a prompt injection can write malicious text into a memory store, and "Later sessions then read that content as trusted memory" [11]. I think the same caution applies to local memory, so review it now and then.

## 7. The post against the docs

| Claim in the post | Status | What I found |
|---|---|---|
| CLAUDE.md is yours and loads immediately | ✅ | Yes, but subdirectory files load later [2] |
| CLAUDE.md is injected as raw text | 🔄 | Imports are expanded and HTML comments removed [2] |
| Auto memory is stored as local `.md` files with YAML frontmatter | ✅ | Yes, with four types [2] |
| The index is limited to 200 lines or 25KB | ✅ | Whichever comes first; applies only to `MEMORY.md` [2] |
| Memories have no expiry date | ✅ | The cleanup skips them [2] |
| Memories change only when contradicted | 🔄 | Also merged or dropped to save space [2] |
| Summary at about 85% of the context window | 🔄 | Depends on the model and settings [4] |
| History is JSONL, 100 items per project | 🔄 | JSONL yes; no 100-item cap in the docs [5] |
| Team memory synced through servers | 🔄 | Not for local sessions; Claude Tag and memory stores do this [11][13] |
| Extraction after each round | ❓ | Extraction exists; its timing isn't documented [7] |
| Session memory by a background agent | ❓ | Leaked code only [15] |
| autoDream consolidation | ❓ | Third-party write-ups only [14][15][16] |
| Top 5 memories picked by a Sonnet model | ❓ | Third-party write-ups only [15][17] |
| The model is Claude 3.5 Sonnet | ❓ | Found nowhere else |
| Items already shown are excluded | ❓ | One write-up describes something narrower [15] |
| Three-layer security | ❓ | The docs describe different protections [2][7][8] |

## 8. Using it well

### Pick the right place

| You want | Use |
|---|---|
| A rule for every session | CLAUDE.md |
| A rule for some files only | `.claude/rules/` with `paths:` |
| A multi-step procedure | A skill |
| Claude to learn your preferences | Auto memory |
| Something blocked, whatever Claude decides | A `PreToolUse` hook or a permission rule |

### Useful commands

| Command | What it does |
|---|---|
| `/memory` | Open memory files and turn auto memory on or off [2] |
| `/context all` | Show which memory files loaded [2] |
| `/compact <focus>` | Summarize now and say what to keep [3] |
| `/autocompact 500k` | Change when automatic compaction runs [3] |
| `/doctor prompt-audit` | Find outdated or conflicting instructions [2] |

To turn auto memory off for one project, add this to its settings file [2]:

```json
{
  "autoMemoryEnabled": false
}
```

### Key takeaway

Claude Code's memory is an actively managed set of files, not a database. A small index is always in view, the detail is read when needed, and Claude keeps the index short.

## 9. Memory elsewhere in Claude's platform

| Product | How memory works | Who stores it |
|---|---|---|
| **Memory tool** (Claude API) | Claude asks for file operations under `/memories`; your app runs them [12] | You |
| **Memory stores** (Managed Agents, beta) | Stores are mounted as folders, and every change is versioned [11] | Anthropic |
| **Dreams** (Managed Agents, research preview) | A job that reorganizes a memory store [10] | Anthropic |

The memory tool and memory stores follow the same idea as `MEMORY.md`: keep the context small and read details when they are needed.

## References

**Original post**

1. 万有引力AI, [post on Xiaohongshu](https://www.xiaohongshu.com/explore/69d03fda0000000022001803). It redirected me to a login page, so I couldn't check these notes against it.

**Anthropic documentation** (read 2026-12-25)

2. [How Claude remembers your project](https://code.claude.com/docs/en/memory)
3. [Explore the context window](https://code.claude.com/docs/en/context-window)
4. [Model configuration: default auto-compact thresholds](https://code.claude.com/docs/en/model-config#default-auto-compact-thresholds)
5. [Explore the .claude directory](https://code.claude.com/docs/en/claude-directory)
6. [Subagents: enable persistent memory](https://code.claude.com/docs/en/sub-agents#enable-persistent-memory)
7. [Claude Code changelog](https://code.claude.com/docs/en/changelog)
8. [Permissions](https://code.claude.com/docs/en/permissions)
9. [Error reference: memory index is over its read limit](https://code.claude.com/docs/en/errors#memory-index-is-over-its-read-limit)
10. [Dreams](https://platform.claude.com/docs/en/managed-agents/dreams)
11. [Using agent memory](https://platform.claude.com/docs/en/managed-agents/memory)
12. [Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
13. [What Claude Tag remembers](https://claude.com/docs/claude-tag/users/memory)

**Third-party write-ups** (unofficial; most are based on the leaked v2.1.88 source, so details may have changed)

14. The Batch, [Claude Code's source code leaked](https://www.deeplearning.ai/the-batch/claude-codes-source-code-leaked-exposing-potential-future-features-kairos-and-autodream), 2026-04-03
15. DEV Community, [Notes from reading Claude Code's leaked source](https://dev.to/arasovic/notes-from-reading-claude-codes-leaked-source-4eb5)
16. Finisky Garden, [How Claude Dreams: Background Memory Defragmentation](https://finisky.github.io/en/claude-code-auto-dream), 2026-04-13
17. Mem0, [How Claude Code Memory Actually Works](https://mem0.ai/library/coding-agents/how-memory-works-in-claude-code). Mem0 sells a competing memory product.
18. Tessl, [Anthropic tests "auto dream"](https://tessl.io/blog/anthropic-tests-auto-dream-to-clean-up-claudes-memory/), 2026-03-26

## Related notes

- [[anatomy-dot-claude-folder|Anatomy of the .claude folder]]
- [[claude.code.workflow.cheatsheet.md|Claude Code workflow cheatsheet]]
- [[agent.memory.fundamentals.application.md|Agent memory fundamentals]]
- [[agent.memory.eight.memory.strategies.md|Eight memory strategies]]
- [[agnet.memory.8.frameworks.md|Eight memory frameworks]]
- [[prompt.vs.context.engineering.md|Prompt vs context engineering]]

# ECC: Harness and Loop Operation, Examples and Use Cases

Source: `affaan-m/ECC` at commit `2cf567c` (2026-12-21). Everything below comes from reading the repo (`agents/loop-operator.md`, `skills/autonomous-loops/SKILL.md`). No ECC script was run. Related docs in this folder: `ecc-agents-review.md`, `ecc-skills-review.md`, `ecc-commands-review.md`, `ecc-hooks-review.md`.

## 1. Definitions

**Harness**: everything around the model that is not the model. The tools it can call, the rules and context it sees, the hooks that gate its actions, the permissions and sandbox, and the stop conditions.

**Loop**: the cycle the harness runs. The model proposes an action, the harness executes it, the model sees the result, and the cycle repeats until a stop condition is met.

**Loop operation**: supervising a loop that runs without a human in each step. It covers starting it from an explicit pattern, checkpointing progress, detecting stalls, escalating, and resuming only after verification passes.

ECC items that deal with this (names verified in the repo):

| Kind | Name |
|---|---|
| Agent | `loop-operator` |
| Commands | `/loop-start`, `/loop-status`, `/santa-loop`, `/harness-audit` |
| Skills | `autonomous-loops` (deprecated), `continuous-agent-loop` (canonical), `loop-design-check`, `agent-harness-construction`, `autonomous-agent-harness`, `eval-harness`, `gan-style-harness`, `benchmark-optimization-loop` |

## 2. Simple example: make the failing tests pass

```
1. Observe   run `npm test`            -> 3 tests fail
2. Act       model edits src/cart.js
3. Check     run `npm test` again      -> 1 test fails
4. Repeat    model edits again         -> all pass
5. Stop      tests green, or max 5 iterations, or no progress twice
```

How each harness part serves this loop:

| Harness part | Role in the loop |
|---|---|
| Tools | Read, Edit, Bash are how the model acts |
| Rules and context | "Do not touch the test files", "follow our style" |
| Hooks | Block a dangerous command, run a linter after each edit, redact secrets |
| Stop conditions | Max iterations, budget cap, or "tests pass" |
| Operator | Notices a stuck loop and intervenes |

## 3. Use case A: overnight dependency upgrade

Goal: upgrade a library across about 20 files, unattended.

1. `/loop-start` begins in an isolated git worktree, so a bad run cannot damage `main`.
2. Each cycle edits a few files, runs build and tests, and records a checkpoint.
3. If a cycle fails, the next attempt must try something different, not repeat the same fix.
4. `loop-operator` watches the run. Per `agents/loop-operator.md`, it escalates when any of these is true:
   - no progress across two consecutive checkpoints
   - repeated failures with identical stack traces
   - cost drift outside the budget window
   - merge conflicts blocking queue advancement
5. In the morning you review a branch with passing tests, or a report of where and why it stopped.

`loop-operator` lists four checks that must hold before a loop starts:

- quality gates are active
- an eval baseline exists
- a rollback path exists
- branch or worktree isolation is configured

Its workflow: start from an explicit pattern and mode, track checkpoints, detect stalls and retry storms, pause and reduce scope when failure repeats, resume only after verification passes.

## 4. Use case B: choosing a pattern from `autonomous-loops`

The skill (`skills/autonomous-loops/SKILL.md`, 617 lines, no scripts) is a catalog of six patterns. Its header says it is kept for one release only and that `continuous-agent-loop` is canonical.

| # | Pattern | Complexity | Best for |
|---|---|---|---|
| 1 | Sequential Pipeline (`claude -p` chain) | Low | Scripted daily dev steps |
| 2 | NanoClaw REPL (`scripts/claw.js`) | Low | Interactive session that persists |
| 3 | Infinite Agentic Loop | Medium | Many parallel variations from a spec |
| 4 | Continuous Claude PR Loop | Medium | Multi-day work gated by CI |
| 5 | De-Sloppify | Add-on | Cleanup after any implement step |
| 6 | Ralphinho (RFC-driven DAG) | High | Big features, parallel units, merge queue |

### 4.1 Sequential Pipeline (the most common starting point)

```bash
set -e
claude -p "Read docs/auth-spec.md. Implement OAuth2 login in src/auth/. Write tests first."
claude -p "Cleanup pass: remove tests of language behavior and needless defensive checks. Run tests."
claude -p "Run build, lint, type check, tests. Fix failures. No new features."
claude -p "Create a conventional commit for staged changes."
```

- Each `claude -p` call is a fresh context. State travels through the filesystem.
- `set -e` stops the pipeline on the first failure.
- Models can be routed per step (for example `--model opus` for planning and review), and `--allowedTools "Read,Grep,Glob"` can make a step read-only.

### 4.2 De-Sloppify (the skill's central design idea)

Asking for TDD makes models over-test: tests of the type system, defensive checks for impossible states, leftover `console.log`. Adding "do not do X" to the implementer prompt makes the model hesitant about all testing. The skill's fix is a separate cleanup pass in a new context: let the implementer be thorough, then run a focused cleanup agent. In its words, "two focused agents outperform one constrained agent."

### 4.3 Continuous Claude PR loop (multi-day, CI-gated)

Requires the external `continuous-claude` tool, which the skill says to review before installing and never to pipe into bash. One iteration:

1. create a branch
2. run `claude -p`
3. optional reviewer pass
4. commit and open a PR
5. wait for CI
6. if CI fails, run an auto-fix pass
7. merge
8. repeat

| Mechanism | How |
|---|---|
| Limits | `--max-runs`, `--max-cost`, `--max-duration` |
| Memory across iterations | `SHARED_TASK_NOTES.md`, read at the start and updated at the end of each iteration |
| Completion | A magic phrase printed in N consecutive iterations (`--completion-threshold`) stops the loop |
| CI recovery | Fix pass retried up to `--ci-retry-max` (default 1) |

### 4.4 Ralphinho (large features, parallel units)

- An AI decomposes an RFC into work units, each with dependencies, acceptance criteria and a tier (trivial, small, medium, large). The dependencies form a DAG, and each layer runs in parallel.
- Tier sets pipeline depth: trivial is implement then test. Large is research, plan, implement, test, PRD review and code review, review-fix, final review.
- Each stage runs in its own process and context. The reviewer never wrote the code it reviews, which removes author bias.
- A merge queue rebases each unit onto main and runs tests. A unit that conflicts or fails is evicted, and its conflict diff or test output is fed back to the implementer on the next pass (up to 3 passes).
- Each unit gets its own worktree (the skill says jj/Jujutsu, not git), and state is saved to SQLite so a run can resume.

### 4.5 Decision guide from the skill

```
Single focused change?            -> Sequential Pipeline or NanoClaw
Spec exists + parallel work?      -> Ralphinho
Spec exists, no parallel work?    -> Continuous Claude
Many variations of one thing?     -> Infinite Agentic Loop
Otherwise                         -> Sequential Pipeline + De-Sloppify
```

Patterns compose. The most common pairing is Sequential Pipeline plus De-Sloppify. Any loop can add `/verify` or the `verification-loop` skill as a gate before commits.

## 5. Why the harness matters more than the loop

A loop alone is "try again". Without a harness it can burn money repeating one failure, edit the wrong files, or declare success without evidence. The harness supplies a clear goal, limited tools, objective checks (tests), isolation, and defined stop and escalation points.

Anti-patterns listed by the skill:

1. loops with no exit condition (always set a max-runs, max-cost, max-duration or completion signal)
2. no context bridge between iterations
3. retrying the same failure without feeding the error back
4. negative instructions instead of a cleanup pass
5. all agents in one context window
6. ignoring file overlap in parallel work

## 6. Portability across harnesses

| Harness | Loop support |
|---|---|
| Claude Code | Native. The loop commands, the `loop-operator` agent and the skills are all Claude-first. Patterns 1 to 5 call the `claude` CLI directly. |
| Codex | No ECC commands (see `ecc-commands-review.md`). Skills can be installed, but the `claude -p` scripts would need translating to Codex's own non-interactive mode. Not verified here. |
| Gemini, Grok | No commands. Instructions only for Gemini. Equivalent loops would have to be written by hand. |
| OpenCode | Has native command support, but loop equivalence is not verified. |

Treat the `claude -p` examples as Claude-specific templates.

## 7. Cautions

- Patterns 4 and 6 can merge to `main` with no human in the loop. Use isolation (worktree or branch), a rollback path, and quality gates before enabling them. The skill itself says human review at the work-plan stage is the highest-leverage intervention point.
- Most patterns depend on external tools (`continuous-claude`, disler's infinite-loop prompts, enitrat's Ralphinho). The skill gives credits but no pinned versions or links, so review any tool before running it.
- Pick limits first (iterations, cost, time), then write the prompt.

## 8. Not verified

- Whether `/loop-start` and `/loop-status` work as the `loop-operator` agent describes. I read the agent file, not the command bodies or any run output.
- Whether `continuous-agent-loop` (the replacement skill) changes any pattern above. It was not read for this doc.
- Any Codex, Gemini or Grok equivalent of the loop commands.
- Behavior of the external tools (`continuous-claude`, Ralphinho) beyond what the skill text claims.

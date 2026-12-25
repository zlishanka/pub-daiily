---
title: "LLM Workflows: From Automation to AI Agents"
description: What LLM workflows are, the five design patterns and when to use each, and a planner + executor example
aliases:
  - LLM workflows
  - Agentic workflows
created: 2026-01-01
updated: 2026-12-24
type: concept
tags:
  - ai-agents
  - llm
  - workflows
  - design-patterns
  - claude
---

# LLM Workflows: From Automation to AI Agents

> [!abstract] In short
> - A workflow is a set of steps that generate a desired result.
> - LLMs can replace the rule-based steps that are hard to code.
> - Start with the simplest thing that works, and add steps or agents only when you need them [3][4].

> [!info] Sources
> The original notes come from the video [1] and its code [2]. Material from Claude's docs was added on 2026-12-24 and is cited [3] to [9]. Text in quotation marks is copied from the cited page.

## 1. What is a workflow?

A set of steps that generate a desired result.

### From rules to LLMs

- Building workflows with rule-based code is hard and limited.
- A way to build more powerful automations is to use LLMs: plug them in to replace rule-based code.

The same email workflow, built both ways:

![[workflows-rule-based.jpg|600]]
*Rule-based: code categorizes and writes the emails [1]*

![[workflows-llm-based.jpg|600]]
*LLM-based: LLMs do the categorizing and writing, but the steps stay the same [1]*

### How much agency?

| Term | Meaning [1] |
|---|---|
| `Agentic workflow` | Workflow with some level of agency |
| `AI agent` | Workflow with full agency |

Anthropic draws a similar line, based on who controls the steps:

- **Workflow:** "Workflows are systems where LLMs and tools are orchestrated through predefined code paths." [3]
- **Agent:** "systems where LLMs dynamically direct their own processes and tool usage, maintaining control over how they accomplish tasks." [3]
- **In practice they mix:** "Most production systems use workflows to give agent autonomy a predictable structure." [4]

More: [[ai.agent.intro.md|AI Agent Introduction]]

## 2. Five design patterns

![[agent-llm-workflow-common-patterns.jpg|600]]
*Common workflow design patterns (from the intro video, see [[ai.agent.intro.md|AI Agent Introduction]])*

### At a glance

| Pattern | Use it when | Main tradeoff |
|---|---|---|
| **Chaining** | Steps are fixed and depend on each other | Slower: each step waits for the last |
| **Routing** | Inputs fall into distinct categories | Depends on classifying accurately |
| **Parallelization** | Subtasks are independent, or you want several opinions | Costs more, and results must be combined |
| **Orchestrator-workers** | You can't predict the subtasks | The orchestrator can become a bottleneck |
| **Evaluator-optimizer** | Quality criteria are clear and measurable | Uses more tokens and time per round |

*Summarized from [3] and [4].*

### Chaining

- **What:** "decomposes a task into a sequence of steps, where each LLM call processes the output of the previous one." [3]
- **Gate:** a check in code between steps, to confirm the process is still on track [3].
- **Example:** write marketing copy, then translate it [3].
- **Avoid when:** "a single agent can handle the entire task effectively." [4]

### Routing

- **What:** "classifies an input and directs it to a specialized followup task." [3]
- **Examples** [3]:
  - Send different types of customer-service questions to different flows
  - Send easy questions to a smaller model and hard ones to a larger one
- **Newer models:** they can often route inside a single agent loop, without a separate step [4].

### Parallelization

- **What:** LLMs "work simultaneously on a task and have their outputs aggregated programmatically." [3]
- **Two variants** [3]:
  - **Sectioning:** split a task into independent subtasks and run them in parallel
  - **Voting:** run the same task several times to get diverse outputs
- **Examples** [3]:
  - Screen a message with a guardrail while another call answers it
  - Review code for vulnerabilities with several different prompts
- **Avoid when:** "agents need cumulative context or must build on each other's work." [4]

### Orchestrator-workers

- **What:** "a central LLM dynamically breaks down tasks, delegates them to worker LLMs, and synthesizes their results." [3]
- **Difference from parallelization:** the orchestrator decides the subtasks at run time; they aren't defined in advance [3].
- **Examples** [3]:
  - Coding changes across many files
  - Searching several sources

### Evaluator-optimizer

- **What:** "one LLM call generates a response while another provides evaluation and feedback in a loop." [3]
- **Examples** [3]:
  - Critiquing and improving a literary translation
  - Searching over several rounds
- **Avoid when:** "first-attempt quality already meets your needs." [4]

More: [[ai.agent.llm.in.the.loop.md|LLM in a loop]]

### How to choose

1. **Try one agent call first.** "Can a single agent handle this task effectively? If yes, don't use workflows at all." [4]
2. **Pick the simplest pattern** that solves the problem [4].
3. **Combine only if needed.** "These patterns aren't mutually exclusive. You can nest them as complexity demands." [4]

## 3. LLMs aren't a cure-all

Strengths and weaknesses of 3 types of software [1]:

| Type | Key activity | Predictability | Flexibility | Computational complexity |
|---|---|---|---|---|
| **Code** (Software 1.0) | Writing explicit instructions via computer code | You know exactly what will happen and why | Can only do what you tell it | Lowest |
| **ML** (Software 2.0) | Curating high-quality training examples | Eh.. sort of | Can basically learn anything you teach it | Higher |
| **Prompting LLMs** (Software 3.0) | Crafting context to adapt model behavior | Good luck lol | Can do things you didn't realize | Highest! |

> [!tip] What this means for workflows
> Keep plain code for the steps that must be predictable, and use an LLM where you need flexibility.

> [!note]- Original slide
> ![[pros-cons-3-softwares.jpg|600]]

## 4. Example: Artificial Virtual Assistant (AVA)

AVA is built with the OpenAI Agents SDK. For the SDK basics, see [[ai.agent.improve.llm.with.tools.md|Improving LLM with tools]].

### System design

![[workflows-of-ava.jpg|600]]
*A planner decides whether action is needed, then an executor carries it out [1]*

1. Pass the user request to the **Planner**
2. The Planner processes the request
3. If `exec_required` is true, run the **Executor**

> [!note] Which pattern is this?
> My reading: it's **chaining with a gate**. Code runs the Planner, checks `exec_required`, and only then runs the Executor. Each step is also a small agent, because it can choose its own tools.

### Step 1: Imports

```python
# imports
from tools.functions import *
from tools.for_agents import *

from pydantic import BaseModel
from agents import Agent, Runner, ModelSettings
from dotenv import load_dotenv
import asyncio

# import environment variables from .env file
load_dotenv()
```

### Step 2: Force structured output

The Planner must return these fields, so the code can check `exec_required`.

```python
class PlannerOutput(BaseModel):
    exec_required: bool
    exec_inst: str
    user_note: str
```

> [!warning] Corrected from the earlier version of this note
> The class used to have `user_notes` and `exec_notes`, but the script reads `user_note`, which would have raised an error. It now matches the source code [2].

> [!tip] With Claude
> - Pass the same Pydantic model to `client.messages.parse()` as `output_format` [5].
> - "Check the stop reason before you parse." A refusal or the token limit can end a response early [5].

### Step 3: Create the agents

`read_dir_struct` and `read_file_contents` are tools that can be used by the planner agent. They are in `/tools/for_agents.py`.

#### Planner

```python
planner_instructions = read_instructions("ava.md") + read_instructions("planner.md")

planner_agent = Agent(
    name="Planner Agent",
    instructions=planner_instructions,
    tools=[read_dir_struct, read_file_contents],
    model_settings=ModelSettings(temperature=0.5),
    output_type=PlannerOutput,
)
```

#### Executor

```python
executor_instructions = read_instructions("ava.md") + read_instructions("executor.md")

executor_agent = Agent(
    name="Executor Agent",
    instructions=executor_instructions,
    tools=[read_dir_struct, read_file_contents, write_email_draft, overwrite_existing_file],
    model_settings=ModelSettings(temperature=0),
)
```

Only the Executor gets the tools that write anything (`write_email_draft`, `overwrite_existing_file`).

### Step 4: Run the workflow

```python
async def main():
    # read request from request.txt
    with open("request.txt", "r") as file:
        request = file.read()

    # run planner agent
    result = Runner.run_streamed(
        planner_agent,
        request,
    )
    # handle stream events
    print("--- Analyzing ---")
    await handle_stream_events(result)

    # print planner agent's output
    print()
    print("--- Planner Agent Output ---")
    print(result.final_output.user_note)
    print()

    # check if execution is required
    if result.final_output.exec_required:
        result = Runner.run_streamed(
            executor_agent,
            result.final_output.exec_inst
        )

        print("--- Executing ---")
        await handle_stream_events(result)

        print()
        print("--- Executor Agent Output ---")
        print(result.final_output)
        print()

if __name__ == "__main__":
    asyncio.run(main())
```

The full script in the repo also handles Gmail sign-in before it reads the request [2].

### Is splitting planner and executor a good idea?

Claude's docs give arguments both ways:

- **For:** a strong model can plan while cheaper models do the heavy work. In one Anthropic cookbook, workers handled 84-98% of the team's input tokens at the cheaper rate [8].
- **Against:** splitting by role, such as planner, implementer and tester, can cost more in coordination than in actual work. Anthropic recommends splitting by the context each part needs [6].
- **In AVA:** the Executor only receives `exec_inst`, not the original request. Anything the Planner leaves out is lost.

## 5. Beyond the five patterns

### Multi-agent systems

- **When to use one:** when one of these holds [6]:
  - Context from one subtask gets in the way of another
  - Independent subtasks can run in parallel
  - Specialized tools or prompts would conflict inside one agent
- **Cost:** "multi-agent implementations typically use 3-10x more tokens than single-agent approaches for equivalent tasks." [6]

Anthropic describes five ways to coordinate several agents [7]:

| Pattern | How it works |
|---|---|
| **Generator-verifier** | One agent produces, another accepts it or sends it back with feedback |
| **Orchestrator-subagent** | A lead agent plans, delegates and combines results |
| **Agent teams** | A coordinator assigns work to teammates that keep running across tasks |
| **Message bus** | Agents publish and subscribe to events through a router |
| **Shared state** | Agents read and write a shared store, with no coordinator |

The first two are close to evaluator-optimizer and orchestrator-workers above. "For most use cases, we recommend starting with orchestrator-subagent." [7]

### Dynamic workflows in Claude Code

- **What:** "A dynamic workflow is a JavaScript script that orchestrates many subagents at once." [9]
- **Difference from subagents:** with subagents, Claude decides what runs next turn by turn. Here, the script holds the plan [9].
- **Use it when:** "a task needs more agents than one conversation can coordinate", such as a codebase-wide bug sweep or a 500-file migration [9].
- **Compared with section 1:** the steps are fixed in code, but Claude writes that code for each task.

## References

**Main source**

- [1] [LLM Workflows: From Automation to AI Agents (with Python)](https://www.youtube.com/watch?v=Nm_mmRTpWLg) (video)
- [2] [GitHub code for AVA](https://github.com/ShawhinT/YouTube-Blog/tree/main/agents/2-agentic-workflows)

**Claude and Anthropic**

- [3] [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (Dec 2024): where the five patterns are defined. Anthropic notes that much of the tooling it describes has since changed.
- [4] [Agentic design patterns for AI agents](https://claude.com/resources/articles/common-workflow-patterns-for-ai-agents-and-when-to-use-them) (Mar 2026): when to use and avoid each pattern. **Best starting point.**
- [5] [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) (Claude Platform docs): make Claude's responses follow a schema.
- [6] [Multi-agent systems: when and how to use them](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them) (Jan 2026): when several agents are worth the cost.
- [7] [Multi-agent coordination patterns](https://claude.com/resources/articles/multi-agent-coordination-patterns) (Apr 2026): five coordination approaches compared.
- [8] [Orchestrator pattern: big models for planning, small models for execution](https://platform.claude.com/cookbook/managed-agents-cma-plan-big-execute-small) (Jul 2026): a worked example with cost results.
- [9] [Orchestrate subagents at scale with dynamic workflows](https://code.claude.com/docs/en/workflows) (Claude Code docs)

## Related notes

- [[ai-agents/ai-agent/README.md|AI Agent index]]
- [[ai.agent.intro.md|AI Agent Introduction]]
- [[ai.agent.improve.llm.with.tools.md|Improving LLM with tools]]
- [[ai.agent.llm.in.the.loop.md|LLM in a loop]]

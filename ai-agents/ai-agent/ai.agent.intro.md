---
title: AI Agent Introduction
description: What an AI agent is, why agents matter, the three levels of agents, and how Claude's docs describe them
aliases:
  - AI agent intro
  - What is an AI agent
created: 2026-01-01
updated: 2026-12-24
type: introduction
tags:
  - ai-agents
  - llm
  - tools
  - workflows
  - claude
---

# AI Agent Introduction

> [!abstract] In short
> An AI agent is basically a computer program that can act on its own to achieve a specific goal. They're basically a way to automate tasks and make computers more helpful.

## 1. What is an AI agent?

### Definitions

| Source | Definition |
|---|---|
| **OpenAI** | A LLM configured with instructions and `tools` |
| **Hugging Face** | System where LLM can execute more complex tasks through `planning` and using tools |
| **Anthropic** | Systems where LLMs dynamically direct their own processes and tool usage, maintaining control over how they accomplish tasks |

### 3 key features

1. **LLM** plays a central role
2. **Tools** are used to automate tasks (web search, python interpreter, email, access another specialized LLM, etc.)
3. **Autonomy**: `plan, reason, reflect`

### Where agents are used

AI agents are used in a lot of different places:

- Chatbots
- Virtual assistants
- Self-driving cars

## 2. Why agents are important

LLMs aren't enough to solve (most) real-world problems.

- **Interacting with reality (tool use)**
  - Agents need to interact with reality, whereas LLM lives in imaginationland
  - Tools can be used to automate tasks, whereas LLMs are limited to generating text
- **Test-time compute** (i.e. reasoning)

![[LLM-not-enough-solve-problem.jpg|600]]
*Two gaps: interacting with reality (tool use) and test-time compute (reasoning) [1]*

## 3. How an agent works

```mermaid
flowchart LR
    E[Environment] --> P[Perceive]
    P --> D[Decide]
    D --> A[Act]
    A --> E
```

### Perceives its environment

- AI agents can gather information about what's happening around them.
- This could be through sensors (like a physical robot) or by collecting data (like on a website).

### Makes decisions

- They use the information they've collected to figure out what to do next.
- This might involve following rules or using more complex AI techniques like machine learning.

### Takes action

- AI agents can then carry out their decisions.
- For instance, an AI agent on a website might recommend products to you based on your browsing history.

## 4. 3 levels of agents

### Level 1: LLM + Tools

An LLM is only a snapshot of its pre-training data. Tools extend it:

- **Web search:** access latest info
- **Code interpreter:** doing math, etc.
- **API calls:** e.g. YouTube, Gmail, Notion
- **Computer use:** GUI like mouse, keyboard, etc.
- **Another external model:** e.g. image generation
- **RAG:** internal knowledge base, knowledge graph, etc.
- **Memory:** conversation, chat history, etc.

More: [[ai.agent.improve.llm.with.tools.md|Improving LLM with tools]]

### Level 2: LLM Workflow

- Pre-defined sequence of steps with at least one LLM
- No longer limited to a single LLM: can have multiple LLM systems to solve more complex tasks

![[agent-workflow-example.jpg|600]]
*Example: an email workflow that filters junk, answers easy emails, and leaves hard ones for a human [1]*

#### Common design patterns

- **Chaining**
- **Routing**
- **Parallelization** (e.g. sectioning, voting)
- **Orchestrator-workers**
- **Evaluator-optimizer** (one LLM generates a response and another evaluates it)

![[agent-llm-workflow-common-patterns.jpg|600]]
*Common workflow design patterns [1]*

More: [[ai.agent.llm.workflows.md|LLM workflows]]

### Level 3: LLM in a loop

- Giving LLM real-world feedback on responses (until satisfactory)
- End-to-end reinforcement learning (RL) on real-world feedback

![[agent-llm-in-loop.jpg|600]]
*Example: a LinkedIn post writer that revises until every check passes [1]*

More: [[ai.agent.llm.in.the.loop.md|LLM in a loop]]

## 5. What Claude's docs say

> [!info] Added 2026-12-24
> This section comes from Anthropic's own pages, not from the video the rest of this note is based on. Text in quotation marks is copied from the linked page.

### Workflow vs agent

Anthropic separates the two by **who decides the next step** [2][3]:

| | Workflow | Agent |
|---|---|---|
| **Definition** [2] | "Workflows are systems where LLMs and tools are orchestrated through predefined code paths." | "systems where LLMs dynamically direct their own processes and tool usage, maintaining control over how they accomplish tasks." |
| **Who decides** | Your code | The model |
| **Best for** | Steps you can write down in advance | Open-ended tasks where the steps can't be predicted |

> [!note] How this differs from the 3 levels above
> - **Level 1 (LLM + Tools)** is close to Anthropic's "augmented LLM": "an LLM enhanced with augmentations such as retrieval, tools, and memory." [2]
> - **Level 2 (LLM Workflow)** is counted as a level of agent here, but Anthropic treats workflows as separate from agents.
> - **Level 3 (LLM in a loop)** is described here as refining a response with feedback. The LinkedIn example is closest to Anthropic's evaluator-optimizer workflow. For Anthropic, agents are "typically just LLMs using tools based on environmental feedback in a loop." [2]

### Four components of an agent

Anthropic's later definition is "an AI model that directs its own processes and tool use when accomplishing a task" [4]. It names four components:

1. **Model**
2. **Harness:** the instructions and guardrails the model operates under
3. **Tools**
4. **Environment:** where the agent runs and what it can access

Compared with the 3 key features above, this adds the harness and the environment.

### The agent loop

The Claude Agent SDK describes the loop in five steps [5]:

1. Receive prompt
2. Evaluate and respond
3. Execute tools
4. Repeat
5. Return result

- **When it ends:** "Turns continue until Claude produces output with no tool calls" [5]. You can also cap the number of turns or the budget.
- **Who runs the tools:** "The model never runs anything on its own." [6] Your application or Anthropic's servers run the tool, and the result goes back to the model.
- **In Claude Code:** the loop has three phases, "gather context, take action, and verify results" [7]. This is close to perceive → decide → act, with an explicit checking step.

### When to use an agent

- **Start simple:** "we recommend finding the simplest solution possible, and only increasing complexity when needed." [2]
- **Use an agent only for open-ended tasks**, "where Claude has to pick each next step with the tools you give it." [3]
- **Know the cost:** "An agent costs more, and its mistakes can build on each other." [3]
- **Keep control:**
  - Give the agent "ground truth" from its environment at each step, such as tool results or code execution [2]
  - Set stopping conditions, such as a maximum number of iterations [2]

## References

**Main source**

- [1] [An Introduction to AI Agents (for 2025)](https://www.youtube.com/watch?v=ZaY5_ScmiFE) (video)

**Claude and Anthropic**

- [2] [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (Dec 2024): workflows vs agents, the five workflow patterns, and design advice. Anthropic notes that much of the tooling it describes has since changed.
- [3] [One request, a workflow, or an agent](https://academy.claude.com/tutorials/one-request-a-workflow-or-an-agent) (Claude Academy): a 10-minute guide to choosing between the three. **Best starting point.**
- [4] [Trustworthy agents in practice](https://www.anthropic.com/research/trustworthy-agents) (Apr 2026): the four components and how Anthropic applies its trust principles.
- [5] [How the agent loop works](https://code.claude.com/docs/en/agent-sdk/agent-loop) (Agent SDK docs): turns, tool execution, context window, and limits.
- [6] [How tool use works](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works) (Claude Platform docs): where tools run and how results return to the model.
- [7] [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) (Claude Code docs): a real agent explained end to end.
- [8] [Agentic design patterns for AI agents](https://claude.com/resources/articles/common-workflow-patterns-for-ai-agents-and-when-to-use-them) (Mar 2026): when to use each workflow pattern.

## Related notes

- [[ai-agents/ai-agent/README.md|AI Agent index]]
- [[ai.agent.improve.llm.with.tools.md|Improving LLM with tools]]
- [[ai.agent.llm.workflows.md|LLM workflows]]
- [[ai.agent.llm.in.the.loop.md|LLM in a loop]]
- [[agent.memory.fundamentals.application.md|Agent memory fundamentals]]

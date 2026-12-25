---
title: AI Agent Index
description: Index and quick reference for the AI agent notes, covering definitions, tools, workflows, and feedback loops
aliases:
  - AI Agent index
  - AI agent notes
created: 2026-03-07
updated: 2026-12-24
type: index
tags:
  - ai-agents
  - llm
  - tools
  - workflows
  - evals
  - index
---

# AI Agent Index

Conceptual and practical notes on **AI agents**: definitions, levels (LLM + Tools, workflows, in the loop), tool use, workflow design patterns, and automated feedback with evals.

> [!info] Sources
> Each note is based on a video in the same series, and was compared with Claude's docs on 2026-12-24. References are at the end of each note.

## Reading order

| # | Note | What it covers |
|---|---|---|
| 1 | [[ai.agent.intro.md\|AI Agent Introduction]] | **Concepts first.** What an agent is, why agents matter, the three levels, and how Anthropic's definition differs |
| 2 | [[ai.agent.improve.llm.with.tools.md\|Improving LLMs with Tools]] | **Tool use in practice.** The tool loop, how to write a good tool, and a YouTube transcript agent |
| 3 | [[ai.agent.llm.workflows.md\|LLM Workflows]] | **Multi-step workflows.** Five design patterns, how to choose one, and a planner + executor example (AVA) |
| 4 | [[ai.agent.llm.in.the.loop.md\|LLM in a Loop]] | **Feedback and evals.** Three types of evals, an Upwork profile example, and reward hacking |

## Quick reference

### What is an AI agent?

A program that **acts on its own** to reach a goal, with:

- An **LLM** at the center
- **Tools** to interact with the world
- **Autonomy** (plan, reason, reflect)

Anthropic also counts the **harness** (instructions and guardrails) and the **environment** as parts of an agent. See [[ai.agent.intro.md#Four components of an agent|the four components]].

### Three levels of agents

| Level | Description |
|---|---|
| **LLM + Tools** | Single LLM with tools: search, code interpreter, APIs, computer use, RAG, memory |
| **LLM Workflow** | Predefined steps with one or more LLMs |
| **LLM in a loop** | LLM gets **real-world or automated feedback** on outputs and iterates until satisfactory (evals, RL) |

> [!note] Workflow or agent?
> Anthropic treats workflows as separate from agents. In a workflow, your code decides the next step. In an agent, the model does. See [[ai.agent.intro.md#Workflow vs agent|workflow vs agent]].

### Tool use

- **The loop:** monitor LLM output for tool calls → pause → execute the tool (code) → pass the result back to the model
- **How the model knows:**
  - **Prompting:** describe the tools in text
  - **API (fine-tuned model):** structured tool schema, and inference stops for the tool call. This is the way to use today.
- **What matters most:** a clear, detailed tool description

More: [[ai.agent.improve.llm.with.tools.md#3. How to write a good tool|How to write a good tool]]

### Workflow design patterns

| Pattern | Use it when |
|---|---|
| **Chaining** | Steps are fixed and depend on each other |
| **Routing** | Inputs fall into distinct categories |
| **Parallelization** | Subtasks are independent, or you want several opinions |
| **Orchestrator-workers** | You can't predict the subtasks |
| **Evaluator-optimizer** | Quality criteria are clear and measurable |

**Start simple:** try a single agent call first, and add a pattern only if that falls short.

More: [[ai.agent.llm.workflows.md#How to choose|How to choose a pattern]]

### Eval types for an LLM in a loop

| Type | Examples |
|---|---|
| **Rule-based** | Binary: error raised, format, contains. Continuous: length, faithfulness, ROUGE/BLEU, readability |
| **LLM-based** | Judge LLMs for flexible assessment and improvement guidance |
| **Real-world** | CTR, conversions, user satisfaction (needs data integration) |

**Watch out for reward hacking:** the score goes up but the result doesn't get better.

More: [[ai.agent.llm.in.the.loop.md#How to reduce it|How to reduce reward hacking]]

## Best Claude pages to start with

- **Agents:** [One request, a workflow, or an agent](https://academy.claude.com/tutorials/one-request-a-workflow-or-an-agent)
- **Tools:** [How tool use works](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works)
- **Workflows:** [Agentic design patterns for AI agents](https://claude.com/resources/articles/common-workflow-patterns-for-ai-agents-and-when-to-use-them)
- **Evals:** [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

## Related notes

- [[agent.memory.fundamentals.application.md|Agent memory fundamentals]]
- [[agent.memory.eight.memory.strategies.md|Eight memory strategies]]
- [[agnet.memory.8.frameworks.md|Eight memory frameworks]]

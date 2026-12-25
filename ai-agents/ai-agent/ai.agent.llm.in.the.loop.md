---
title: "LLM in a Loop: Automate Feedback with Evals"
description: How to improve LLM output with automated feedback loops, the types of evals, and an Upwork profile example
aliases:
  - LLM in a loop
  - Automated evals
created: 2026-01-01
updated: 2026-12-24
type: concept
tags:
  - ai-agents
  - llm
  - evals
  - feedback-loop
  - claude
---

# LLM in a Loop: Automate Feedback with Evals

> [!abstract] In short
> - How to improve LLM systems with automated feedback loops: generate, evaluate, give feedback, repeat.
> - The loop is only as good as its evals. Be careful what you optimize for.

> [!info] Sources
> The original notes come from the video [1] and its code [2]. Material from Claude's docs was added on 2026-12-24 and is cited [3] to [8]. Text in quotation marks is copied from the cited page.

## 1. Why feedback loops?

### Refining LLM responses by hand

Trial and error is powerful, and feedback is what drives it. For example, asking ChatGPT to rewrite my resume:

1. **Feedback 1:** `Can you use stronger action words for each bullet point?`
2. **Feedback 2:** `Please compress to one page. Limit bullets to 2-3 max.`
3. **Feedback 3:** `Can you format this to markdown?`
4. **Result:** the final version of the resume

It's an iterative process, but a human has to give every piece of feedback.

### Automating the feedback

Automatically providing feedback to an LLM improves its outputs without a human in the loop.

```mermaid
flowchart LR
    G[Generate] --> E{Evaluate}
    E -->|Any fail| F[Give feedback]
    F --> G
    E -->|All pass| D[Done]
```

Examples:

- **Coding agent:** generates code, then runs unit tests to get feedback
- Argument writer
- Video idea generator
- Twitter agent

> [!note] Anthropic's name for this
> This is the **evaluator-optimizer** pattern: "one LLM call generates a response while another provides evaluation and feedback in a loop." [3] It works best with clear evaluation criteria. In the Upwork example below, plain code does the evaluating instead of a second LLM.

## 2. Three types of automated evals

> [!important] Key task
> Pick evals that correlate with the desired outcome.

### At a glance

| Type | Good for | Limitation |
|---|---|---|
| **1. Rule-based** | Anything simple code can check | Some tests cannot be built with code |
| **2. LLM-based** | Flexible assessments, and guidance on how to improve | Aligning the LLM judge with the desired result |
| **3. Real-world data** | Feedback on what actually happened | Data integration may not be available |

### Type 1: Rule-based

Tests and metrics that can be built with simple code.

- **Binary rules:**
  - Error raised
  - Proper format? (linter)
  - Contains
  - Correct answer
- **Continuous rules:**
  - Length
  - Faithfulness
  - NLP metrics: ROUGE, BLEU
  - Readability score, etc.

> [!note] About faithfulness
> My comment: simple code can only approximate it, for example by word overlap. Checking whether a text is really faithful to its source usually needs an LLM judge or a person.

### Type 2: LLM-based

Flexible assessments with `Judge LLMs`. Claude's docs give these tips:

- **Write a detailed rubric**, and grade each part separately [4][5].
- **Ask for a clear verdict**, such as "correct" or "incorrect", or a score from 1 to 5 [5].
- **Let the judge think first**, by using a model with thinking on [5].
- **Give it a way out**, such as answering "Unknown" when it doesn't have enough information [4].
- **Use a different model** from the one that wrote the output [5].
- **Check it against human experts** before you trust it [4].

### Type 3: Real-world data

Giving the LLM real-world feedback:

- CTR (click-through rate)
- Conversions
- User satisfaction

### How Anthropic groups them

Anthropic's three grader types are slightly different [4]:

| Grader | Strengths | Weaknesses |
|---|---|---|
| **Code-based** | Fast, cheap, objective, easy to debug | Brittle, misses nuance |
| **Model-based** | Flexible, handles open-ended output | Varies between runs, costs more, needs calibrating |
| **Human** | Best quality, used to calibrate the model graders | Slow and expensive |

- **Human grading** isn't in the three types above, because those are the automated ones.
- **Real-world data** is covered separately by Anthropic, as production monitoring, A/B tests and user feedback. It complements evals you run before launch [4].

## 3. Example: refining an Upwork profile in a loop

### Step 1: Imports

```python
from openai import OpenAI
from dotenv import load_dotenv
import os

from functions import *
# import sk from .env file
load_dotenv()

# connect to openai API
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
```

### Step 2: Instructions (developer message)

Both the instructions and the examples are in the `/context/` folder, in markdown format.

```python
# read existing profile text
instructions = read_context("instructions.txt")
# read examples
example = read_context("example.txt")

# define instructions
instructions = f"""{instructions}

---

## Here's an example"
{example}

----

## Important Guidelines:
- Profiles should be written in **PLAIN TEXT** (NOT markdown)

----
"""
```

### Step 3: Initial prompt

```python
# read current profile
background = read_context("background.txt")
# define customer
customer = "Founders and CXOs of small to medium sized business, seeking guidance with AI use cases"
prompt = f"""### 📄 Upwork Profile Rewrite Task

Below is a freelancer's background, your task is to rewrite it based on high-converting Upwork profile best practices. Their ideal customer avatar is: {customer}.

----

{background}

----
"""
```

### Step 4: Define the evals

All four are rule-based:

| Eval | What it checks | Passes when |
|---|---|---|
| `word_count_eval()` | Word count | Between 300 and 800 |
| `client_focus_eval()` | Occurrences of "you" and "your" | 5 or more |
| `social_proof_eval()` | "$" amounts (using regex) or client quotes | Either is found |
| `readability_eval()` | Flesch-Kincaid grade level | 9th grade or less |

> [!warning] Corrected from the earlier version of this note
> The readability limit was listed as 12th grade. The code uses 9th grade, both in the check and in the feedback it writes [2].

### Step 5: Run the loop

1. Rewrite the profile
2. Evaluate the new profile
3. Craft a new prompt with feedback
4. Check if all tests passed
5. If not, repeat from step 1
6. If all tests passed, stop the loop

It also stops after 5 tries (`max_iter`). Intermediate results are stored in the `/profiles` folder.

```python
all_passed = False
counter = 0
max_iter = 5

while not all_passed and counter < max_iter:

    # rewrite profile
    new_profile = rewrite_profile(instructions, prompt, client)
    write_profile(new_profile, f"profile-{counter}.txt")

    # evaluate new profile
    results = run_all_evals(new_profile)
    print(results)

    # craft new prompt with feedback
    prompt = generate_eval_report(new_profile)

    # check if all tests passed
    all_passed = all(results.values())

    # update counter
    counter += 1
```

### Step 6: Read the results

```text
{'word_count': True, 'client_focus': True, 'social_proof': True, 'readability': False}
{'word_count': False, 'client_focus': True, 'social_proof': True, 'readability': False}
{'word_count': True, 'client_focus': True, 'social_proof': True, 'readability': False}
{'word_count': True, 'client_focus': True, 'social_proof': True, 'readability': False}
{'word_count': True, 'client_focus': True, 'social_proof': True, 'readability': True}
```

- Readability was the hardest to pass, and only passed on the fifth and last try.
- Fixing one thing can break another: the word count failed on the second try.

### Weak spots in this example

These are my own observations from reading the code [2]:

- **"your" is counted twice.** The code counts "you" and "your" separately, and "you" is also inside "your". So three uses of "your" score 6 and pass. A fix:

  ```python
  len(re.findall(r"\b(?:you|your)\b", text.lower()))
  ```

- **The quote check is loose.** Any quotation mark counts as a client quote.
- **The instructions conflict.** The system message asks for plain text, but the feedback prompt asks for markdown.
- **Context gets lost.** After the first try, the prompt has the current profile but not the original background or target customer.
- **It can end on a failed version.** If the tries run out, `new_profile` is just the last one, not the best one.

## 4. Limitations: reward hacking

- **What it is (at test time):** maximizing positive feedback without improving the results
- **Example:** a Twitter agent's tweets become more engaging based on feedback from the counters, but also more toxic!
- **Key point:** be careful what you optimize for

![[reward-hacking-positive-feedback.jpg|450]]
*The model learns to get the check mark, not to do the job well [1]*

![[reward-hacking-twitter-agent.jpg|450]]
*A writer that only sees engagement numbers [1]*

> [!note] Test time vs training time
> Anthropic uses the term mainly for **training**: if training rewards a loophole, "the model learns that the workaround pays off and may then apply it elsewhere." [6] In this note the model itself isn't retrained. Only its output drifts, because each new prompt pushes it toward the score.

### How to reduce it

- **Make evals hard to cheat:** "passing genuinely requires solving the problem rather than exploiting unintended loopholes." [4]
- **Test both sides:** check that a behavior happens when it should, and doesn't when it shouldn't. "One-sided evals create one-sided optimization." [4]
- **Grade the result, not the steps:** "it’s often better to grade what the agent produced, not the path it took." [4]
- **Read the outputs yourself:** "You won't know if your graders are working well unless you read the transcripts and grades from many trials." [4]
- **For the Twitter agent:** add a toxicity check next to the engagement score (my suggestion).

## 5. Built-in loops in Claude

You don't always have to write the loop yourself.

| | `/goal` in Claude Code [7] | Outcomes in Managed Agents (beta) [8] |
|---|---|---|
| **You provide** | A completion condition | A rubric in markdown |
| **Who checks** | A small, fast model, after each turn | A grader with its own context window |
| **On failure** | Claude keeps working | The agent gets the grader's feedback and tries again |
| **Limit** | Add one, such as "or stop after 20 turns" | `max_iterations`: 3 by default, 20 at most |

- **Both separate the checker from the worker.** Anthropic's reason is "to avoid being influenced by the main agent’s implementation choices." [8]
- **`/goal` only judges what's in the conversation.** It doesn't run commands or read files, so ask for proof such as "`npm test` exits 0" [7].
- **Be specific in a rubric.** "vague criteria produce noisy evaluations." [8]

## References

**Main source**

- [1] [LLM in a loop](https://www.youtube.com/watch?v=6VcXukJuGA0) (video)
- [2] [GitHub code](https://github.com/ShawhinT/YouTube-Blog/tree/main/agents/3-llm-loop)

**Claude and Anthropic**

- [3] [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (Dec 2024): the evaluator-optimizer pattern
- [4] [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) (Jan 2026): grader types and how to build evals you can trust. **Best starting point.**
- [5] [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) (Claude Platform docs): grading methods with code examples
- [6] [Investigating unintended model actions](https://www.anthropic.com/research/investigating-unintended-model-actions): includes Anthropic's description of reward hacking
- [7] [Keep Claude working toward a goal](https://code.claude.com/docs/en/goal) (Claude Code docs): the `/goal` command
- [8] [Define outcomes](https://platform.claude.com/docs/en/managed-agents/define-outcomes) (Managed Agents docs, beta): rubric-based loops

## Related notes

- [[ai-agents/ai-agent/README.md|AI Agent index]]
- [[ai.agent.intro.md|AI Agent Introduction]]
- [[ai.agent.improve.llm.with.tools.md|Improving LLMs with Tools]]
- [[ai.agent.llm.workflows.md|LLM workflows]]

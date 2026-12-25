---
title: Improving LLMs with Tools
description: How tool use works, how to write good tools, and a YouTube transcript agent built with OpenAI's Agents SDK
aliases:
  - Improving LLM with tools
  - Tool use
created: 2026-01-01
updated: 2026-12-24
type: concept
tags:
  - ai-agents
  - llm
  - tools
  - openai-agents-sdk
  - claude
---

# Improving LLMs with Tools

> [!abstract] In short
> - The model asks for a tool, your code runs it, and the result goes back to the model.
> - A clear tool description matters more than anything else you can tune [5].
> - Example: a YouTube transcript agent built with OpenAI's Agents SDK.

> [!info] Sources
> The original notes come from the video [1] and its code [2]. Material from Claude's docs was added on 2026-12-24 and is cited [4] to [7]. Text in quotation marks is copied from the cited page.

## 1. AI agents: a new way of thinking about software

| Traditional software | AI agents |
|---|---|
| Inflexible | Flexible |
| Big investment | Simple design |
| Long tail issues: every case needs its own path | One LLM handles many cases with a few tools |

![[traditional-software-vs-ai-agent.jpg|600]]
*Customer support as a decision tree, and as an LLM with document search and a human to hand off to [1]*

## 2. How does tool use work?

### The loop

Tool use means wrapping an LLM with some code that will:

1. **Monitor** the LLM output for tool calls
2. **Pause** generation and execute the tool call (with code)
3. **Capture** the response and pass it back to the model

```mermaid
sequenceDiagram
    participant U as User
    participant C as Your code
    participant M as Model
    U->>C: What's the weather in Dallas?
    C->>M: Question + tool list
    M->>C: Call get_weather("Dallas")
    C->>C: Run get_weather
    C->>M: 72°F and sunny
    M->>C: Final answer
    C->>U: It's 72°F and sunny in Dallas
```

> [!note]- Original slide: the raw messages
> ![[llm-tool-call-example.jpg|500]]

"The model never runs anything on its own." [4]

### The same loop in Claude's API

| Step | In Claude's API [4] |
|---|---|
| Send the tool list | `tools` array in the request |
| Model asks for a tool | Response with `stop_reason: "tool_use"` and one or more `tool_use` blocks |
| Return the result | `tool_result` blocks in the next request |
| Repeat | While `stop_reason` is `"tool_use"` |
| Stop | `"end_turn"`, `"max_tokens"`, `"stop_sequence"` or `"refusal"` |

**Who runs the tool** [4]:

- **Client tools:** your app runs them. These are your own functions, plus ones like `bash` and `text_editor`.
- **Server tools:** Anthropic runs them, such as `web_search`, `web_fetch` and `code_execution`.

### How do LLMs know how to do tool calls?

| | Prompting the model | Fine-tuned model via API |
|---|---|---|
| **How** | Simply describe the tools in the prompt | Use a JSON-like input template |
| **Spotting a call** | Continuously monitor the output for `</tool_call>` | The API stops inference for the tool call |
| **Tradeoff** | No training needed | Fine-tuning requires significantly more data than prompting |

#### Prompting

![[llm-tool-call-prompting.jpg|450]]
*Tools described in the system message [1]*

#### API

![[llm-tool-call-api.jpg|500]]
*A tool described with a JSON schema, in OpenAI's format [1]*

> [!tip] Use the API way today
> - You don't do the fine-tuning yourself. The provider has already trained the model for tool calls.
> - Claude's docs warn against parsing text for decisions: "if you’re writing a regex to extract a decision from model output, that decision should have been a tool call." [4]

### When to use a tool

- **Use one for** [4]:
  - Actions with side effects
  - Fresh or external data
  - Output that must have a fixed shape
  - Calling existing systems
- **Skip it when** [4]:
  - The model can answer from its training, such as a summary or translation
  - The extra round trip would take longer than the answer is worth

## 3. How to write a good tool

### The definition

A Claude tool has three main fields, plus an optional one [5]:

- **`name`**
- **`description`:** what it does, when to use it and how it behaves
- **`input_schema`:** the parameters, as JSON Schema
- **`input_examples`** (optional): sample inputs, useful for complex parameters

### The description matters most

"This is by far the most important factor in tool performance." [5]

- "Aim for at least 3–4 sentences for each tool description, more if the tool is complex." [5]
- Say when to use it, what each parameter means, and what it does **not** return [5].

### Design tips

- **Fewer, broader tools:** "More tools don’t always lead to better outcomes." [7] Don't just wrap every API endpoint.
- **Clear names:** prefix by service, such as `github_list_prs` [5].
- **Useful results only:** return what the model needs, such as a name instead of a UUID [7].
- **Helpful errors:** say what to fix, not just an error code or traceback [7].
- **Test them:** run realistic tasks with a checkable outcome, and track errors, tool calls and tokens [7].

### Controlling tool calls

- **`tool_choice`:** `auto` (the default), `any`, `tool` or `none` [5].
- **Limit:** recent Claude models, including Opus 5.6 and Sonnet 5.6, return an error for `any` and `tool` [5].

## 4. Example: YouTube transcript agent (OpenAI Agents SDK)

OpenAI defines **agents** as: "Agents are the core building block in your apps. An agent is a large language model (LLM) configured with instructions and tools."

There are three steps: import, define the tool, create the agent.

### Step 1: Imports and instructions

```python
# imports
from youtube_transcript_api import YouTubeTranscriptApi
import re
from agents import Agent, function_tool, Runner, ItemHelpers, RunContextWrapper
from openai.types.responses import ResponseTextDeltaEvent
from dotenv import load_dotenv
import asyncio

# import environment variables from .env file
load_dotenv()

# define instructions
instructions = "You provide help with tasks related to YouTube videos."
```

### Step 2: Define the tool

The `@function_tool` decorator turns a normal Python function into a tool.

```python
@function_tool
def fetch_youtube_transcript(url: str) -> str:
    """
    Extract transcript with timestamps from a YouTube video URL and format it for LLM consumption

    Args:
        url (str): YouTube video URL

    Returns:
        str: Formatted transcript with timestamps, where each entry is on a new line
             in the format: "[MM:SS] Text"
    """
    # Extract video ID from URL
    video_id_pattern = r'(?:v=|\/)([0-9A-Za-z_-]{11}).*'
    video_id_match = re.search(video_id_pattern, url)

    if not video_id_match:
        raise ValueError("Invalid YouTube URL")

    video_id = video_id_match.group(1)

    try:
        # youtube-transcript-api 1.0 and later
        transcript = YouTubeTranscriptApi().fetch(video_id).to_raw_data()

        # Format each entry with timestamp and text
        formatted_entries = []
        for entry in transcript:
            # Convert seconds to MM:SS format
            minutes = int(entry['start'] // 60)
            seconds = int(entry['start'] % 60)
            timestamp = f"[{minutes:02d}:{seconds:02d}]"

            formatted_entry = f"{timestamp} {entry['text']}"
            formatted_entries.append(formatted_entry)

        # Join all entries with newlines
        return "\n".join(formatted_entries)

    except Exception as e:
        raise Exception(f"Error fetching transcript: {str(e)}")
```

> [!warning] Updated for the current library
> The original code called `YouTubeTranscriptApi.get_transcript(video_id)`. That method was removed in version 1.2.0 (July 2025) [3], so the code failed with a fresh install. The repo [2] still has the old call.

### Step 3: Create the agent

```python
agent = Agent(
    name="YouTube Transcript Agent",
    instructions=instructions,
    tools=[fetch_youtube_transcript],
)
```

The full script in the repo adds a chat loop that streams the agent's replies [2].

## 5. The same idea with Claude

Claude's Python SDK has a **tool runner** (in beta) that works much like the example above. "The tool runner handles the agentic loop, error wrapping, and type safety so you don’t have to." [6]

```python
import json
from anthropic import Anthropic, beta_tool

client = Anthropic()


@beta_tool
def get_weather(location: str, unit: str = "fahrenheit") -> str:
    """Get the current weather in a given location.

    Args:
        location: The city and state, e.g. San Francisco, CA
        unit: Temperature unit, either 'celsius' or 'fahrenheit'
    """
    return json.dumps({"temperature": "20°C", "condition": "Sunny"})


runner = client.beta.messages.tool_runner(
    model="claude-opus-5-6",
    max_tokens=1024,
    tools=[get_weather],
    messages=[{"role": "user", "content": "What's the weather like in Paris?"}],
)
for message in runner:
    print(message)
```

*Shortened from the example in [6].*

| | OpenAI Agents SDK | Claude tool runner |
|---|---|---|
| **Mark a function as a tool** | `@function_tool` | `@beta_tool` |
| **Run the loop** | `Runner.run_streamed(...)` | `client.beta.messages.tool_runner(...)` |

**Write the loop yourself** when you need human approval, custom logging or conditional execution [6].

## 6. What's next

- Balancing predictability and capability: [[ai.agent.llm.workflows.md|LLM workflows]]

## References

**Main source**

- [1] [How to Improve LLMs with Tools](https://www.youtube.com/watch?v=-BUs1CPHKfU) (video)
- [2] [GitHub code example](https://github.com/ShawhinT/YouTube-Blog/tree/main/agents/1-tool_use)
- [3] [youtube-transcript-api 1.2.0 release notes](https://github.com/jdepoix/youtube-transcript-api/releases/tag/v1.2.0): the removed method and how to migrate

**Claude and Anthropic**

- [4] [How tool use works](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works): the loop, client and server tools, and when to use them. **Best starting point.**
- [5] [Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools): tool fields, descriptions and `tool_choice`
- [6] [Tool runner (SDK)](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner): let the SDK run the loop
- [7] [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) (Sep 2025): design principles and how to test tools

## Related notes

- [[ai-agents/ai-agent/README.md|AI Agent index]]
- [[ai.agent.intro.md|AI Agent Introduction]]
- [[ai.agent.llm.workflows.md|LLM workflows]]
- [[ai.agent.llm.in.the.loop.md|LLM in a loop]]

---
title: "Claude Code MCP Server Guide"
description: How to add, scope, secure, and troubleshoot MCP servers in Claude Code, checked against the current docs and CLI
aliases:
  - Claude Code MCP
  - MCP server guide
created: 2026-04-02
updated: 2026-12-25
type: guide
tags:
  - claude-code
  - mcp
  - configuration
  - security
  - claude
---

# Claude Code MCP Server Guide

> [!abstract] In short
> - MCP (Model Context Protocol) servers connect Claude Code to outside tools and data.
> - Add one with `claude mcp add`, choose a **scope**, then check it with `/mcp`.
> - Keep secrets out of config files: refer to them as `${VAR}`.

> [!info] Sources
> I checked the original notes against Anthropic's docs on 2026-12-25, cited [1] to [4]. Items marked 🧪 I tested with Claude Code 2.1.358, using a throwaway config folder and a fake token. Section 10 lists what I corrected.

## 1. How servers load

- **Your own servers** (local and user scope) connect when a session starts.
- **Project servers** from `.mcp.json` need your approval first in interactive sessions [1].
- **Tools load on demand.** At startup Claude sees only tool names and server instructions, so extra servers cost little context [1].
- **claude.ai connectors** also appear if you sign in with a claude.ai subscription [1].

> [!warning] Only connect servers you trust
> A server that fetches outside content can expose you to prompt injection [1]. Anthropic reviews the connectors in its directory but "doesn't security-audit or manage any MCP server" [2].

## 2. Transport types

| Transport | Use for | Notes |
|---|---|---|
| `http` | Remote services | Recommended |
| `stdio` | Local tools and scripts | Runs as a process on your machine |
| `sse` | Older remote services | Deprecated |
| `ws` | Remote servers that hold a connection open | Only through JSON config, no OAuth |

- `claude mcp add` uses `stdio` if you leave out `--transport` 🧪.
- For an SSE-only service, try `--transport http` first. Claude Code switches to SSE by itself (v2.1.265 or later) [1].

## 3. Adding servers

### HTTP (remote)

```bash
claude mcp add --transport http <name> <url>

# Sign in through the browser afterwards
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
claude mcp add --transport http notion https://mcp.notion.com/mcp

# Token in a header (single quotes keep the variable name)
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header 'Authorization: Bearer ${GITHUB_PAT}'
```

### Stdio (local)

```bash
claude mcp add --transport stdio <name> -- <command> [args...]

# PostgreSQL, with a read-only database user
claude mcp add --transport stdio db -- npx -y @bytebase/dbhub \
  --dsn "postgresql://readonly:pass@localhost:5432/mydb"

# Filesystem
claude mcp add --transport stdio filesystem -- \
  npx -y @modelcontextprotocol/server-filesystem /path/to/dir

# Playwright (browser automation)
claude mcp add --transport stdio playwright -- npx -y @playwright/mcp@latest

# With environment variables
claude mcp add --transport stdio myserver \
  --env API_KEY=secret \
  --env DEBUG=true \
  -- ./my-server
```

> [!note] Flag order
> - Everything after `--` goes to the server, so put Claude's own flags before it [1].
> - Flags can come before or after the server name 🧪.
> - Don't put the name **directly after** `--env KEY=value`. The CLI reads the name as another variable and fails 🧪.

### From JSON

```bash
claude mcp add-json <name> '<json>'

# HTTP
claude mcp add-json weather '{"type":"http","url":"https://api.weather.com/mcp","headers":{"Authorization":"Bearer ${WEATHER_TOKEN}"}}'

# Stdio
claude mcp add-json localdb '{"type":"stdio","command":"npx","args":["-y","@bytebase/dbhub"],"env":{"DSN":"${DATABASE_URL}"}}'

# WebSocket
claude mcp add-json socket '{"type":"ws","url":"wss://mcp.example.com/socket","headers":{"Authorization":"Bearer ${WS_TOKEN}"}}'
```

An entry with a `url` must also have a `type`. Without one, Claude Code treats it as a stdio server and skips it [1].

### From other places

| Source | How |
|---|---|
| Claude Desktop | `claude mcp add-from-claude-desktop` (macOS and WSL only) [1] |
| claude.ai | Add it at [claude.ai/customize/connectors](https://claude.ai/customize/connectors); it then shows up in `/mcp` [1] |
| Another client's `mcpServers` block | Pass the inner object to `claude mcp add-json` [1] |

## 4. Scopes

| Scope | Flag | Stored in | Loads in | Shared? |
|---|---|---|---|---|
| **Local** (default) | `--scope local` | `~/.claude.json`, under the project path | This project | No |
| **Project** | `--scope project` | `.mcp.json` in the project root | This project | Yes, through git |
| **User** | `--scope user` | `~/.claude.json` | All your projects | No |

```bash
# Private to you, this project only
claude mcp add --scope local --transport http sentry https://mcp.sentry.dev/mcp

# Shared with the team
claude mcp add --scope project --transport http sentry https://mcp.sentry.dev/mcp

# Private to you, every project
claude mcp add --scope user --transport http sentry https://mcp.sentry.dev/mcp
```

### When names clash

The order is Local, Project, User, plugins, then claude.ai connectors [1]. The winning entry is used whole; fields are never mixed between scopes [1].

### Approving project servers

- Claude Code asks before using servers from `.mcp.json`. To be asked again, run `claude mcp reset-project-choices` [1].
- **No prompt in `claude -p` runs:** project servers load without asking [1]. To keep one out, list it in `disabledMcpjsonServers`.

## 5. Project `.mcp.json`

Commit this file to share servers with your team:

```json
{
  "mcpServers": {
    "sentry": {
      "type": "http",
      "url": "https://mcp.sentry.dev/mcp"
    },
    "localdb": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@bytebase/dbhub", "--dsn", "${DATABASE_URL}"]
    }
  }
}
```

### Variables

| Form | Result [1] |
|---|---|
| `${VAR}` | The value of `VAR` |
| `${VAR:-default}` | The value of `VAR`, or `default` if it is not set |

- They work in `command`, `args`, `env`, `url`, and `headers` [1].
- If `VAR` is missing and has no default, you get a warning and the text `${VAR}` is used as is [1].
- Some credential names, such as `ANTHROPIC_API_KEY` and `NPM_TOKEN`, are read as **empty** in a remote server's `url` and `headers`. This stops a project file from sending your credentials away. Copy the value to a variable with your own name instead [1].

## 6. Auth and secrets

| Method | Best for |
|---|---|
| **OAuth** in the browser | Services that support it, such as Notion and Sentry |
| **`--header`** with a token | HTTP servers that take an API key, such as GitHub |
| **`--env`** | Local stdio servers |
| **`headersHelper`** | Short-lived tokens created by a script [1] |

### OAuth

```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp

claude mcp login notion    # sign in from your shell
claude mcp logout notion   # clear the saved login
```

You can also sign in from `/mcp` inside a session. `claude -p` can't open the sign-in page, so sign in beforehand [1].

### Keeping tokens out of config files

> [!warning] Quotes decide whether your token is saved
> 🧪 With **double quotes**, your shell fills in the token first, and `~/.claude.json` stores the real value in plain text. With **single quotes**, it stores only `${MY_TOKEN}`.

```bash
# Saves the real token
claude mcp add --transport http myapi https://api.example.com/mcp \
  --header "Authorization: Bearer $MY_TOKEN"

# Saves only the variable name
claude mcp add --transport http myapi https://api.example.com/mcp \
  --header 'Authorization: Bearer ${MY_TOKEN}'
```

- `--env API_KEY=abc123` also saves the value in plain text 🧪.
- 🧪 The single-quote form works from your personal config too: a local test server received the real value.
- `MY_TOKEN` must be set in the shell where you start Claude Code. Export it from your profile (`.zshrc` or `.bashrc`).
- Never commit a real token in `.mcp.json`.

## 7. Managing servers

```bash
claude mcp list                    # all servers and their status
claude mcp get <name>              # details for one server
claude mcp remove <name>           # remove a server
claude mcp reset-project-choices   # ask again about .mcp.json servers
```

Inside a session, `/mcp` shows status, signs you in, and turns servers on or off.

### Reading the status

| Status | What to do [1] |
|---|---|
| `✔ Connected` | Nothing |
| `! Needs authentication` | Sign in with `/mcp` or `claude mcp login` |
| `✘ Failed to connect` | Run `claude mcp get <name>` for the error; check the URL, command, or token |
| `⏸ Pending approval` | Run `claude` in the project and approve the server |
| `⊘ Disabled for this project` | Turn it back on in `/mcp` |

> [!tip] Server missing from the list?
> You may have added it with the default **local** scope from another project. Add it again here, or use `--scope user` [3].

## 8. Limits and tuning

| Variable | What it sets | Default |
|---|---|---|
| `MCP_TIMEOUT` | Server startup time, in ms | 30,000 [4] |
| `MCP_TOOL_TIMEOUT` | Time for one tool call, in ms | About 28 hours [4] |
| `MAX_MCP_OUTPUT_TOKENS` | Largest tool result, in tokens | 25,000 [4] |
| `ENABLE_TOOL_SEARCH` | Load tools on demand | On [4] |

```bash
MCP_TIMEOUT=60000 claude             # wait longer for slow servers
MAX_MCP_OUTPUT_TOKENS=50000 claude   # allow larger results
```

- **Large results:** anything over the limit is saved to a file, and Claude reads it from there [1].
- **Slow calls:** on HTTP and SSE servers, each request also times out after 60 seconds. Raise `MCP_TOOL_TIMEOUT` above `60000` to extend that [4].
- **Always-needed tools:** set `"alwaysLoad": true` on a server to load its tools at startup [1].

## 9. Quick reference

### Common servers

| Server | Command | Sign-in |
|---|---|---|
| Sentry | `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp` | OAuth |
| Notion | `claude mcp add --transport http notion https://mcp.notion.com/mcp` | OAuth |
| GitHub | `claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header 'Authorization: Bearer ${GITHUB_PAT}'` | Personal access token [1] |
| PostgreSQL | `claude mcp add --transport stdio db -- npx -y @bytebase/dbhub --dsn "postgresql://..."` | In the connection string |
| Filesystem | `claude mcp add --transport stdio fs -- npx -y @modelcontextprotocol/server-filesystem /path` | None |
| Playwright | `claude mcp add --transport stdio playwright -- npx -y @playwright/mcp@latest` | None |

For more, browse the [Anthropic Directory](https://claude.ai/directory). To write your own server, see the MCP project's guide [5].

### Command shape

```text
claude mcp add [--transport http|sse|stdio] [--scope local|project|user]
               [--header "K: V"] <name> <url>

claude mcp add [--env K=V] [--transport stdio] [--scope ...] <name> -- <command> [args...]
```

### For organizations

Admins can fix the set of servers with `managed-mcp.json`, or allow and block servers with `allowedMcpServers` and `deniedMcpServers` [2].

## 10. What I corrected

| Original note | Now |
|---|---|
| Servers load automatically on every startup | Project servers need approval first; tools load on demand [1] |
| All flags must come before the server name | Either side works, except a name directly after `--env` 🧪 |
| `MAX_MCP_OUTPUT_TOKENS` defaults to 10,000 | The default is 25,000; 10,000 is where a warning appears [1] |
| `MCP_TIMEOUT` default "varies" | 30 seconds [4]. The old example of 10,000 made it shorter |
| GitHub uses browser OAuth | The docs use a personal access token in a header [1] |
| `--header "... $MY_TOKEN"` | Saves the real token; single quotes avoid that 🧪 |
| Three transports | `ws` was missing [1] |

**Checked on 2026-12-25:** the Sentry, Notion, and GitHub addresses respond and ask for a login, and the three npm packages are still published. I didn't connect to any of these servers.

## References

Anthropic documentation, read 2026-12-25:

1. [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)
2. [Control MCP server access for your organization](https://code.claude.com/docs/en/managed-mcp)
3. [MCP quickstart: troubleshooting](https://code.claude.com/docs/en/mcp-quickstart#troubleshooting)
4. [Environment variables](https://code.claude.com/docs/en/env-vars)
5. [Build an MCP server](https://modelcontextprotocol.io/docs/develop/build-server), from the MCP project, if you want to write your own

## Related notes

- [[anatomy-dot-claude-folder|Anatomy of the .claude folder]]
- [[Claude.Code.Memory.Architecture.Explained.md|Claude Code memory explained]]
- [[mcp-basics|MCP basics]]
- [[mcp-example|Building an MCP server]]
- [[fastly.mcp.server.md|Fastly MCP server]]

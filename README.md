# Winly MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-getwinly-winly-mcp-11cec728/badge.svg)](https://www.tensorblock.co/mcp/servers/github-getwinly-winly-mcp-11cec728)

The Winly MCP server connects your Instagram and Facebook DM inbox to any MCP-compatible AI agent, like Claude, ChatGPT, Cursor or Claude Code.

Winly is the AI-Powered CRM for Social Selling Teams. This repository holds the public docs, the registry entry, and the agent plugin package for the Winly MCP server. The server itself is closed source and hosted by Winly.

## What your agent can do

Your agent can read chats, search contacts, tag leads, set a stage and owner, add notes, reply to comments on your posts and pull reports like speed to lead and response rate. It can also send the replies you ask it to.

Built on Meta's official API.

## What this plugin calls

This plugin points at Winly's hosted MCP server. Every tool call goes to `https://app.sbccrm.com/bld/api/mcp`. The agent can send DM replies the user asks for. No local code runs. This package sends no telemetry. The tool list is served by the remote server at runtime and is not part of this repo.

Privacy: https://getwinly.ai/privacy-policy/
Support: https://getwinly.ai/support/

## Connect

| | |
|---|---|
| Server URL | `https://app.sbccrm.com/bld/api/mcp` |
| Transport | Streamable HTTP (remote, hosted by Winly) |
| Auth | OAuth sign-in, or an API key in the `X-API-Key` header |

Claude Code, without the plugin package:

```bash
claude mcp add --transport http winly https://app.sbccrm.com/bld/api/mcp
```

JSON config:

```json
{"mcpServers":{"winly":{"type":"http","url":"https://app.sbccrm.com/bld/api/mcp"}}}
```

Setup steps: [docs/setup.md](docs/setup.md). Full guide for every client: https://docs.getwinly.ai/articles/3164737322-mcp

## Install

Install the plugin, then sign in to Winly when the client asks. Commands for each client are also in [docs/install.md](docs/install.md).

Claude Code:

```bash
claude plugin marketplace add getwinly/winly-mcp
claude plugin install winly@getwinly
```

Gemini CLI:

```bash
gemini extensions install https://github.com/getwinly/winly-mcp
```

Antigravity CLI:

```bash
agy plugin install https://github.com/getwinly/winly-mcp
```

Kiro: open the Powers panel, choose Add Custom Power, then Import power from GitHub, and paste `https://github.com/getwinly/winly-mcp`.

Kimi Code: `/plugins install https://github.com/getwinly/winly-mcp`, then sign in with OAuth or send an MCP API key in the `X-API-Key` header.

Hermes (after the catalog PR merges):

```bash
hermes plugins install winly
```

Any skills-aware agent:

```bash
npx skills add getwinly/winly-mcp
```

## Plans

MCP is on every Winly plan. Free plan: $0, 300 one-time credits, 1 Instagram account and 1 Facebook Page, no card. Paid plans: https://getwinly.ai/pricing/

## Links

- Website: https://getwinly.ai/
- MCP page: https://getwinly.ai/mcp/
- Docs: https://docs.getwinly.ai/articles/3164737322-mcp
- Support: https://getwinly.ai/support/
- Privacy: https://getwinly.ai/privacy-policy/
- Terms: https://getwinly.ai/terms/
- Official MCP Registry entry: `ai.getwinly/winly`
- Icon: [assets/icon-512.png](assets/icon-512.png)

## License

Everything in this repository is licensed under CC BY 4.0 (see [LICENSE](LICENSE)). The Winly service and server are proprietary and are not covered by this license. The server is closed source and hosted by Winly.

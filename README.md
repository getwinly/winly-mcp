# Winly MCP

The Winly MCP server connects your Instagram and Facebook DM inbox to any MCP-compatible AI agent, like Claude, ChatGPT, Cursor or Claude Code.

Winly is the AI-Powered CRM for Social Selling Teams. This repository holds the public docs and the registry entry for the Winly MCP server. The server itself is closed source and hosted by Winly.

## What your agent can do

Your agent can read chats, search contacts, tag leads, set a stage and owner, add notes, reply to comments on your posts and pull reports like speed to lead and response rate. It can also send the replies you ask it to.

Winly does not send cold DMs or scrape profiles. Built on Meta's official API.

## Connect

| | |
|---|---|
| Server URL | `https://app.sbccrm.com/bld/api/mcp` |
| Transport | Streamable HTTP (remote, hosted by Winly) |
| Auth | OAuth sign-in, or an API key in the `X-API-Key` header |

Claude Code:

```bash
claude mcp add --transport http winly https://app.sbccrm.com/bld/api/mcp
```

JSON config:

```json
{"mcpServers":{"winly":{"type":"http","url":"https://app.sbccrm.com/bld/api/mcp"}}}
```

Setup steps: [docs/setup.md](docs/setup.md). Full guide for every client: https://docs.getwinly.ai/articles/3164737322-mcp

## Plans

MCP is on every Winly plan. The Free plan is $0 with 300 one-time credits, 1 Instagram account and 1 Facebook Page, and no card. Paid plans: https://getwinly.ai/pricing/

## Links

- Website: https://getwinly.ai/
- MCP page: https://getwinly.ai/mcp/
- Docs: https://docs.getwinly.ai/articles/3164737322-mcp
- Support: https://getwinly.ai/support/
- Privacy: https://getwinly.ai/privacy-policy/
- Terms: https://getwinly.ai/terms/
- Official MCP Registry entry: `ai.getwinly/winly`

## License

The docs in this repository are licensed under CC BY 4.0 (see [LICENSE](LICENSE)). The Winly service and server are proprietary and are not covered by this license.

# Connect Winly to your AI agent

Winly's MCP server works with any MCP-compatible AI agent that can connect to a remote MCP server over HTTP.

| | |
|---|---|
| Server URL | `https://app.sbccrm.com/bld/api/mcp` |
| Transport | Streamable HTTP (remote, hosted by Winly) |
| Auth | OAuth 2.1 sign-in, or an API key in the `X-API-Key` header |

The server includes read and write tools. Set your client to ask before write actions whenever it offers that option.

## Claude Code

```bash
claude mcp add --transport http winly https://app.sbccrm.com/bld/api/mcp
```

## JSON config (OAuth)

For clients that take a JSON MCP config:

```json
{"mcpServers":{"winly":{"type":"http","url":"https://app.sbccrm.com/bld/api/mcp"}}}
```

When the client starts the connection, sign in to Winly in the browser window and approve access.

## API key (clients that can't use OAuth)

Create an MCP API key in Winly (see the [full guide](https://docs.getwinly.ai/articles/3164737322-mcp) for where), then send it in the `X-API-Key` header:

```json
{
  "mcpServers": {
    "winly": {
      "type": "http",
      "url": "https://app.sbccrm.com/bld/api/mcp",
      "headers": { "X-API-Key": "YOUR_MCP_API_KEY" }
    }
  }
}
```

Never commit a real key to source control or show it in a screenshot.

## Claude, ChatGPT, Cursor and other clients

Step-by-step setup for each client is in the full guide: https://docs.getwinly.ai/articles/3164737322-mcp

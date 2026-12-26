# Installing the Tgly MCP server

Tgly is a hosted remote server, so there is nothing to clone, build or run.

1. Add this to the MCP settings file:

```json
{
  "mcpServers": {
    "tgly": { "type": "streamableHttp", "url": "https://tgly.link/api/mcp" }
  }
}
```

2. The user signs in on tgly.link when the app asks and presses Allow (OAuth; no API key).
3. Check the connection by calling `get_account`.

# Tgly short links (MCP)

Manage [tgly.link](https://tgly.link) short links from your AI assistant: create links with if/else redirect rules by country, device, operating system, browser or referrer, test which rule a visitor would match, and read click analytics.

This repository holds the plugin manifests only. The server is hosted at `https://tgly.link/api/mcp` (streamable HTTP, OAuth 2.1).

## Connect

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=tgly&config=%7B%22url%22%3A%22https%3A%2F%2Ftgly.link%2Fapi%2Fmcp%22%7D)

Add `https://tgly.link/api/mcp` as a remote MCP server. Your app opens a tgly.link sign in page; press **Allow**. No API key is needed. [Create an account](https://tgly.link/signup/) first.

```json
{
  "mcpServers": {
    "tgly": { "url": "https://tgly.link/api/mcp" }
  }
}
```

Gemini CLI uses `httpUrl` instead of `url`; see `gemini-extension.json`.

## Try

- Make a short link to https://example.com that sends iPhone visitors to https://example.com/ios
- Which rule would a visitor from Germany on Android match?
- How many human clicks did my links get in the last 30 days?

## Good to know

- Every short link answers with `noindex`, so short URLs stay out of search engines.
- Serving short links on your own domain is not live yet.
- You can disconnect an app at any time under Account in your dashboard.

[Documentation](https://tgly.link/developers/) - [Privacy](https://tgly.link/privacy/) - [Terms](https://tgly.link/terms/) - support@tgly.link

# AIList MCP

Shared shopping, task and packing lists your AI agent can read and update.

[AIList](https://ai-list.app) is a shared-lists app in Hebrew and English. Lists are shared per list, so a household, a trip group or a project team can all work on the same list, and a connected AI agent can use the list like an ordinary user: read it, add items, mark what was bought, and compare the basket price between Israeli supermarkets.

This repository is documentation only. The MCP server is hosted, there is nothing to install or run locally.

## Hosted MCP endpoint

- **URL:** `https://ai-list.web.app/mcp`
- **Transport:** Streamable HTTP (stateless)
- **Tools:** 12, including list and item management and Israeli supermarket basket price comparison
- **Registry name:** `io.github.eagami9/ailist` (see [`server.json`](server.json))

## Authentication

Access uses a personal API key. Creating a key requires an AIList Pro subscription.

1. Sign in at [ai-list.app](https://ai-list.app).
2. Go to **Settings → My API keys** and create a key.
3. Send it with every request, either as a header:

   ```
   Authorization: Bearer <your API key>
   ```

   or, for clients that cannot set headers, as a query parameter:

   ```
   https://ai-list.web.app/mcp?api_key=<your API key>
   ```

Keep your key private. Anyone holding it can read and change your lists.

## Connect your agent

Full step-by-step guides, including screenshots, are at **[ai-list.app/guides](https://ai-list.app/guides)**. The short version per agent:

### Claude (Claude Code / Claude Desktop)

Add a remote MCP server pointing at the endpoint, with the Authorization header:

```bash
claude mcp add --transport http ailist https://ai-list.web.app/mcp \
  --header "Authorization: Bearer <your API key>"
```

For Claude Desktop and other clients that take a JSON config, use the generic config below.

### Gemini

In Gemini on the web, add AIList as a custom app (Connected Apps) using the endpoint URL with your key in the `api_key` query parameter. On Android, tag `@Ailist` in the chat when you want Gemini to use your list.

### Grok

On grok.com, add a custom connector with the remote MCP endpoint URL, including your key in the `api_key` query parameter. No local server needed.

### ChatGPT

ChatGPT connects through a custom GPT with Actions rather than MCP: import the OpenAPI schema from AIList and authenticate with the `X-API-Key` header. See the [ChatGPT guide](https://ai-list.app/guides).

### Generic MCP client config

For any client that accepts a JSON MCP configuration with a remote server:

```json
{
  "mcpServers": {
    "ailist": {
      "url": "https://ai-list.web.app/mcp",
      "headers": {
        "Authorization": "Bearer <your API key>"
      }
    }
  }
}
```

## What the agent can do

- List your lists and read their items
- Add, update, check off and remove items
- Compare a shopping basket across nearby Israeli supermarkets using the official daily price files the chains publish, and report the cheapest store, per-store totals and missing items

Example prompts once connected:

- "What's on my shopping list?"
- "Add milk and eggs to the shopping list."
- "Compare my basket between supermarkets near Petah Tikva."

## Pricing

AIList has a free tier. Pro, which unlocks API keys and agent access, starts at **$1.99/month** or **$9.99/year**. See [ai-list.app](https://ai-list.app) for current plans.

## Links

- App: https://ai-list.app
- Guides: https://ai-list.app/guides
- Issues and feedback: use this repository's Issues tab

## License

The contents of this repository are available under the [MIT License](LICENSE). The AIList service itself is not open source.

# Connecting reccd

Endpoint: `https://app.getreccd.app/mcp` (Streamable HTTP). Two ways to sign in:

- **API key** sent as `Authorization: Bearer reccd_sk_...`. Create one in the reccd dashboard: Settings, API & MCP. It is shown once; store it in an environment variable such as `RECCD_API_KEY`. A key has read and write access.
- **OAuth**: clients that support MCP sign-in open a reccd page where the user signs in and clicks Allow. The user chooses read and/or write; a read-only connection refuses write tools.

Every tool works on the signed-in account's own products only. A canceled plan connects read-only.

## Claude Code

With a key (put it in your shell profile first: `export RECCD_API_KEY=reccd_sk_...`):

```bash
claude mcp add --transport http reccd https://app.getreccd.app/mcp --header "Authorization: Bearer $RECCD_API_KEY"
```

With OAuth instead:

```bash
claude mcp add --transport http reccd https://app.getreccd.app/mcp
```

then run `/mcp` in Claude Code, pick reccd and sign in.

Add `--scope user` to use it in every project. Check with `claude mcp list`, or ask Claude to call `list_products`.

## Cursor

`~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project; don't commit a key):

```json
{
  "mcpServers": {
    "reccd": {
      "url": "https://app.getreccd.app/mcp",
      "headers": { "Authorization": "Bearer YOUR_RECCD_KEY" }
    }
  }
}
```

Recent Cursor versions also read `"Bearer ${env:RECCD_API_KEY}"` from the environment.

## Codex CLI

```bash
codex mcp add reccd --url https://app.getreccd.app/mcp --bearer-token-env-var RECCD_API_KEY
```

or in `~/.codex/config.toml`:

```toml
[mcp_servers.reccd]
url = "https://app.getreccd.app/mcp"
bearer_token_env_var = "RECCD_API_KEY"
```

## Claude.ai and ChatGPT

- Claude: Settings, Connectors, Add custom connector. Paste the endpoint, sign in to reccd, click Allow.
- ChatGPT: Settings, Apps and Connectors, Create (developer mode). Paste the endpoint, sign in, Allow.

## Checking it works

Call `list_products`. A good answer lists the products with ids and the plan.

| Problem | What it means | Fix |
|---|---|---|
| No reccd tools | Server not added, or the client needs a restart | Add it, restart the client |
| "Not signed in to reccd" | Missing, revoked or mistyped key, or expired sign-in | New key in Settings, API & MCP, or sign in again |
| "This connection is read-only" | OAuth grant without write | Reconnect and allow writing |
| "subscription has ended" | Canceled plan | Read tools still work; restart the plan in Plan & billing |
| "Rate limit" | Over 60 calls or 10 writes a minute | Wait a minute |
| "This account has N products" | Several products | Pass `product` (id or name from `list_products`) |

Keys and connected apps can be revoked any time in Settings, API & MCP; access ends at once.

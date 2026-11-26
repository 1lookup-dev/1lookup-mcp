# Installing the 1lookup.dev MCP server

1lookup.dev is a hosted (remote) MCP server. There is nothing to download or build.

## 1. Add the server

Add this entry to the MCP settings:

```json
{
  "mcpServers": {
    "1lookup": {
      "type": "streamableHttp",
      "url": "https://mcp.1lookup.dev/mcp"
    }
  }
}
```

## 2. Authenticate

The server connects and lists its tools without credentials. Tool calls need a 1lookup.dev account; without one they
return `401` with an OAuth challenge:

- Clients that support MCP OAuth open the 1lookup.dev sign-in page. The user signs in and allows access.
- If the client doesn't support MCP OAuth, ask the user for a 1lookup.dev API key (created at
  https://1lookup.dev/dashboard, starts with `1lk_live_`) and add it as a header to the same entry:

```json
"headers": { "Authorization": "Bearer THE_USER'S_KEY" }
```

To check it works, call `get_account`. It returns the credit balance and costs nothing.

## Tools

`validate_phone`, `verify_email`, `lookup_ip`, `run_lookup`, `search_products`, `bulk_submit`, `bulk_status`,
`get_account`. Use `search_products` to find a product's slug and input fields, then `run_lookup` to run it.

## Stdio-only clients

If the client only supports stdio servers, use the `mcp-remote` bridge, which also handles the OAuth sign-in:

```json
{
  "mcpServers": {
    "1lookup": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.1lookup.dev/mcp"]
    }
  }
}
```

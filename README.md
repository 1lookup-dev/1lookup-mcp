# 1lookup.dev MCP server

1lookup.dev runs a remote [Model Context Protocol](https://modelcontextprotocol.io) server, so AI assistants and agents
(Claude, ChatGPT, Cursor, VS Code, Windsurf, Gemini CLI and others) can validate phone numbers and emails, look up IPs,
enrich contacts and companies, screen public registries and run any of the 96 1lookup.dev data products, all on one
API key and one credit balance.

- URL: `https://mcp.1lookup.dev/mcp`
- Transport: Streamable HTTP (stateless, JSON responses)
- Auth: sign in with OAuth, or your API key as `Authorization: Bearer 1lk_live_…`
- Docs: https://1lookup.dev/docs/mcp
- API reference: https://1lookup.dev/docs · OpenAPI: https://1lookup.dev/openapi.json

## Tools

| Tool | What it does | Credits |
|---|---|---|
| `validate_phone` | Validity, carrier, line type and risk for a phone number | product price |
| `verify_email` | Deliverability, catch-all and disposable checks for an email address | product price |
| `lookup_ip` | Location, ISP and VPN, proxy and Tor flags for an IP address | product price |
| `run_lookup` | Run any catalog product by slug, such as `company-firmographics` or `sanctions-screening` | product price |
| `search_products` | Find the right product for a task: slugs, input fields and credit prices | free |
| `bulk_submit` | Run one product over a list of inputs; duplicates are looked up once and failed rows are not charged | per row |
| `bulk_status` | A bulk job's counts and, once finished, its first rows of results | free |
| `get_account` | Credit balance, plan and recent usage | free |

Each tool's description shows its credit cost. Lookups that find nothing are free on match-priced products, and
repeat lookups within 7 days come from cache at no charge (pass `fresh: true` to run one again). Results have the same
JSON shape as the REST API (`POST https://api.1lookup.dev/v1/<slug>`).

Connecting and listing the tools works without signing in; the first tool call needs the sign-in or an API key.

## Sign in with OAuth

Clients that support MCP authorization connect with just the URL and open a 1lookup.dev sign-in page:

- **Claude** (claude.ai, Desktop, mobile): Customize > Connectors > Add custom connector, URL
  `https://mcp.1lookup.dev/mcp`, then Connect.
- **ChatGPT** (developer mode): create a connector with the URL and OAuth authentication.
- **Claude Code**: `claude mcp add --transport http 1lookup https://mcp.1lookup.dev/mcp`, then `/mcp` > Authenticate.
- **Cursor, VS Code**: add the URL without headers; they prompt you to sign in.

The server follows the [MCP authorization spec](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization):
protected resource metadata at `https://mcp.1lookup.dev/.well-known/oauth-protected-resource/mcp`. Tool calls spend the
signed-in organization's credits.

## Connect with an API key

Create an API key in the [1lookup.dev dashboard](https://1lookup.dev/dashboard) first (keys start with `1lk_live_`).

**Claude Code plugin** (MCP server plus the `1lookup-data` skill)

This repo is a Claude Code plugin marketplace. Install it, then run `/mcp` and choose Authenticate:

```bash
claude plugin marketplace add 1lookup-dev/1lookup-mcp
claude plugin install 1lookup@1lookup
```

**Claude Code** (MCP server only)

```bash
claude mcp add --transport http 1lookup https://mcp.1lookup.dev/mcp --header "Authorization: Bearer YOUR_KEY"
```

**Gemini CLI** (extension)

```bash
gemini extensions install https://github.com/1lookup-dev/1lookup-mcp
```

**Cursor** (`~/.cursor/mcp.json`) and **Windsurf**

```json
{
  "mcpServers": {
    "1lookup": {
      "url": "https://mcp.1lookup.dev/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "1lookup": {
      "type": "http",
      "url": "https://mcp.1lookup.dev/mcp",
      "headers": { "Authorization": "Bearer ${input:1lookup-key}" }
    }
  },
  "inputs": [
    { "id": "1lookup-key", "type": "promptString", "description": "1lookup.dev API key", "password": true }
  ]
}
```

**Stdio-only clients** use the [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge, which also handles the
OAuth sign-in:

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

## Example prompts

- "Is +1 415 555 2671 a mobile number, and is it on the Do-Not-Call list?"
- "Verify these 200 signup emails and flag the disposable ones."
- "Get firmographics and funding rounds for stripe.com."
- "Screen 'Acme Trading LLC' against sanctions lists."

## What's in this repo

| File | Used by |
|---|---|
| `server.json` | [Official MCP Registry](https://registry.modelcontextprotocol.io) (published by `.github/workflows/publish.yml`) |
| `.claude-plugin/` + `.mcp.json` | Claude Code plugin marketplace |
| `gemini-extension.json` | Gemini CLI extensions |
| `skills/1lookup-data/SKILL.md` | Agent skill: when and how to use the tools |
| `llms-install.md` | Install steps for AI agents (Cline and others) |

The server itself is hosted by 1lookup.dev; there is nothing to build or run.

## Pricing

Plans start at $29 a month with a 7-day free trial (500 credits). See https://1lookup.dev/pricing.

## Support

1lookup@volods.com · https://1lookup.dev/contact

1lookup.dev is operated by VOLODS LTD (England and Wales, 16149306). It is not affiliated with 1Lookup (1lookup.io).

## License

MIT for the files in this repository.

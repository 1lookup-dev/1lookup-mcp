---
name: 1lookup-data
description: Use the 1lookup.dev MCP tools to validate phone numbers and emails, look up IP addresses, enrich contacts and companies, screen sanctions and other public registries, or pull search, SEO and public social data. Use when the user asks to check, verify, validate, enrich, screen or look up any of these.
---

# 1lookup.dev data lookups

The `1lookup` MCP server gives one tool per common check plus a generic runner for the full catalog of 96 products.

## Picking a tool

- Phone number: `validate_phone` (line type, carrier, location, Do-Not-Call, spam risk).
- Email address: `verify_email` (MX, disposable / role / free provider, deliverability, typo suggestion).
- IP address: `ip_lookup` (location, ASN, VPN / proxy / Tor / hosting).
- Anything else: call `list_products` with a `search` or `category` filter, read the product's `input_schema`, then
  call `run_lookup` with `{ "slug": "...", "input": { ... } }`.
- Many inputs of one kind (a list of emails or phones): `bulk_verify` instead of calling a tool in a loop.
- Balance or plan questions: `get_account` (free).

## Cost

- Every lookup spends credits; each tool's description shows the price on the user's plan. `list_products` and
  `get_account` are free.
- Lookups that find nothing are free on match-priced products, and the same lookup within 7 days is served from cache
  at no charge, so don't avoid repeating a lookup to save credits.
- Before a large `bulk_verify`, tell the user roughly how many credits it will reserve.

## Reading results

Every result has the same shape: `classification` (the main facts), `insights` (detail), and for validation and risk
products `risk_assessment` and `recommendations`. `found: false` means no match, not an error. Quote the fields the
user asked about rather than the whole payload.

## Errors

- `UNAUTHORIZED`: the client isn't signed in. Ask the user to authenticate the connector (OAuth) or add an API key
  (`Authorization: Bearer 1lk_live_…`, created at https://1lookup.dev/dashboard).
- `INSUFFICIENT_CREDITS`: point the user to https://1lookup.dev/pricing.
- `INVALID_INPUT`: fix the input using the product's `input_schema` and try once more.

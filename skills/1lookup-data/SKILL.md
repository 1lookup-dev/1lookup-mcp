---
name: 1lookup-data
description: Use the 1lookup.dev MCP tools to validate phone numbers and emails, look up IP addresses, enrich contacts and companies, screen sanctions and other public registries, or pull search, SEO and public social data. Use when the user asks to check, verify, validate, enrich, screen or look up any of these.
---

# 1lookup.dev data lookups

The `1lookup` MCP server gives one tool per common check plus a generic runner for the full catalog of 96 products.

## Picking a tool

- Phone number: `validate_phone` (validity, carrier, line type, risk).
- Email address: `verify_email` (deliverability, catch-all, disposable).
- IP address: `lookup_ip` (location, ISP, VPN / proxy / Tor flags).
- Anything else: call `search_products` with what you want to find out in plain words, read the product's `fields`,
  then call `run_lookup` with `{ "product": "<slug>", "input": { ... } }`.
- Many inputs of one kind (a list of emails or phones): `bulk_submit`, then `bulk_status` with the returned `job_id`,
  instead of calling a tool in a loop.
- Balance or plan questions: `get_account` (free).

## Cost

- Every lookup spends credits; each tool's description shows the price. `search_products`, `bulk_status` and
  `get_account` are free.
- Lookups that find nothing are free on match-priced products, and the same lookup within 7 days is served from cache
  at no charge. Only pass `fresh: true` when the user needs a re-check, because it costs credits again.
- Results include `credits_used`. Tell the user what a call cost when it was not free, and before a large bulk job,
  roughly how many credits it will use.

## Reading results

Every result has the same shape: `success`, `data` (the result) and `meta` (`credits_used`, `credits_remaining`,
`cached`, and `found: false` when the source looked and found nothing, which is not an error). Quote the fields the
user asked about rather than the whole payload.

## Errors

- `unauthorized`: the client isn't signed in. Ask the user to sign in to the connector (OAuth) or add an API key
  (`Authorization: Bearer 1lk_live_…`, created at https://1lookup.dev/dashboard).
- `insufficient_credits`: point the user to https://1lookup.dev/pricing.
- `invalid_input`: fix the input using the product's fields from `search_products` and try once more.
- `not_found` from `run_lookup`: the slug is wrong; the error suggests close matches.

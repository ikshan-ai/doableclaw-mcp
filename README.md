# DoableClaw Research MCP

An MCP server exposing DoableClaw's AI research agent — one tool per research
domain, callable individually against a company, an industry, or a pitch deck.
Backed by [doableclaw.com](https://doableclaw.com).

- **Server:** `https://ikshan-be-prod-6gbup6suoq-el.a.run.app/mcp/research-v4`
- **Transport:** Streamable HTTP
- **Auth:** `Authorization: Bearer <token>` — see [Getting a token](#getting-a-token)
- **Registry entry:** `io.github.ikshan-ai/doableclaw-mcp`

## Tools

Each tool runs one research agent standalone. Most take `company_name` and/or
`root_url` (at least one required); `identity` is run automatically by any
tool that needs it, so you don't call it yourself unless identity is all you
want. Every call costs credits from your DoableClaw account — see cost below.

| Tool | What it researches | Credits |
|---|---|---|
| `identity` | Legal entity, licenses/registrations, operating footprint | 1 |
| `product` | Products, pricing plans, product gaps | 1 |
| `people` | Founders, leadership, headcount trend, key-person risk | 2 |
| `technology` | Tech stack, AI/ML capabilities, infrastructure, patents, trademarks | 2 |
| `competitive` | Competitors, competitive landscape | 3 |
| `market` | Market size/segments/regulatory factors — works company-scoped or industry-only | 1 |
| `market_structure` | Market players, share, demand signals, value chain | 2 |
| `financial` | Funding history, inferred financial metrics | 1 |
| `customer_voice` | Reviews, success stories, sentiment, pain points, ICP | 2 |
| `brand_signal` | Media coverage, social presence, hiring signals, growth proxy | 2 |
| `global_benchmark` | Comparable companies in other markets, each profiled via nested research | 3 |
| `deck` | Extract and verify claims from a pitch deck's text | 1 |
| `whoami` | Who you're authenticated as, plus the credit cost table | 0 |

`market` is the only tool that works with no company at all — pass just
`industry` (optionally `geography`) for an industry-wide view.

`deck` takes `deck_text` (the deck's extracted text) instead of a company.

Every other tool takes:

- `company_name` — the company's name
- `root_url` — the company's website

At least one of `company_name`/`root_url` is required.

Tool output is JSON (not prose) — the point of calling one of these is the
structured research data, not a chat reply.

## Getting a token

Token self-service is currently API-only — a dedicated account page is
planned but not live yet.

1. Log into your DoableClaw account at [doableclaw.com](https://doableclaw.com)
   and grab your session token: open devtools → Application → Local Storage →
   `ikshan-auth-token`.
2. Mint an MCP token with it:

   ```bash
   curl -s -X POST https://ikshan-be-prod-6gbup6suoq-el.a.run.app/api/v1/account/mcp/research-v4/tokens \
     -H "Authorization: Bearer <your ikshan-auth-token value>" \
     -H "Content-Type: application/json" \
     -d '{"label": "my laptop"}'
   ```

   The response's `token` field is shown once — save it, it isn't retrievable
   again. It looks like `dcresearch_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`.
3. Make sure your account has credits for the `mcp_research_api` capability —
   check `GET /api/v1/payments/entitlements` or wait for the credits-purchase page.

Revoke a token: `DELETE /api/v1/account/mcp/research-v4/tokens/{id}` (same
bearer auth). List your tokens: `GET .../tokens`. Usage history:
`GET /api/v1/account/mcp/research-v4/usage`.

## Client setup

Most MCP clients speak stdio, not remote HTTP directly — bridge with
[`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "doableclaw-research": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://ikshan-be-prod-6gbup6suoq-el.a.run.app/mcp/research-v4",
        "--header", "Authorization:Bearer ${DOABLECLAW_MCP_TOKEN}"
      ]
    }
  }
}
```

Set `DOABLECLAW_MCP_TOKEN` in your environment, or hardcode the token in place
of `${DOABLECLAW_MCP_TOKEN}` (less safe — avoid committing it anywhere).
Restart your client fully after editing its config.

## Credits and pricing

Every call is metered against your DoableClaw account's credit balance for
the `mcp_research_api` capability — the same credits system used for other
paid features. A call that would exceed your balance is refused before any
research runs (nothing is charged). Buying more credits currently goes
through your DoableClaw account; a dedicated purchase page is planned.

## Status

v1.0.0 — first public release. `synthesis` (the full-pipeline join step) and
the underlying skill-level primitives are intentionally not exposed as
separate tools; the 12 agents above are the supported granularity.

## Support

Issues and questions: open a GitHub issue on this repo.

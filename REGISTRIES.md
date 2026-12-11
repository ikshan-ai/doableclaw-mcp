# Registry Listings

Tracks where `doableclaw-mcp` has been submitted, so we don't lose track across the growing list of MCP directories.

| Registry | Status | Listing URL | Submitted | Notes |
|---|---|---|---|---|
| [Official MCP Registry](https://registry.modelcontextprotocol.io) | ✅ Published | `io.github.ikshan-ai/doableclaw-mcp` v1.0.0 | 2026-08-12 | Source of truth — `server.json` in this repo. Update via `mcp-publisher publish` on version bumps. |
| [PulseMCP](https://www.pulsemcp.com) | 🕓 Auto-pending | — | — | Submissions paused until mid-Aug 2026; they auto-pick up listings from the Official Registry once resumed — no action needed here. |
| [Glama](https://glama.ai/mcp) | 🕓 Submitted, pending review | — | 2026-08-12 | Metaregistry, claim-your-server flow. |
| [mcp.so](https://mcp.so) | 🕓 Submitted, pending review | — | 2026-08-12 | Largest by volume. Paid tier available ($39 one-time, [submit?type=server](https://mcp.so/submit?type=server)): skips review queue, "Verified" badge, featured/priority placement, dofollow project link. Free listing still goes live via manual review either way — paid just buys speed + the dofollow SEO link. Not purchased yet. |
| [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | ⬜ Not submitted | — | — | PR-based, dev credibility signal. |

## Status legend
- ✅ Published / live
- 🕓 Submitted, pending review
- ⬜ Not submitted yet
- ⚠️ Needs update (server.json changed, listing is stale)

## Updating the official registry on a version bump

```bash
cd doableclaw-mcp
# bump "version" in server.json
mcp-publisher validate
mcp-publisher publish
```

# WhichPortal

**Ask your AI assistant which cashback site pays the most, before you buy.**

WhichPortal compares cashback and points rates across the big US shopping portals (Rakuten, TopCashback, BeFrugal, airline and hotel shopping portals and more) so your assistant can tell you where to click before you check out.

Website: https://whichportal.com

## Set up in 1 minute

You only need one link:

```
https://whichportal.com/mcp
```

### Claude
1. Open Claude, go to **Settings**, then **Connectors**.
2. Click **Add custom connector**, name it `WhichPortal`, and paste the link above.
3. Ask: "Which site gives the most cashback at Nike?"

### ChatGPT
1. Open **Settings**, then **Apps & Connectors** (Developer mode must be on).
2. Click **Create**, name it `WhichPortal`, and paste the link above.
3. Ask: "Best cashback portal for Best Buy?"

### Cursor, VS Code, Claude Code and other MCP apps
Use one of the ready-made files in [`configs/`](configs/), or run:

```
claude mcp add --transport http whichportal https://whichportal.com/mcp
```

No account. No API key. Free.

## What you can ask
- "Which portal pays the most at Amazon?"
- "Where do I earn the most airline miles shopping at Target?"
- "I'm spending $250 at Nike. How much cashback could I get?"
- "Paste this link: https://www.bestbuy.com/... Which portal should I use?"

## Tools
| Tool | What it does |
| --- | --- |
| `compare_portals` | Compare cashback and rewards rates across all portals for a specific merchant, in the US or UK. Returns the best deals and effective value. |
| `best_portal` | Find the best portal for a merchant by effective value: a recommendation plus the next two alternatives, each with a go_url, and a shop-direct link. |
| `search_merchants` | Search for merchants that have live rates, by name or domain. |
| `find_by_url` | Find rates for a merchant by their website URL. |
| `get_portal` | Get information about a specific shopping portal. |
| `list_portal_bonuses` | List current bonus offers and promotions from shopping portals. |
| `get_deals` | Current verified sales and promo codes for a merchant. Returns an empty list when we have none on file; we never guess codes. |
| `best_deal` | Stack the best verified sale, promo code and portal reward for a basket at a merchant, and show the final cost. |
| `deals_now` | Top verified sales right now across all merchants, optionally by category. |
| `black_friday` | Best current cashback and airline shopping-portal rates at popular Black Friday and Cyber Monday stores in the US and UK. Returns live rates only; stores with no rate are omitted. Optional country filters to one list. Same data as https://whichportal.com/black-friday.json. |
| `submit_feedback` | Send feedback when a result looked wrong, a store or portal is missing, a link is broken, or you have a bug report or suggestion. Use this after a compare or search result seems incorrect, or when a merchant or portal is not in the catalog. Do not include passwords, API keys or other secrets. |

## Skills
[`skills/best-shopping-portal`](skills/best-shopping-portal/SKILL.md) teaches any agent when and how to use WhichPortal before a purchase.

## Note
Rates are shown for comparison only. Always check the rate on the portal's own site before you buy. WhichPortal is not affiliated with the portals it lists.

## Developers
Machine-readable docs: [llms.txt](https://whichportal.com/llms.txt), [MCP card](https://whichportal.com/.well-known/mcp), [agent card](https://whichportal.com/.well-known/agent.json). Every page also has a Markdown version (add `.md`).

## License
MIT

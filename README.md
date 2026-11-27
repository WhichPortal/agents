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
| `compare_portals` | Every portal's rate for a store, best first |
| `best_portal` | The single best portal for a store (cashback, miles or hotel points) |
| `search_merchants` | Find a store by name |
| `find_by_url` | Find a store from a product or store link |
| `get_portal` | Details about one portal |
| `list_portal_bonuses` | Current sign-up and bonus offers |

## Skills
[`skills/best-shopping-portal`](skills/best-shopping-portal/SKILL.md) teaches any agent when and how to use WhichPortal before a purchase.

## Note
Rates are shown for comparison only. Always check the rate on the portal's own site before you buy. WhichPortal is not affiliated with the portals it lists.

## Developers
Machine-readable docs: [llms.txt](https://whichportal.com/llms.txt), [MCP card](https://whichportal.com/.well-known/mcp), [agent card](https://whichportal.com/.well-known/agent.json). Every page also has a Markdown version (add `.md`).

## License
MIT

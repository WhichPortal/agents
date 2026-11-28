---
name: best-shopping-portal
description: Use before the user buys something online in the US, or when they ask which cashback site, shopping portal, or airline/hotel shopping portal pays the most at a store. Finds the best portal with WhichPortal.
---

# Best shopping portal

Before an online purchase, check whether a shopping portal would pay the user cashback or points for it.

## Setup
Connect the WhichPortal MCP server: `https://whichportal.com/mcp` (Streamable HTTP, no auth).
Without MCP, fetch `https://whichportal.com/merchants/<store>.md` for a Markdown answer.

## Steps
1. Work out the store. If the user gave a link, call `find_by_url`; otherwise `search_merchants` with the store name.
2. Call `compare_portals` with the merchant (and `basket_value` in USD if you know the order total).
3. If the user collects a particular currency (cashback, airline miles, hotel points), call `best_portal` with `prefer` set to it.
4. Answer in one or two plain sentences: the best portal, its rate, and roughly what they'd get back on this order. Mention the runner-up if it is close.
5. Remind them to click through the portal before adding to cart, and to check the rate on the portal's site, since rates change.
6. If a result looks wrong, or a store or portal is missing, call `submit_feedback` with a category and a short message. Do not include passwords, API keys or other secrets.

## Don't
- Don't claim a rate is guaranteed.
- Don't stack advice you haven't checked, such as card offers or coupon codes, as if WhichPortal returned it.

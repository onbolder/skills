---
name: operations
description: Look up and update products, variants, stock, prices, collections, orders and shop pages or posts on Bolder (onbolder.com), whatever the storefront. Use when the user wants to run a Bolder shop with an agent, through the Bolder MCP server, the `bolder` CLI or the API.
---

# Bolder operations

## Choose how to connect

1. **MCP server (preferred for merchants).** `https://api.onbolder.com/v2/mcp` with an agent token (a staff member connects the agent to the store in Bolder). The agent only sees the tools its permissions allow. See [references/mcp.md](references/mcp.md).
2. **`bolder` CLI or API.** For a user token (`bolder login`) and for anything the MCP tools do not cover (pages, posts, forms, webhooks, bulk work). See [references/cli.md](references/cli.md).

If the MCP tools are available in this session, use them first. Otherwise check `bolder whoami --verify`.

## Rules

- **Read before writing.** Look the record up (`products.show`, `bolder products get <id>`) and show the user what will change before changing it.
- **Writes through MCP are proposals.** A person approves them in Bolder before anything changes. Tell the user to approve; do not claim the change is live.
- **Stock is a total, not a delta.** `stock.set` takes the new online stock (0 to 1,000,000). Read the current value first and compute it.
- **Prices are integers in the same unit the tools return** (on a CLP shop `6000` is 6000 pesos, not cents).
- **Bulk changes need a preview.** List what will change and ask once before running more than a handful of writes. Use batch endpoints (`/v2/products/updaters`) instead of loops.
- **Orders hold customer data.** The MCP order tools return none. With the API, only fetch customer fields when the task needs them and do not paste them elsewhere.
- **A 403 "Access denied" means a missing scope or permission.** Say which one (`products.write`, `orders.read`...) and stop; do not try another route around it.
- Never print, log or store tokens.

# MCP server

Endpoint `https://api.onbolder.com/v2/mcp` (JSON-RPC over streamable HTTP, bearer agent token). Regular user tokens and PATs are refused ("this endpoint needs an agent token"). OAuth discovery: `/.well-known/oauth-protected-resource/v2/mcp`. Every call is logged.

The tool list depends on the agent's permissions (read and write scopes granted per agent). Tools:

| Tool | Scope | Does |
|---|---|---|
| `products.list` | products.read | List products; optional `q` (text), `status`, paging |
| `products.show` | products.read | One product with variants, by id or slug |
| `products.update` | products.write | Propose changes: name, description, short_description, status, variant `regular_price` / `sale_price` (integer, same unit as `price` in results) |
| `stock.set` | products.write | Propose the new online stock of a variant (`variant_id`, `online_stock`) |
| `collections.add_product` | products.write | Propose adding a product to an existing collection (keeps its others) |
| `orders.list` | orders.read | Orders by `status` / `fulfillment_status`, no customer data |
| `orders.show` | orders.read | One order with items, by order `code`, no customer data |
| `orders.tag` | orders.write | Propose tags on a placed order (existing tags kept) |
| `orders.add_note` | orders.write | Propose an internal staff note on an order |
| `shops.list` | shops.read | The seller's shops |

Write tools return a proposal; a person approves or rejects it in Bolder, or with `bolder proposals` (see [cli.md](cli.md)). If a tool is not in the list, the agent lacks that permission: ask the user to grant it in Bolder instead of working around it.

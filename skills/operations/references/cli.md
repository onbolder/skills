# CLI and API

Setup: `npm install -g bolder-cli`, `bolder login`, `bolder shops use`, `bolder whoami --verify`. `BOLDER_TOKEN` overrides the stored login. Check flags with `bolder <command> --help`.

## Read

    bolder products list -q "shirt" -o json     # table|csv|json
    bolder products get <id>
    bolder orders list -s <status> -q <text> -c <code> --created-after 2026-01-31 -a -o csv
    bolder orders list -p updated_on_gte=2026-01-01   # any other filter
    bolder shops list

`-a` fetches every page. Use `-o json` when the output is for you to process.

## Content

`pages`, `forms` and `posts` each support `list`, `get <id-or-slug>`, `create`, `update <id-or-slug>`, `delete <id-or-slug>` (`posts blogs` lists blogs for `--blog-id`). Body from `--body` or `--body-file` (`.md` implies markdown; formats html|markdown|blocks), `--show` / `--hide` for visibility. Scopes: `posts` need `shops.read|write`; `pages` and `forms` need `store.read|write`. Webhook subscriptions are `hub`.

## Webhooks

    bolder webhooks list
    bolder webhooks create order.created https://example.com/hook
    bolder webhooks delete <id>

## Proposals (CLI 0.0.6)

Writes an agent proposed over MCP wait for a person. With a user token that has `shops.write` (not an agent token):

    bolder proposals list [-s pending|approved|rejected|stale|expired|all] [--seller <id>]
    bolder proposals show <id>          # field by field, old -> new
    bolder proposals approve <id>       # also needs the change's own scope (products.write / orders.write)
    bolder proposals reject <id> -r "why"

Approve only when the person asked for it. A 409 on approve means the proposal is no longer pending or the record changed.

## Writes to products and orders

The CLI has no product or order write commands. Use `bolder run script.mjs` (`export default async function (bolder) {}`) with `bolder-api-client`. These calls were run against a real shop:

    // create: shop_id and name; a variant needs option1 (its name); prices are integers in the unit the API returns (CLP: whole pesos)
    const p = await bolder.products.create({ shop_id, name: 'Tee', status: 'visible', regular_price: 1000,
      tracks_stock: true, variants: [{ sku: 'TEE-1', option1: 'M', online_stock: 5 }] })
    await bolder.products.update(p.id, { name: 'Tee v2', regular_price: 1500 })        // PATCH
    await bolder.client.put(`/products/${p.id}`, { variants: [{ id: vid, online_stock: 12 }] })  // stock
    await bolder.client.post('/variants/updaters', { batch: [{ id: String(vid), regular_price: 2500, online_stock: 9 }] })
    await bolder.products.batchUpdate({ ids: [p.id], additions: { tags: ['sale'] } }) // tags only
    await bolder.products.delete(p.id)

    // orders: line_items use variant_id; the product must be `visible` and in stock
    const o = await bolder.client.post('/orders', { shop_id, external_id: 'my-ref-1',
      contact: { name: 'Jane', email: 'jane@example.com' }, line_items: [{ variant_id: vid, units: 2 }] })
    await bolder.client.put(`/orders/${o.id}`, { tags: ['vip'] })                       // replaces tags
    await bolder.client.post('/orders/updaters', { ids: [o.id], additions: { tags: ['batch'] } })
    await bolder.client.put(`/orders/${o.id}`, { status: 'cancelled', _policies: { allow_status: true } })

Notes: `online_stock` is the stock to set (a total). `available_units` in `/variants/updaters` is a different field and does not change it. Orders cannot be deleted: cancel them. Use `external_id` so a retried create does not duplicate. Full field lists: https://developers.onbolder.com/api (each page has a `.md` version).

Product PUT is an upsert, so check the id exists first.

## Tokens and scopes

Scopes are `<namespace>.read|write`: products (and variants), orders, customers, shops (settings, posts, blogs), store (themes, pages, forms), hub (webhooks). `bolder whoami` lists the token's granted scopes; a 403/422 from a missing one names it. A public-scope token is read-only and needs `shop_subdomains` on catalog requests.

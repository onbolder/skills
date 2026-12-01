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

`pages`, `forms` and `posts` each support `list`, `get <id-or-slug>`, `create`, `update <id-or-slug>`, `delete <id-or-slug>` (`posts blogs` lists blogs for `--blog-id`). Body from `--body` or `--body-file` (`.md` implies markdown; formats html|markdown|blocks), `--show` / `--hide` for visibility. Needs the `hub` scope.

## Webhooks

    bolder webhooks list
    bolder webhooks create order.created https://example.com/hook
    bolder webhooks delete <id>

## Writes to products and orders

The CLI has no product or order write commands. Use `bolder run script.mjs` (`export default async function (bolder) {}`) with `bolder-api-client`:

    await bolder.products.update(id, body)              // PATCH /products/:id
    await bolder.products.batchUpdate(items)            // POST /products/updaters
    await bolder.client.put('/orders/ID', body)

Field names and enums are in the API reference: https://developers.onbolder.com/api (each page has a `.md` version). Product PUT is an upsert, so check the id exists first.

## Tokens and scopes

Scopes are `<namespace>.read|write` for products, orders, customers, shops, hub, store, sellers. A public-scope token is read-only and needs `shop_subdomains` on catalog requests.

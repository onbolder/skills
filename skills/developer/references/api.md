# API client and REST API

Source: https://developers.onbolder.com/api (reference, OpenAPI) and the `bolder-api-client` package.

- Base: `https://api.onbolder.com/v2`, `Authorization: Bearer <token>`. HAL: follow `_links` instead of hardcoding paths; a missing link means the action is not allowed.
- Root-level collections take `?shop_id=` (orders, customers); the client adds it for the selected shop. Product PUT is an upsert.
- Batch endpoints (all take `?shop_id=`): `POST /v2/products/updaters` only adds/removes **tags** on existing products (`{ids, additions:{tags}, removals:{tags}}`); `POST /v2/variants/updaters` sets prices and stock (`{batch:[{id, regular_price, online_stock}]}`, up to 50, existing variants, `id` is the variant id or SKU); `POST /v2/orders/updaters` updates fields and tags on many orders (`{ids, additions, removals, replacements}`). Check `invalid_items`: a 201 does not mean everything applied.
- Webhook topics (singular): `order.created`, `order.updated`, `order.updated.closed`, `order.updated.shipped`, `customer.created`, `customer.updated`, `product.created`, `product.updated`, `product.deleted`.
- Tokens: PAT (scripts), OAuth PKCE (`bolder login`), client credentials (servers, `BOLDER_CLIENT_ID` + `BOLDER_CLIENT_SECRET`). Access tokens last one hour.
- Scopes, each `.read` / `.write`: `products` (products, variants, collections), `orders`, `customers`, `shops` (shop settings, **posts and blogs**), `store` (themes, assets, **pages, forms**), `hub` (webhook subscriptions). The API reference table lists posts and pages under `hub`; the controllers say otherwise. A 403 body names the permission it wanted.

## Client

    import { createBolder } from 'bolder-api-client'
    const bolder = await createBolder({ token: process.env.BOLDER_TOKEN })
    const products = await bolder.products.list({ q: 'shirt' })
    await bolder.client.post('/orders', body)       // anything without a wrapper (the client adds shop_id)

Wrappers exist for shops, products, themes, orders, webhooks, pages, forms, posts, customers and sellers. For any other resource use `bolder.client.get/post/put/patch/delete` or `followLink` on an entity.

## Scripts

`bolder run script.mjs` runs `export default async function (bolder) { ... }` with a logged-in client; `bolder console` is the REPL.

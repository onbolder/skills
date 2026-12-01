# API client and REST API

Source: https://developers.onbolder.com/api (reference, OpenAPI) and the `bolder-api-client` package.

- Base: `https://api.onbolder.com/v2`, `Authorization: Bearer <token>`. HAL: follow `_links` instead of hardcoding paths; a missing link means the action is not allowed.
- Root-level collections take `?shop_id=` (orders, customers). Product PUT is an upsert. Batch: `POST /v2/products/updaters`, `/variants/updaters`, `/orders/updaters`.
- Webhook topics (singular): `order.created`, `order.updated`, `order.updated.closed`, `order.updated.shipped`, `customer.created`, `customer.updated`, `product.created`, `product.updated`, `product.deleted`.
- Tokens: PAT (scripts), OAuth PKCE (`bolder login`), client credentials (servers, `BOLDER_CLIENT_ID` + `BOLDER_CLIENT_SECRET`). Access tokens last one hour.
- Scopes: `products`, `orders`, `customers`, `shops`, `hub` (posts, pages), `store` (themes, assets), each `.read` / `.write`.

## Client

    import { createBolder } from 'bolder-api-client'
    const bolder = await createBolder({ token: process.env.BOLDER_TOKEN })
    const products = await bolder.products.list({ q: 'shirt' })
    await bolder.client.post('/orders', body)       // anything without a wrapper

Wrappers exist for shops, products, themes, orders, webhooks, pages, forms, posts, customers and sellers. For any other resource use `bolder.client.get/post/put/patch/delete` or `followLink` on an entity.

## Scripts

`bolder run script.mjs` runs `export default async function (bolder) { ... }` with a logged-in client; `bolder console` is the REPL.

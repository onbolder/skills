# Headless storefronts

Source: https://developers.onbolder.com/frontend/sdk/index.md (and `/frontend/sdk/*.md`)

Scaffold with `bolder new` (Vite or plain script tag), or install by hand:

    npm install bolder-storefront bolder-checkout

    import { createStorefront } from 'bolder-storefront'
    const storefront = await createStorefront({ shop: 'acme' })   // shop subdomain
    storefront.cart.on('updated', () => { /* storefront.cart.units */ })

- `createStorefront` also works from a script tag: `https://assets.bolder.run/storefront.umd.cjs` with the loader in the SDK overview.
- Modules: catalog, cart, checkout, auth, forms, components. Read the page of the one you use.
- Checkout, embedded (slide-out): `storefront.cart.checkout((err, url) => openCheckout({ checkoutUrl: url }))`, then `session.on('success' | 'closed', ...)`. Hosted redirect: pass `return_url` in the checkout link and call `handleReturn()` on the way back. Details: `/frontend/sdk/checkout.md`.
- Browser code only uses `public` data (catalog read). Never put an admin token in browser code.

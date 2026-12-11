---
name: developer
description: Build on the Bolder commerce platform. Use when the user wants to create or edit a Bolder theme (Liquid, hosted storefront), build a headless storefront or checkout with bolder-storefront, call the Bolder v2 API from code, use the `bolder` CLI, or set up webhooks.
---

# Bolder developer

Bolder (formerly Bootic) is commerce infrastructure: a REST/HAL API (`/v2`), a CLI, JS SDKs and hosted Liquid themes. Docs are agent-readable: add `.md` to any page URL on https://developers.onbolder.com (for example `/cli.md`), and the full index is at https://developers.onbolder.com/llms.txt. Fetch the relevant page before writing code you are unsure about.

## Pick the path

| The user wants | Use | Read |
|---|---|---|
| A hosted storefront design | Liquid theme + `bolder` CLI | [references/themes.md](references/themes.md) |
| Their own site (React, Astro, static HTML) with Bolder cart and checkout | `bolder-storefront` + `bolder-checkout` | [references/headless.md](references/headless.md) |
| Scripts, sync jobs, integrations, webhooks | `bolder-api-client` or the REST API | [references/api.md](references/api.md) |

## Setup

    npm install -g bolder-cli      # the `bolder` command
    bolder login                   # browser login (PKCE), run by the user
    bolder shops use               # pick the default shop
    bolder check                   # confirm the API connection

- `BOLDER_TOKEN` overrides any stored login (use it in CI). Never print, log or commit tokens.
- Humans get tokens at https://start.onbolder.com/dev/credentials. Do not send them to `auth.onbolder.com`.
- Scopes are granular (`products.read`, `orders.write`, `store.write`...). A 403 "Access denied" usually means the token lacks the scope: say which one, do not retry.
- Say "site" for the hosted running thing (preview site, live site) and "theme" for the code you edit.

## Rules

- Run `bolder <command> --help` for exact flags; do not guess them.
- Work on the preview site (`bolder dev`), never push to the live site (`push -p`, `publish`) unless the user asked.
- Before anything that changes live data (publishing, shop settings, webhook subscriptions, batch price, stock, tag or order updates), show the user exactly what will change and wait for their approval.
- Examples must use real APIs. `bolder-api-client` has no `orders.create`: use `bolder.client.post('/orders', body)`.
- Check what exists in the user's project before scaffolding: `.bolder.json` means the directory is already bound to a shop and theme.

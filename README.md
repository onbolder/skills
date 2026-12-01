# Bolder skills

Agent skills for working with [Bolder](https://onbolder.com). Docs: https://developers.onbolder.com/skills

| Skill | For |
|---|---|
| `developer` | Building themes, headless storefronts and integrations with the Bolder CLI, API and SDKs |
| `store-management` | Running a store with an agent: catalog, stock, orders |

## Install

    npx skills add onbolder/skills --skill developer
    npx skills add onbolder/skills --skill store-management

Each skill is a folder in `skills/` with a `SKILL.md` and optional `references/`.

## Contributing

Facts in these skills come from the [developer docs](https://developers.onbolder.com) and the `bolder-cli` / `bolder-api-client` source. Keep `SKILL.md` short and link to `.md` versions of docs pages for detail.

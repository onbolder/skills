# Hosted themes (v2)

Source: https://developers.onbolder.com/frontend/themes/structure.md and https://developers.onbolder.com/cli/guides.md

## Structure

    theme.yml                  name and `structure: v2`
    layouts/default.liquid     wraps every page (required, the only required file)
    templates/<page>.liquid    home, products, product, page, form, blog, post, cart, comparison, 404
    sections/ partials/ data/  sections, `{% include_partial 'x' %}` snippets, `{{ data.x }}`
    locales/<lang>.json        `{{ 'key' | t }}`
    public/                    everything the browser loads (CSS, JS, images, fonts), any depth

- Liquid goes in the named folders as `.liquid`; browser files go in `public/`. Link them with `{{ 'css/style.css' | public_url | stylesheet_tag }}`.
- File names in `layouts/`, `templates/`, `locales/`, `data/` have no dots and no subfolders.
- `default.liquid` must print `{{ content_for_layout }}`, have `{% bolder_header 'v2' %}` in `<head>` and `{% bolder_footer 'v2' %}` before `</body>`.
- A page without a template answers 404. A v2 theme is standalone: nothing is inherited.
- CSS/JS over 64 KB and `*.min.*` are uploads. No SCSS or LESS.
- Template reference (drops, tags, filters): https://developers.onbolder.com/frontend/themes/drops.md, `/tags.md`, `/filters.md`.

## Workflow

    bolder new my-theme     # hosted theme: from an existing theme or the empty v2 scaffold
    bolder dev              # create the preview site (copy of live); needed after an empty scaffold
    bolder lint             # structure, names, sizes, public_url refs
    bolder diff             # local vs remote
    bolder push [file]      # upload changed files
    bolder watch            # push on save
    bolder pull             # download the site's files
    bolder publish          # make the preview site live (ask the user first)

Preview at `/preview/dev` on the shop. `bolder pair` binds an existing directory to a shop and theme. `sync` is two-way, newest wins: avoid it on a theme someone else edits.

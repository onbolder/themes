# Blank: a minimal Bolder v2 theme

A small hosted Bolder theme that renders every page. Copy it, then build on it.

## Start here

The home page (`templates/home.liquid`) is made of partials:

| Partial | What it shows |
|---------|---------------|
| `partials/welcome.liquid` | Getting-started message. **Remove it before going live.** |
| `partials/featured-products.liquid` | The first 8 products |
| `partials/collection-list.liquid` | Links to the shop's collections |
| `partials/product-card.liquid` | One product in a grid, also used by `templates/products.liquid` |

**One rule: Liquid goes in the named folders, and anything the browser downloads goes in `public/`, at the path you want it served from.** The root only holds `theme.yml` (and this README, which isn't uploaded).

```
theme.yml                  name, and `structure: v2`
layouts/default.liquid     wraps every page (more layouts below)
templates/<page>.liquid    one file per kind of page (table below)
sections/<name>.liquid     blocks placed per page from the theme settings
partials/<name>.liquid     reusable snippets: {% include_partial 'name' %}
data/<name>.json|yml       data for templates: {{ data.<name> }}
locales/<lang>.json        translations: {{ 'titles.cart' | t }}
public/                    CSS, JS, images, fonts... any folders you like
```

## Pages and their templates

| Page | Template |
|------|----------|
| Home (`/`) | `templates/home.liquid` |
| Product lists (`/products`, collections, tags, vendors, search) | `templates/products.liquid` |
| Product (`/products/<slug>`) | `templates/product.liquid` |
| Shop pages (`/<slug>`) | `templates/page.liquid`, or `templates/page-<slug>.liquid` for one page |
| Forms | `templates/form.liquid` |
| Blog / post | `templates/blog.liquid` / `templates/post.liquid` |
| Cart (`/cart`) | `templates/cart.liquid` |
| Product comparison | `templates/comparison.liquid` |
| Not found | `templates/404.liquid` |

Keep only the templates for the pages your shop uses: a page without a template answers 404 (with `templates/404.liquid`, or a plain built-in page inside your layout). `layouts/default.liquid` is the one file every theme needs. A theme is exactly its files: installing one copies all of them, nothing is inherited.

## Layouts

`layouts/default.liquid` wraps every page. It must call `{% render_content %}`, which prints the page's template and its sections, and include `{% bolder_header 'v2' %}` inside `<head>` and `{% bolder_footer 'v2' %}` before `</body>` (they load the cart, checkout and platform scripts).

A page uses the first layout that exists, in this order:

1. `layouts/logged-in.liquid`, for logged-in customers
2. `layouts/page-<slug>.liquid` (shop pages only)
3. `layouts/<page>.liquid`, named like the page's template, e.g. `layouts/products.liquid`
4. `layouts/default.liquid`

Liquid files are `.liquid`, and file names in `layouts/`, `templates/` and `locales/` can't contain dots.

## Files in `public/`

Each file is served at its path under `public/`. Link to it with `public_url`:

```liquid
{{ 'css/style.css' | public_url | stylesheet_tag }}
<img src="{{ 'images/home/welcome.png' | public_url }}" alt="">
```

Inside CSS, use plain relative paths (`url(../images/hero.png)`). Bolder versions every `public/` URL for you, so browsers and the CDN never serve a stale file.

CSS and JS files up to 64 KB are editable in the Bolder admin. Bigger ones, minified builds (`*.min.css`, `*.min.js`) and images or fonts are stored as uploads: they work the same, but are edited by replacing the file. Uploads can be up to 2 MB (5 MB for videos).

## Translations

`{{ 'key' | t }}` looks the key up in `locales/<lang>.json` for the shop's language, then in Bolder's built-in strings. So a theme only needs the keys it adds or changes.

## Working locally

With the Bolder CLI: `bolder pull` / `bolder push` / `bolder watch` sync this folder with a shop's theme, `bolder mv <from> <to>` renames or moves a file or folder in `public/` (on both sides, keeping its edit history), and `bolder lint` checks the structure before you push.

## Reference

Every Liquid object, filter and tag: https://developers.onbolder.com/frontend/themes

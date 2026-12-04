# Kickstart: a complete online shop to build on

A plain, hosted Bolder v2 theme with every page and the usual home sections. No build step, no theme JavaScript file, one stylesheet. For the structure rules of v2 themes see https://developers.onbolder.com/frontend/themes/structure

## Make it yours

- **Look:** edit the variables at the top of `public/css/theme.css` (font, colours, radius, spacing, width; Geist is loaded from Google Fonts in `layouts/default.liquid`). Button colours come from the shop's cart settings (`--button-bg`, `--button-text`).
- **Texts:** `locales/es.json` and `locales/en.json`. Section texts are edited per shop in the admin.
- **Settings:** declared in `theme.yml`, read as `theme.*`, `header.*`, `footer.*` and `view.*`.

## Files

```
layouts/default.liquid     every page: header, content, footer, cart modal
templates/<page>.liquid    one per page
partials/                  shared pieces
  header, footer
  product-card             one product in a grid
  product-list             paginated grid of `products`
  product-row              up to 4 products: with heading:'key', items:list
  post-card                one blog post
  relations                a product, page or post's related items
sections/                  blocks placed per page from the theme settings
public/css/theme.css       all styles
```

## Sections

`{% render_content %}` in the layout prints each page's template and the sections configured for that page.

`main-gallery`, `banners`, `product-list`, `image-and-text`, `call-to-action`, `questions-and-answers`, `blog-posts`, `subscribe`, `embedded-form`.

Section and partial names use dashes; setting keys use underscores.

To add one, create `sections/<name>.liquid` ending in a `{% schema %}` block. The home page defaults are under `defaults.sections.home` in `theme.yml`.

## Shop content it reads

| What | Used for |
|------|----------|
| Menus `main` and `footer` | header and footer (changeable in settings) |
| Galleries `welcome` and `categories` | home hero and banners |
| Collection `featured` | home product list |

## Hooks the platform looks for

Keep these when changing markup, or the feature stops working:

| Selector | Feature |
|----------|---------|
| `#search-input`, `#search-popover` | live search |
| `.cart-link`, `#cart-units` | cart modal and counter |
| `.login-icon` | account menu |
| `.delivery-setup-toggle` | delivery setup |
| `.products`, `.product-item[data-product-id]`, `.product-image` | favorites, comparison picker |
| `.product-with-dynamic-price` | price updates on variant or quantity change |
| `#product-images`, `#main-image`, `.product-asset` | image switching and zoom |

## Left out on purpose

Faceted product filters, product quick view, breadcrumbs, blog search, stock by branch, share button and image hotspots. Add what your shop needs.

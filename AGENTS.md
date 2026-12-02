# Building a Queek theme

This repository is one theme for Queek storefronts. The repository root is the theme folder:
Liquid templates and sections, JSON and CSS. Queek renders them on the server with the store's
data. The contract it is checked against is `docs/THEME.md`; read it before changing anything.
The guides are at https://docs.usequeek.com/docs/themes (every page as Markdown:
https://docs.usequeek.com/llms.txt).

## Commands

- `npm run check` — the rules Queek runs on submission. It is the judge: work until it
  reports no errors. It also lists the checks only Queek can run. `npx queek theme check --json`
  prints the same findings for a tool.
- `npm run package` — the zip to submit

## What fails a submission

- Any code Queek would run: TypeScript, packages, server files, an inline `<script>`, an `on*`
  handler. A theme is Liquid, JSON, CSS, fonts and images in the contract's folders
  (`upload/files`, `liquid/no-inline-script`).
- A Liquid tag or filter outside the contract's lists: no `include`, `form`, `paginate`, `section`
  (`liquid/unsupported-tag-filter`).
- Posting to the cart, reading sign-in tokens or cookies, or calling checkout or account
  endpoints. The cart changes through `Queek.cart` or `data-queek-action` only
  (`liquid/cart-uses-api`, `liquid/js-boundary`).
- CSS outside `.theme-<slug>`, or CSS for the checkout, sign-in or account markup
  (`liquid/css-scoped`, `liquid/no-core-flow-styles`).
- Hard-coding anything a merchant or Queek must be able to replace: store names, copy,
  prices, contact details. Take it from the section's settings or the `shop` object; render
  nothing when it is empty (`theme/vendor-facts`).
- Template copy that names the demo store, a place, a price amount, an offer or coupon
  code, opening hours, a promise only the vendor can make (delivery or reply times,
  returns, guarantees), a founding date, or an email or phone number
  (`theme/template-copy`). Queek publishes a template's copy onto new stores unchanged.
- The starter's placeholder products and photos (`theme/placeholder-content`). Every
  template needs its own products and licensed photos — never another store's or a brand's.
- A raw `<img>` (draw images with `| image_tag`), a remote font or stylesheet (ship font files in `fonts/`),
  or a hard-coded word (every string is `{{ 'key' | t }}` with its English in `locales/en.default.json`).

## Templates and designs

A template is one business (food, hair); each demo store is a design of a template:
`demo.json` (the main one) and `demos/<id>.json`, declared in `theme.config.json` with its
`template` key and `for` keys from `docs/business-vocabulary.json`. A whole business leads with
its category (`fashion`); a niche names only its product keys. No two designs may share a home
page. Each needs about, sales and landing pages and a description of at most 300 characters.

## Sections

Every section is `sections/<type>--<variant>.liquid` and ends with a `{% schema %}` naming its
settings. `config/settings_schema.json` holds `theme_info` (name, slug, version, design tokens) and
`core_variants`. The cart drawer, the cart lines and the search results are the sections
`cart-drawer`, `cart-items` and `predictive-search`. Pages place Queek's components as islands
(`{% island 'add-to-cart', product: product.p_id %}`).

## Style

Style from the design tokens (`var(--brand-*)`, `var(--font-*)`), never fixed colours, and put
every selector under `.theme-<slug>`. Use logical properties (`margin-inline-start`). Any
structure is allowed if `npm run check` passes.

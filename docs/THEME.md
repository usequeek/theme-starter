> **This is the contract every Queek theme is checked against when it is submitted.**
> You work with `npm run check` (the same rules, as `queek theme check`) and `npm run package`,
> and your theme is this repository's root: its folders and `theme.config.json`.

# Theme Specification

A Queek theme is **Liquid files, JSON, CSS, browser scripts, fonts and images**. It has no server code and no framework: Queek renders your Liquid on the server with the store's data, and the theme's repository root is the theme folder. This document is the contract the checker and the storefront hold every theme to.

## Building from outside this repo

The guides are at https://docs.usequeek.com/docs/themes. This document is the contract they link to.

Start with **`npm create @usequeek/theme my-theme`**. It copies the public [theme starter](https://github.com/usequeek/theme-starter) and installs the tools, `@usequeek/cli` ([github.com/usequeek/theme-tools](https://github.com/usequeek/theme-tools)):

```bash
npm create @usequeek/theme@latest my-theme -- --templates laundry --tags minimal
cd my-theme
npm run check     # queek theme check: this document's file rules, on your machine
npm run package   # queek theme package: the zip Queek checks and stores
```

It walks you through name, templates, primary, categories, tags, pages and AI assistants. Every answer is also a flag, so the whole thing can be scripted (`npm` needs `--` before them; a terminal just asks):

```
--name <text>          theme name (default: the folder name)
--templates <keys>     businesses to make templates for, comma-separated (required with --yes)
--primary <key>        the main template (default: the first)
--categories <keys>    business categories (default: the templates')
--tags <tags>          1–6 tags for the look (required with --yes)
--pages <list|none>    extra pages: contact, faq (default: both)
--ai <list>, --no-ai   AI assistants: claude, gemini (default: both; AGENTS.md unless --no-ai)
--pm <npm|pnpm|yarn|bun>, --no-install, --no-git
--yes, -y              never prompt; take the default for everything else
--dry-run              print what would be written; write nothing
--force                allow a folder that is not empty
--template <source>    another starter: a giget source or a local folder
```

`--help` prints the current list from the installed `@usequeek/create-theme`; trust that over this copy if the two ever drift.

Everything below applies as it is: the starter ships the skeleton theme at its root, this document (as `docs/THEME.md`) and the business vocabulary (`docs/business-vocabulary.json`). Send the finished theme as the zip from `npm run package` (see [Submit your theme](https://docs.usequeek.com/docs/themes/submit)).

The rules that get a theme rejected are not style preferences. Never reach the checkout, the account or the sign-in token, never print a script of your own into a page, never hardcode data a real store supplies. A section with hardcoded products looks perfect against demo data and is empty on a live storefront.

## Build a theme in six steps

```bash
# 1. Scaffold from the skeleton: never from a finished theme
npm create @usequeek/theme my-theme

# 2-5. Build. Then, whenever you want to know where you stand:
npm run check                             # what would block publication, and why
npx queek theme check --json              # same, for an agent to iterate against
```

**2. Write the layout, templates and sections.** They are Liquid. Data arrives as objects (`product`, `collection`, `section.settings`, `shop`, `cart`): see [Theme contract](#theme-contract). You never fetch, never post a form to the cart, never write the store: Queek owns behaviour so every theme gets the same fixes. Where a page needs behaviour (a variant picker, the add button, the shopper's metafields), you place an *island*.

**3. Declare each section in its `{% schema %}`.** One file per variant, `sections/<type>--<variant>.liquid`, with the settings it reads. Queek builds the section library, the merchant's editor fields and its AI's picks from those schemas. A setting nothing reads is noise, and a setting the template reads but the schema does not declare is a field no merchant can fill (see [Manifest](#manifest)).

**4. Style from design tokens.** Read the store's tokens through `var(--brand-*)` and `var(--font-*)` with a fallback, and scope every selector under `.theme-<slug>` (`liquid/css-scoped`). A hardcoded colour is a dial that does nothing in the merchant's editor.

**5. Rewrite `demo.json`.** It is not filler. A vendor previews it before choosing your theme, and Queek composes real stores from it. Reference art on any public URL; Queek rehosts it when your theme is published.

**6. Submit.** See [Submitting a theme built outside this repo](#submitting-a-theme-built-outside-this-repo).

When this document and the checker disagree, the checker is the contract.

## Core Principle

**Themes own design. Queek owns logic.**

Themes provide markup, layout and styling. They never implement sign-in, the cart, checkout or any API call. Those live in Queek and reach a theme as objects to print, `data-queek-*` attributes to bind, and islands to place.

---

## What themes CAN do

- Render any layout (sidebar, split-screen, single-page, multi-page) in Liquid
- Print the objects Queek hands each template (see [Theme contract](#theme-contract)), with every Liquid tag and filter listed there
- Style the `.core-*` CSS classes Queek's own components emit (blocks, metafields, the credit), scoped under `.theme-<slug>`
- Place islands: Queek components inside your markup (`{% island 'add-to-cart', product: product.p_id %}`)
- Open and close the cart drawer, the search finder and quick view with `data-queek-action` and `data-queek-overlay`, and show the cart count with `data-queek-bind`
- Draw every image with `| image_tag`: it writes width and height, serves the right size to each screen, and draws a Smart Placeholder when the slot is empty (see [Smart Placeholders](#smart-placeholders))
  - Give product and collection card images `intent: 'card'`: they are lazy by default. The page's main image passes `preload: true`.
  - A photograph a merchant uploads (a banner slide, an image field of a section) needs nothing more: pass the field.
- Read product photographs from the one ordered list: `product.featured_image`, `product.hover_image` and `product.media_frames`
- Style framework-owned blocks via `.theme-<slug> .core-block-*` scoped selectors (see [Framework-Owned Blocks](#framework-owned-blocks))

## What themes MUST NOT do

- Hold code Queek would run: TypeScript, packages, server files. An upload is Liquid, JSON, CSS, browser scripts, fonts and images, in the folders of [Required Files](#required-files) (`upload/files`)
- Use a tag or filter outside the lists in the contract: no `include`, `section`, `sections`, `form`, `paginate`, `layout`, `stylesheet` or `javascript` tag, and no `img_url`, `pluralize` or `color_*` filters, and no filter Queek does not list below (`liquid/unsupported-tag-filter`)
- Print a `<script>` other than `application/json`, an `on*` handler, `srcdoc`, a `javascript:` URL, `<base>` or `<meta http-equiv>` (`liquid/no-inline-script`)
- Print `data-qk-*` attributes: the adapter owns them (`liquid/reserved-attribute`)
- Style anything outside `.theme-<slug>`, or the checkout, sign-in and account markup Queek draws itself (`liquid/css-scoped`, `liquid/no-core-flow-styles`)
- Post to cart URLs, write the cart store or browser storage, or call checkout, account or sign-in endpoints from a script (`liquid/cart-uses-api`, `liquid/js-boundary`)
- Load images, media or stylesheets from another host (`liquid/remote-asset`): ship them in the theme, or use the store's own media
- Re-implement a framework-owned block: they are Queek's; themes style them with CSS only (see Framework-Owned Blocks below)
- Generate variant thumbnails: Queek's build pipeline handles this centrally (see Variant Thumbnails below)
- Reference a local file from `demo.json`: use a public image URL; Queek rehosts it when your theme is published (see Demo Art Hosting below)
- Load fonts from a remote stylesheet: ship the files in `fonts/` (see [Fonts](#fonts))
- Print a hardcoded word: every string comes from `{{ 'key' | t }}` (see [Locales](#locales))
- Compute prices: print the `Money` Queek gives you (`{{ product.price | money }}`). Display equals charge, and the number on the page is the number the shopper pays
- Link a demo store to a page it does not have: missing pages are real 404s. Every menu item, block link and markdown link in `demo.json` and `demos/*.json` must open a page of that store

---

## Submitting a theme built outside this repo

Send the zip from `npm run package` (it holds the theme's files and never `node_modules`, `.queek` or `.git`) to the Queek team. Queek unpacks it in an isolated process with no network, runs the same rules as `npm run check` plus the few only it can run, and publishes only if every blocking finding is clear. **All or nothing**: a rejected submission leaves nothing behind, so a half-registered theme can never render holes in a vendor's store. The rules only Queek can run (divergence from Queek's own themes, the render probe, the art and screenshot upload) are listed at the end of `npm run check`'s report.

**Assets.** Build against whatever public image host you like. Queek moves your demo art onto its CDN before it validates, and rewrites `demo.json` to match. You never need Queek's storage credentials, and Queek satisfies the "no foreign hosts" rule for you. A dead or unreachable image fails the submission: it is named, and nothing is published. Queek records each uploaded screenshot in `screenshots.json`; leave that file as it is.

---

## Starting a new theme

```bash
npm create @usequeek/theme my-theme
```

It scaffolds from **the skeleton**: the contract with no design in it. Semantic markup, token-wired CSS, correct data binding, one variant per scope. It rewrites every identity reference (the slug in `theme.config.json` and `config/settings_schema.json`, the `.theme-<slug>` root class, the CSS prefix, the demo profile), one name everywhere. What the checks report for a fresh theme is your to-do list (see [Placeholder content](#placeholder-content)), so every later failure is about your work rather than the skeleton.

**Do not start from a finished theme.** Whatever you start from you inherit, and inherited design is the thing nobody goes back and rewrites. Start from the skeleton and let the rules tell you what is missing.

It gives you a working theme, not a designed one. What you own from there: the tokens and CSS, the layout and chrome, the sections, and **`demo.json`**: it is still the skeleton's store, and it is both what vendors preview and what Queek composes real stores from. Replace the art.

---

## Required Files

```
theme.config.json         # Name, slug, author, version, tags, rank, templates and designs (`categories` are derived from the templates' `for`; a typed list is ignored)
config/
  settings_schema.json    # theme_info (identity, tokens) and core_variants (see Manifest)
layout/
  theme.liquid            # One root element carrying .theme-<slug>, around {{ content_for_layout }}
templates/                # One file per page type a store opens
  index.liquid  page.liquid  product.liquid  collection.liquid
  blog.liquid  article.liquid  gallery.liquid  cart.liquid
sections/                 # One file per variant, <type>--<variant>.liquid, each with a {% schema %}
  header--<variant>.liquid  footer--<variant>.liquid      # a default of each
  products--<variant>.liquid  categories--<variant>.liquid
  gallery--<variant>.liquid   contact--<variant>.liquid
  cart-drawer.liquid  cart-items.liquid  predictive-search.liquid    # required: the cart and search are the theme's
snippets/                 # Partials, reached only through {% render %}
assets/
  theme.css               # Design tokens and your styling, every selector under .theme-<slug>
locales/
  en.default.json         # Every string the theme prints (see Locales)
demo.json                 # Preview data: the main design (see Homepage Requirement)
demos/<id>.json           # Optional alternative designs (see Designs)
theme.jpg                 # Main design's screenshot, 1280x800; theme.png also works
screenshots.json          # Written by Queek when it uploads your screenshots; leave it as it is
```

`upload/files` rejects what the folders above do not hold, a missing `theme.config.json`, and a tree past its limits (1,000 files, 5 MB a file, 50 MB in all). `liquid/file-name` rejects a missing `templates/cart.liquid`, `sections/cart-drawer.liquid`, `sections/cart-items.liquid` or `sections/predictive-search.liquid`, and any section or template whose name Queek does not render. `liquid/schema-valid` rejects a missing `config/settings_schema.json`. A page type with no template is drawn by Queek's own plain page, so ship all eight, as the starter does.

### Optional files

```
  templates/shop.liquid               # The /shop page (see Shop and collection pages); Queek draws its own when absent
  templates/list-collections.liquid   # The collections index; Queek draws its own when absent
  templates/search.liquid             # /shop?q= results; else shop.liquid
  templates/policies.liquid  metaobject.liquid  metaobject.<type>.liquid  404.liquid  password.liquid
  templates/<type>.<suffix>.liquid    # Alternates for product, page, collection and article (the merchant picks one per resource)
  sections/quick-view.liquid          # Quick view; without it the action opens the product page
  sections/blog--<variant>.liquid  subscribe--<variant>.liquid   # more section types
  fonts/                              # Font files and fonts.css (see Fonts)
  demos/<id>.jpg                      # Screenshots of the other designs
```

---

## Theme contract

### The layout

`layout/theme.liquid` is exactly one root element carrying `class="theme-<slug>"` around `{{ content_for_layout }}` (`liquid/layout-single-root`). Only its `class`, `id` and `data-*` attributes survive. The header and footer are not included from the layout: Queek renders the header and footer sections you ship and places them around the page. The layout and every section render with the store's objects in scope, and the layout may carry a `{% style %}` tag that sets theme variables from settings (`.theme-<slug> { --name: value; }`, nothing else: `liquid/style-vars`).

### Templates and the objects they read

Every template can read the chrome objects. A template reads the page object of its own page type, and a section reads `section`.

| Object | Fields |
|---|---|
| `shop` | `name`, `slug`, `tagline`, `description`, `email`, `phone`, `address`, `logo`, `banner`, `currency`, `zero_price`, `country_code`, `year`, `rating` |
| `settings` | `tokens`, `display`, `header` (`show_search`, `show_cart`, `show_account`, `show_offers`), `footer` (`heading`, `tagline`, `columns`, `socials`, `copyright`), `pages` (`shop`, `collections`, `blog` headings) |
| `linklists` | `header`, `footer`, ...: `{ links: [{ title, url, type, links: [...] }] }`. No `active` flag: bind `data-queek-active` |
| `header` | `announcement` `{ enabled, link, messages[] }` |
| `localization` | `language` `{ iso_code, dir }`, `available_languages[]`, `market`, `available_markets[]` |
| `routes` | `root_url`, `shop_url`, `collections_url`, `blog_url`, `policies_url`, `cart_url`, `account_url`, `login_url`, `checkout_url` |
| `request`, `template` | `request.path`, `page_type`, `locale`; `template.name`, `template.suffix` |
| `product` (product) | `id`, `p_id`, `handle`, `title`, `excerpt`, `description`, `url`, `price`, `compare_at_price`, `price_min`, `price_max` (Money), `price_varies`, `saving_percent`, `available`, `featured_image`, `hover_image`, `images[]`, `media_frames[]`, `options[]`, `options_with_values[]`, `variants[]`, `selected_or_first_available_variant`, `addons[]`, `categories[]`, `rating`, `review_count`, `reviews[]`, `metafields` |
| `collection` (collection) | `id`, `handle`, `title`, `description`, `image`, `url`, `products[]`, `products_count` (nil when the store hides counts), `pagination`, `metafields` |
| `collections` (collection list, shop) | a list of `collection` without products; on `/shop`, the category tree |
| `page` (page, index, gallery) | `id`, `handle`, `title`, `excerpt`, `cover_image`, `tags`, `show_title`, `blocks[]` (type and variant of each content block), `type` |
| `blog` (blog) | `articles[]`, `categories[]`, `active_category`, `pagination` |
| `article` (article) | the `page` fields plus `url`, `published_at`, `author`, `categories`, `related[]`, `metafields` |
| `search` | `terms`, `results` `{ products[], categories[], collections[] }`, `results_count`, `pagination` |
| `cart` | only in the `cart: true` sections: `item_count`, `items[]` (`key`, `title`, `variant_title`, `quantity`, `price`, `line_price`, `image`, `addons`), `total_price`, `original_total_price`, `total_discount`, `discount_codes[]` |

Never provided: a signed-in customer, an order, addresses, `checkout`. There is no `<head>` to write: Queek owns it.

### Value objects

| Object | Fields |
|---|---|
| `Image` | `url`, `alt`, `width`, `height`, and the sizes Queek serves (used by `image_tag` and `image_url`) |
| `Money` | `amount`, `currency`, `formatted`, `formatted_with_currency`, `formatted_without_currency`. Every amount is one; the `money*` filters print what Queek computed |
| `Date` | `iso`, `short`, `long`, `month_year`, `relative` |
| `Pagination` | `current_page`, `per_page`, `has_more`, `previous_url`, `next_url`. There are no totals: draw Previous and Next |

Every URL that reaches a template is checked: only `http:`, `https:`, `mailto:`, `tel:`, relative paths and `#anchors` survive; anything else becomes empty.

### Sections

A section is `sections/<type>--<variant>.liquid`: a type from `header footer subscribe gallery products categories content contact blog`, a lowercase variant name, and one `{% schema %}` (see [Manifest](#manifest)). `section.settings` holds what the merchant filled; `section.products`, `section.collections` and `section.articles` arrive already scoped (the collection, ids, sort and limit the merchant chose). A `products--*` section prints `data-queek-product="{{ product.p_id }}"` on each product it draws (`liquid/product-marker`). Queek renders the page's sections in order and wraps each in `<div class="qk-section" data-qk-section="<type>--<variant>">`.

Three standalone sections have no variant: `cart-drawer`, `cart-items` and `predictive-search` (required), and `quick-view` (optional). A section that declares `"cart": true` in its schema is filled with the shopper's own cart after the page loads.

Queek draws the framework-owned blocks itself (see Framework-Owned Blocks), and `content/default` and `subscribe/inline|floating|modal`: a section file for one is rejected (`liquid/no-framework-section`); declare them under `core_variants` instead.

### Islands

An island is a Queek component placed inside your markup:

```liquid
{% island 'add-to-cart', product: product.p_id %}
```

Arguments are scalars. An island must not sit inside an element the HTML parser moves (`p`, `a`, `button`, `label`, headings, table parts, `select`): `liquid/island-placement`.

| Island | Arguments | Notes |
|---|---|---|
| `page-blocks` | none | The page's content blocks, in order. `index`, `page`, `gallery` and `article` place it |
| `variant-picker`, `add-to-cart` | `product` | Optional: a theme may draw its own purchase form |
| `product-metafields` | `product` | Required on every `product*.liquid` |
| `app-blocks` | `target`, `product` | Apps a store installed |
| `powered-by` | none | Required in every footer (see [Attribution](#attribution)) |
| `language-switcher`, `market-switcher` | `variant`, `side`, `class_name` | Only when `theme_info` says `"theme"` |
| `follow-card`, `subscribe-form` | `display`; `heading`, `tagline`, `cta`, `layout` | |
| `post-meta`, `post-categories`, `blog-share`, `blog-related`, `blog-category-filter`, `blog-pagination` | `class_name`, `heading`, `variant` where they read one | Blog pages |

### Overlays and bindings

The cart drawer, the search finder and quick view are theme sections inside a container marked `data-queek-overlay="cart|search|quick-view"`. The runtime gives every such container the same accessible behaviour (hidden, focus trap, Escape to close, scroll lock) and fills the section named by `data-queek-section` into it: the drawer after every cart change, the finder as the shopper types.

| Attribute | Behaviour |
|---|---|
| `data-queek-action="open-cart\|open-search\|quick-view\|close"` (+ `data-product`) | Opens or closes the matching overlay |
| `data-queek-action="open-account\|open-orders\|open-auth\|consent-preferences"` | Queek's own sign-in and account (not themeable) |
| `data-queek-bind="cart-count\|cart-subtotal"` | Text kept in sync |
| `data-queek-auth` | Sets `data-signed-in` |
| `data-queek-active` on a link | Sets `aria-current="page"` from the address |
| `data-queek-price`, `data-queek-compare-price`, `data-queek-stock`, `data-queek-variant-image` (+ `data-product`) | Follow the selected variant |
| `data-queek-countdown="<iso>"`, `data-queek-announcement` | Countdown text; the announcement's rotation |
| internal `<a href>`, `<form method="get">` | Soft navigation |

### Browser script

`assets/theme.js` is an optional ES module that runs in the browser after the page loads, never on the server. It reaches the catalogue (public reads), the cart through `window.Queek.cart`, and section rendering through `window.Queek.sections`; `window.Queek` also has `on`/`off` (events `section:load`, `section:unload`, `cart:change`, `variant:change`, `overlay:open`, `overlay:close`), `open`, `navigate`, `t`, `format.money`, `track` and `store`. It must not touch the checkout, the account, sign-in tokens or cookies (`liquid/js-boundary`).

Today Queek serves no browser script from an uploaded theme: `queek theme check` rejects one in `assets/` with "a theme Queek has not marked first-party ships no browser script". Everything above that the runtime does by attribute works without one. A script that is allowed later stays held to the size warnings (10 KB gzip for the script, 100 KB gzip for the CSS: `liquid/asset-size`).

### Tags and filters

Tags: `assign capture case comment cycle decrement doc echo for if ifchanged increment liquid raw render tablerow unless break continue`, `#`, plus Queek's `schema` (the section's settings, rendered as nothing), `island` and `style` (layout only). `include` is off: pass inputs to `{% render %}` as arguments.

Filters: Liquid's standard ones (`abs append at_least at_most base64_decode base64_encode capitalize ceil compact concat date default divided_by downcase escape escape_once find first floor join last lstrip map minus modulo newline_to_br plus prepend reject remove remove_first remove_last replace replace_first replace_last reverse round rstrip size slice sort sort_natural split squish strip strip_html strip_newlines sum times truncate truncatewords uniq upcase url_decode url_encode where`) and Queek's:

| Filter | What it does |
|---|---|
| `t` | `{{ 'cart.title' \| t }}`, `{{ 'cart.items' \| t: count: n }}`: the theme's strings, with `{var}` placeholders and plural forms. A missing key prints nothing |
| `money`, `money_with_currency`, `money_without_currency` | Print a `Money` as Queek formatted it. A bare number prints nothing |
| `image_url`, `image_tag`, `placeholder_svg_tag` | `image_tag` draws the `<img>` for an `intent:` (for example `card`, `card2x`, `section`, `hero`, `thumb`), lazy by default for a card, with a Smart Placeholder when there is no image |
| `asset_url` | The address of a file of `assets/` |
| `link_to`, `handleize`, `handle`, `h`, `json` | An `<a>` (refuses an unsafe URL), a slug, HTML escape, JSON for a `<script type="application/json">` |
| `markdown`, `inline_markdown`, `strip_markdown` | A merchant's text as markup or plain text |
| `benefit_icon`, `video_embed_url` | An icon for a keyword; the embed address of a video link |

Every `{{ }}` output is HTML-escaped once. A runtime error empties the tag it happened in and renders the rest; a syntax error fails the file at check time. `for` stops at 50 iterations. A render that runs past its CPU budget is stopped.

## Component rules

- **The logo is a link home:** `<a href="{{ routes.root_url }}">`, never a button. A button can't be crawled, opened in a new tab or middle-clicked.
- **Menu links come from `linklists`:** each item's `url` is already resolved for the store's own domain, subdomain or path; a hand-built URL breaks on at least one of them.
- **Scope every selector:** every selector in `assets/theme.css`, in a `<style>` element or in a linked stylesheet sits under `.theme-<slug>` (`liquid/css-scoped`), and none names the checkout, sign-in or account markup (`liquid/no-core-flow-styles`). Use logical properties (`margin-inline-start`, `inset-inline-end`) so right-to-left languages mirror without extra rules (`liquid/logical-properties`).
- **A vendor's facts never fall back to your words.** Tagline, address, phone, email and description render nothing when they are empty (`{% if shop.phone != blank %}…{% endif %}`). A store with no phone number must not show the demo's.
- **One announcement region:** the announcement bar keeps a class containing `announcement`: the editor finds the region by it (`liquid/announcement-class`).

## Attribution

Every footer variant places the `powered-by` island, in the theme's own placement and spacing:
`{% island 'powered-by' %}`. Style it through its `core-powered-by` classes; never re-implement its markup
(`theme/footer-shows-powered-by`). A merchant can turn the credit off (Display, "Show Powered by Queek", on by default):
the island hides itself, so a theme still places it on every footer and reads no setting.

The same island also renders the shopper's **cookie preferences** button (`core-consent-link`) for a store that uses
analytics or an ad pixel, once the shopper has chosen. It is how a shopper withdraws consent, so there is nothing to
place and no theme may remove it; `hidden` hides only the attribution. It and the attribution sit in one
`core-powered-by-group` element, so a footer row keeps its child count. Queek gives both a neutral style with no
positioning, and `core-consent-link` reads as one of the footer's small links (inherited size and colour, no underline at
rest, an underline on hover, a middle dot before the credit). If your `assets/theme.css` styles `core-powered-by` (size, weight,
colour, opacity, letter-spacing, case or a border), put `core-consent-link` in the same selector list, `:hover` included, so
the two read as one.

## Shop and collection pages

`templates/shop.liquid` draws `/shop` (optional: Queek draws its own when absent), `templates/collection.liquid` draws one collection, and `templates/search.liquid` (optional) draws `/shop?q=`. Filter, sort, keyword and page are **navigations**: a plain `<form method="get">` and links, each server-rendered. There is no `paginate` tag: the page object carries `pagination` with `previous_url` and `next_url` already worked out, with the sort and keyword kept.

**Props contract.** On `/shop` the template reads `collections` (the category tree) and the products of this page in `collection.products` with `collection.pagination`. A theme that draws its own sort control offers `latest`, `popular`, `price_low` and `price_high`. Pages are walked one at a time: there are no totals, so draw Previous and Next, never "page 3 of 9".

**Design guidance.** Show the product count only when `collection.products_count` is not nil (a store may hide counts). Draw an empty state for a collection and a search with no products. Keep the grid readable with 1 product and with 100.

### `/shop` vs `/collections`

`/shop` is the whole catalogue with its filters; `/collections` lists the collections as cards (`list-collections.liquid`). A collection's own page is `collection.liquid`. They are different pages with different intents: do not make `/collections` a second shop.

## Homepage Requirement

The demo homepage is what a vendor sees when previewing your theme, and what Queek's
automated capture uses for the Section Library thumbnails. A variant the homepage never
shows is one a vendor is offered but has never seen.

**What the check enforces:**

- Every variant you declare is shown at least once in `demo.json`, on the homepage or any
  other page (`theme/demo-completeness`). This covers every scope except `header`, `footer`
  and `subscribe` (only one renders per page), and any variant marked `auto_pick: false`.
  An alternative design that skips one gets a warning, not an error.
- Every section is a block type core renders (`theme/demo-block-types`).
- Every section names a variant your theme declares (`theme/composition-variants`): a section file `sections/<type>--<variant>.liquid`, or a `core_variants` entry.

**What makes a strong demo** (advice, not checked): a homepage of 8 or more sections that
opens on a `gallery` hero and uses each section type your theme offers.

| Section type | Purpose |
|---|---|
| `gallery` | Hero slideshow or editorial banner, first section |
| `products` | A grid and a carousel, to show both layouts |
| `categories` | Collection browser |
| `content` (default) | Rich text / markdown section |
| `content` (promo) | Promo banner with a call to action |
| `content` (brand-story) | Story with an image |
| `content` (testimonials) | Customer quotes |
| `content` (marquee) | Scrolling announcement |
| `button` | Call-to-action link (framework-owned, auto-styled) |
| `divider` | Visual separator (framework-owned) |
| `table` | Specs or comparison table (framework-owned) |
| `video` | Video embed (framework-owned) |

A sparse homepage does not sell the theme, and a variant missing from it has no art in the
Section Library.

### demo.json homepage content structure

```json
{
  "pages": {
    "home": {
      "slug": "home",
      "title": "Home",
      "is_home": true,
      "editor_mode": "sections",
      "content": [
        { "type": "gallery", "variant": "your-default-hero-variant", "data": { "images": [...] } },
        { "type": "content", "variant": "marquee", "data": { "items": ["New arrivals", "Customer favourites"] } },
        { "type": "categories", "variant": "your-default", "data": { "title": "Shop by Collection", "limit": 6 } },
        { "type": "products", "variant": "grid", "data": { "title": "Best Sellers", "sort": "popular", "limit": 8 } },
        { "type": "content", "variant": "promo", "data": { "title": "The seasonal edit", "subtitle": "Our latest picks, together", "cta_label": "Shop now", "cta_link": "/shop" } },
        { "type": "products", "variant": "carousel", "data": { "title": "New Arrivals", "sort": "latest", "limit": 6 } },
        { "type": "content", "variant": "brand-story", "data": { "heading": "Our Story", "body": "...", "image": "...", "align": "left" } },
        { "type": "divider", "data": { "style": "line" } },
        { "type": "content", "variant": "testimonials", "data": { "heading": "What customers say", "items": [...] } },
        { "type": "button", "data": { "text": "View All Products", "url": "/shop" } }
      ]
    }
  }
}
```

Demo copy is template copy: write it so it is true of any store in the business and passes
`theme/template-copy` (see [Templates](#templates)). The example above names no store,
place, price, offer or promise for that reason.

Every variant you declare should appear at least once. If your theme
declares `gallery: [slider, mosaic]`, show both a slider and a mosaic gallery section.

### Demo Art Hosting (MANDATORY)

**Every image in `demo.json` is served from `media.usequeek.com` once your theme is
published. No external image host. No local file.**

Your demo art is not preview-only. Queek publishes it with your theme, keyed
`{type}/{variant}`, and fills real vendor stores with it — a `gallery/mosaic` that
declares five images hands the store builder five, in the order you wrote them. A
vendor's new store opens looking like *your* theme instead of one shared placeholder set.
That means a foreign URL is someone else's CDN serving Queek customers, and a local path
is a file that exists only on your machine.

You do not upload anything yourself. Pick whatever art you like while designing, and
reference it by public URL. When you submit, Queek uploads every image to its CDN and
rewrites `demo.json` to point at the copies. `npm run check` does not flag a foreign
host; the submission run does (`theme/demo-art-hosting`).

Use photography you have the right to publish: your own, or from a source whose licence
allows commercial use. Never another store's or a brand's.

Notes:

- Art is found by **value**, not field name, so art in a bare array (`products[].media.images`)
  is picked up along with `image`, `thumbnail`, `banner`, `avatar`, and friends. Social
  and video links are classified and left alone.
- A dead source URL **fails the submission** and is listed by name. Replace or remove it
  yourself — Queek will not invent art.
- A theme whose demo art is not on Queek's CDN is not published.

Use as many images per section as the variant is designed to show. The count you write
is the count the store builder gets.

---

---

## Framework-Owned Blocks

The following block types are owned by the framework. Queek draws them with identical DOM across every theme:

- **divider** — visual separator
- **embed**: an iframe for any embeddable URL
- **video**: a YouTube or Vimeo link, or a direct video file
- **table** — pricing, specs, comparison tables
- **button** — standalone call-to-action link
- **image** — single image with optional caption
- **content/default** — plain markdown rendering
- **reviews**, **faq**, **callout**, **quote**, **product_qa**: customer reviews, questions and answers, and highlighted text
- **metaobjects**: entries of the vendor's custom content types (see Custom data below)

Themes **style** these blocks via `.theme-<slug> .core-block-*` scoped selectors in `assets/theme.css`:

```css
.theme-my-theme .core-block-button {
  background: var(--my-brand-color);
  font-family: var(--my-font-display);
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

.theme-my-theme .core-block-table__th {
  font-family: var(--my-font-display);
  border-bottom: 1px solid var(--my-accent);
}

.theme-my-theme .core-block-divider__line {
  border-color: var(--my-accent);
  opacity: 0.3;
}
```

You cannot override their behaviour. That is what keeps them consistent across themes. A section file for one of these types is rejected (`liquid/no-framework-section`).

Class-name vocabulary for the blocks you will style most (the others follow the same
`.core-block-<type>__<part>` pattern):
```
.core-block                         /* shared container */
.core-block-divider                 .core-block-divider--line   .core-block-divider--space
.core-block-divider__line
.core-block-embed                   .core-block-embed__wrap   .core-block-embed__frame
.core-block-video                   .core-block-video__wrap   .core-block-video__frame
.core-block-video__el
.core-block-video__placeholder      .core-block-embed__placeholder
.core-block-table                   .core-block-table__wrap   .core-block-table__table
.core-block-table__head   .core-block-table__th   .core-block-table__body
.core-block-table__row    .core-block-table__cell
.core-block-button                  .core-block-button-wrap
.core-block-image                   .core-block-image__figure  .core-block-image__img
.core-block-image__caption
.core-block-content                 .core-block-content__body
```

## Custom data: metafields & metaobjects

Vendors define custom fields (metafields) and custom content types (metaobjects, for example "Designer" or "Care guide") in the merchant dashboard. Queek resolves them on the server; themes only place and style.

**MUST: place `product-metafields` on every product page.** Values arrive on `product.metafields`; the island draws them with their labels. Never fetch them: they are already there.

```liquid
{% island 'product-metafields', product: product.p_id %}
```

It renders nothing when there is nothing to show. `liquid/alternate-template-name` requires the same island on every `product.<suffix>.liquid`. Style the section through `.theme-<slug> .core-metafields*` selectors in `assets/theme.css`.

**MAY: show custom fields on collections, blog posts and variants.** The same fields exist on those owners; values are on `collection.metafields`, `article.metafields` and each variant's own `metafields`. Facts a theme can rely on:

- Values are `{ "namespace.key": value }`, always an object (`{}` when none). Only definitions the merchant marked storefront-visible arrive; a new definition is **private by default**, so an empty object is normal, not an error. Only blog posts (not pages, galleries or policies) carry values.
- Every owner emits the same `core-metafields*` markup, so the selectors you wrote for the product section already style the others.

**MAY: style the `metaobjects` block.** It is framework-owned like the list above: the page renders it when the store has entries, each card linking to `/{type}/{handle}` when that type has entry pages. Style only what it emits:

```
.core-block-metaobjects            .core-block-metaobjects--grid   --list
.core-block-metaobjects__title     .core-block-metaobjects__list   __list--grid   __list--list
.core-block-metaobjects__card-link
```

**MAY: ship `templates/metaobject.liquid`** (or `metaobject.<type>.liquid` for one type) to draw an entry's own page; Queek draws a plain one otherwise. It reads `metaobject` (`handle`, `display_name`, `fields`, `definition`).

**Never** re-implement metafield rendering or fetch `product.metafields`. `$source` references in block data are resolved on the server: block data always reaches a theme as literals.

---

## Fonts

A theme's fonts ship **as files inside the theme** (`fonts/`), never fetched from a font service at build time or on page load.

- **A Google Fonts `@import` in your CSS is rejected.** When it is not the very first rule of the stylesheet the browser drops it, so a store without a matching brand font never gets the theme's fonts at all. When it works, every page waits on a render-blocking request to another origin (DNS and TLS) before any text can paint. If you have one, vendor what the service served: request the CSS2 URL with a desktop browser user agent, download each `woff2` file it names, and keep its `@font-face` rules as they are.

How to add one:

1. Put the `.woff2` files in `fonts/`, one file per subset (latin; latin-ext for currency signs such as ₦ and for accented letters; vietnamese for dotted letters such as Yoruba ẹ and ọ; …).
2. Declare them in `fonts/fonts.css` with `@font-face`: `font-display: swap` and the subset's `unicode-range`, so a browser downloads only the files the page's text needs. Reference each file by a relative `url()`: the packager rewrites it to the file's content hash.
3. Add a size-adjusted fallback face (`src: local("Arial")` with `size-adjust` / `ascent-override` / `descent-override`) so swapping in the real font doesn't shift the layout, and expose the pair as a CSS variable on your theme root: `.theme-<slug> { --my-font: "Jost", "Jost Fallback"; }`.
4. `fonts/fonts.css` is packaged before `assets/theme.css`; to change the order, or to add a stylesheet, list the files in `theme.config.json` under `build.styles`.

Every selector in `fonts/fonts.css` obeys the same rule as the rest of the CSS: `@font-face` rules and rules under `.theme-<slug>` only. Never `preload` a theme font: a preload would download it on every page, whatever the store's theme.

## Locales

Every word your theme prints comes from `{{ 'key' | t }}`, never a hard-coded string. The theme's English lives in `locales/en.default.json`; each other language is a `locales/{lang}.json` file with the same keys (`theme/locale-key-naming`, `theme/locale-file-parity`). Keys are dotted lowercase `scope.thing.state` of at most 40 characters, without hyphens; values are strings or plural maps (`one`, `other`, ...), without HTML. `{variable}` placeholders are filled by `t`'s arguments: `{{ 'cart.items' | t: count: n }}`.

Strings resolve in this order: the merchant's own wording, the theme's `{lang}.json`, Queek's pack for the language, the theme's `en.default.json`, Queek's English. A missing key prints nothing, so every key you print goes in `en.default.json`. Every output of `t` is escaped: there are no HTML strings. The rules in full are in [Translating your theme](https://docs.usequeek.com/docs/themes/translations).

## Smart Placeholders

When a vendor's image field is empty, `image_tag` draws a theme-aware SVG placeholder (brand gradient and a typographic label at the correct aspect ratio). Give it the slot's shape:

```liquid
{{ slide.url | image_tag: intent: 'hero', alt: slide.alt, class: 'my-hero__img', label: slide.title, sublabel: slide.subtitle, width: 1920, height: 800, variant: 'banner' }}
```

**Rules:**
- Use dimensions from your `theme_info.images`: don't invent sizes
- Never gate the image behind `{% if image %}`: always call `image_tag` so the placeholder fires
- `label` should be contextual: the product title on cards, the collection name on category cards, the shop's name on hero slides
- `variant` is one of `photo`, `banner`, `card`, `square`

---

## Variant Thumbnails (MANAGED BY QUEEK — NOT BY THEME AUTHORS)

The merchant editor shows a **Section Library drawer** where vendors browse thumbnails of every variant you declare. **You do NOT generate these thumbnails.** Queek captures them for you.

### How it works (for your understanding: you don't run this)

1. Queek reads your section schemas for declared variants
2. Each variant is rendered in isolation, using your theme's demo data and Smart Placeholders
3. Queek screenshots each render
4. The merchant drawer displays the thumbnails

### What this means for you

- **Do NOT commit variant thumbnails**: Queek generates them
- **DO declare every variant** with a `name`, a `purpose` and, optionally, `default`
- **DO include every variant on your homepage in `demo.json`**: the capture uses your demo data for realistic renders
- **DO draw images with `image_tag` and its placeholder arguments**: thumbnails look better when Smart Placeholders fire (branded gradients vs empty boxes)

---

## Manifest

A Liquid theme has no code manifest. Its metadata lives in two JSON files, and each section declares itself:

- **`theme.config.json`**: the theme's identity for Queek and its templates and designs (see [Templates](#templates)).
- **`config/settings_schema.json`**: a list with two entries, `theme_info` and `core_variants`.
- **A `{% schema %}` at the end of every section file**: its label, purpose, settings and selection metadata.

`name`, `slug`, `description` and `version` appear in both JSON files, and `theme_info.theme_version` must equal `theme.config.json`'s `version` (`upload/files`).

```json
[
  {
    "name": "theme_info",
    "theme_name": "My Theme",
    "theme_slug": "my-theme",
    "theme_version": "1.0.0",
    "description": "One-line theme description for the theme picker",
    "fields_contract": { "content": "structured" },
    "features": ["page_banner", "collection_banner", "announcement_bar", "footer_colors", "button_colors"],
    "images": {
      "gallery_slide": { "width": 1920, "height": 800, "label": "Hero slide" },
      "product_card": { "width": 800, "height": 1000, "label": "Product image" }
    },
    "tokens": {
      "color": { "primary": "#111111", "bg": "#ffffff", "text": "#111111" },
      "type": { "heading_font": "Inter", "body_font": "Inter", "scale_ratio": 1.25, "heading_weight": 600, "heading_case": "none", "heading_tracking": 0 },
      "space": { "density": "comfortable" },
      "shape": { "radius": "soft", "border_weight": "hairline" },
      "elevation": "flat",
      "motion": "subtle",
      "image": { "fit": "cover", "filter": "none", "radius": "soft" }
    },
    "scope_order": ["header", "footer", "products", "gallery"],
    "variant_order": { "products": ["grid", "carousel"] }
  },
  {
    "name": "core_variants",
    "content": [ { "id": "default", "name": "Rich Text", "default": true, "settings": [ { "id": "markdown", "type": "markdown" } ] } ],
    "subscribe": [ { "id": "inline", "name": "Inline", "default": true, "settings": [ { "id": "heading", "type": "string" } ] } ]
  }
]
```

`tokens` is the theme's default look: every dial a merchant can turn. `scope_order` and `variant_order` set the order the editor lists them in. `core_variants` may hold only what Queek renders itself, `content/default` and `subscribe/inline|floating|modal`: Queek keeps the rendering and the theme declares only the label, purpose, settings and editable keys.

### A section's `{% schema %}`

```liquid
{% schema %}
{
  "name": "Promo Banner",
  "default": false,
  "purpose": "A campaign moment: a full-bleed photo with centred words, or photo and words side by side",
  "settings": [
    { "id": "title", "type": "string", "note": "Wrap one word in *asterisks* to set it in the italic." },
    { "id": "layout", "type": "enum", "options": ["overlay", "inline"], "default": "overlay" },
    { "id": "items", "type": "object[]", "of": [ { "id": "quote", "type": "text", "required": true } ] }
  ],
  "editable": ["type", "space.density"],
  "best_for": ["product"], "auto_pick": false, "min_images": 3
}
{% endschema %}
```

**Every variant you declare MUST have:**
- `name`: human-readable name shown in the merchant Section Library
- `purpose`: one sentence, under 80 characters, saying WHEN to use this variant. It is searchable in the Section Library drawer, and Queek's AI reads it when it composes a store, so it is checked as template copy (see [Templates](#templates)).
- `default`: (optional) marks one variant per scope as the default; a scope has exactly one

**Every variant should also declare:**
- `settings`: the fields its template reads, an ordered list of `{ id, type, note?, default?, required?, options?, of? }`. `type` is one of `string`, `text`, `markdown`, `image`, `video`, `url`, `int`, `number`, `boolean`, `color`, `string[]`, `image[]`, `object`, `object[]` or `enum` (`options` required). An image field arrives as an `Image` object and a `url` field as a checked address.
- `editable`: the design-token paths a merchant's edits visibly change in this variant (`["space.density", "image.radius"]`). Declare only the tokens the variant's CSS really consumes through `var(--…)`.

**The theme should also have:**
- a `tokens` block with every dimension set;
- a `subscribe` scope with exactly one default variant. A theme without one silently loses the newsletter app: declare `inline` under `core_variants`;
- a header and a footer section, each a default.

**Bump `version`** (in both files) when you make visual changes to existing variants. This signals Queek to re-capture thumbnails.

---

## Selection Metadata (best_for / auto_pick / min_images)

These three optional per-variant fields tell Queek's AI store builder which variant to pick for each scope when it composes a vendor's homepage. Setting them well is how your theme gets picked *well* instead of by generic defaults. They are id-agnostic: the builder never special-cases a variant by name, only by these fields.

Each goes in the section's `{% schema %}`:

```json
"best_for": ["food", "supermarket", "pharmacy"]
"auto_pick": false
"min_images": 3
```

- **`best_for?: string[]`** — the business buckets this variant is a strong fit for. Boosts this variant's score when the builder composes a homepage for a vendor in that bucket. Omitted = universal (no bucket boost, still eligible). Values MUST be one of these bucket keys, written exactly as shown — no other strings are valid:

  `food` · `supermarket` · `product` · `pharmacy` · `laundry` · `delivery` · `service` · `gas-refill` · `local-market`

- **`auto_pick?: boolean`** — default `true`. Set `false` on special-purpose variants the AI builder must NEVER auto-select for a vendor: review/testimonial screenshot walls, decorative-only galleries, or focused/checkout chrome (e.g. a `minimal` header). Manual selection (by the vendor, or by Queek's AI editing directly) is still allowed — this only blocks the *automatic* first-build pick.

- **`min_images?: number`** — **gallery scope only.** The minimum hero slides this variant needs to look right (e.g. a mosaic collage needs 3). The builder gates on the vendor's actual resolved hero slide count (banner → 1 slide; else up to 5 real product photos; else 1 placeholder) and only offers the variant when there's enough material. Omitted = `1`.

**You SHOULD set `best_for`/`auto_pick` on every gallery/header/footer/products/categories variant** so Queek's AI selects well for every vendor bucket, not just the default. **You SHOULD set `min_images` on every multi-slide gallery variant** (mosaics, filmstrips, collages). **You SHOULD set `auto_pick: false`** on any variant that is special-purpose rather than a general-audience default (review walls, decorative-only galleries, focused/checkout headers).

`npm run check` enforces the shape of these fields for every variant (`liquid/schema-valid`) — `best_for` values must be valid bucket keys, `auto_pick` must be a boolean, `min_images` must be a positive integer. It will NOT tell you if a value is a poor creative fit — that's a design judgment call.

---

## demo.json

It has the shape of a live vendor's data, and the checker holds it to these minimums:

| Field | Minimum | Notes |
|-------|---------|-------|
| `profile.slug` | — | Must match the theme slug |
| `config.theme` | — | Must match the theme slug |
| `products` | 6 | Include galleries, reviews, pricing. Spread `flags.featured` and `flags.is_new`. Every `shop_id` equals `profile.id` |
| `categories` | 3 | Each with an image |
| `posts` | 1 | With cover image |
| `pages` | 4 | `home` and three more; each design also ships `about`, `sales` and `landing` (see Templates) |
| `menus` | 1 | A header menu to the shop, collections, blog and your pages |

<a id="alternative-demo-stores"></a>

### Designs: more than one demo store

A theme can ship more than one demo store. Each store is a **design**. `demo.json` is
the main one (id `default`): the thumbnail, the section-library capture and the
theme's top-level compositions come from it. Each extra design is a file under
`demos/` in the same shape, declared in `theme.config.json` with the **template** (the
business) it belongs to:

```
my-theme/
  demo.json              # the main design: a coffee roastery (template coffee)
  demos/
    foods.json           # design 1 of the foods template: a restaurant & takeaway
    foods.jpg            # its 1280×800 screenshot
    foods-2.json         # design 2 of the foods template: a grill house
    foods-2.jpg
```

```json
{
  "default_demo": { "template": "coffee", "label": "Coffee & café", "design_label": "Roastery", "for": ["foods", "health-wellness-store", "vitamins-supplements", "fitness-recovery"], "description": "…" },
  "demos": [
    { "id": "foods", "template": "foods", "label": "Restaurant & takeaway", "design_label": "Today's pot", "for": ["foods"], "description": "…" },
    { "id": "foods-2", "template": "foods", "design_label": "Grill house", "description": "…" }
  ]
}
```

The second design of the foods template is the same business, a different design: it declares only `id`, `template`, `design_label` and `description`, and inherits the template's `label` and `for`.

- **`id`**: the design id, a lowercase slug. It becomes the URL and the filename, and
  it is what a store saves when a merchant picks it, so **never rename a shipped id**.
  `default` is reserved for `demo.json`.
- **`template`**: the key of the template (the business) the design belongs to,
  **on every design**, `default_demo` included. A lowercase slug, never `default`,
  never renamed once shipped. Template keys and design ids share one namespace: the
  main template's key may not be a design id.
- **`label`**: the business, as a merchant sees it (`Restaurant & takeaway`). It
  names the template, so a template's designs all carry the same one.
- **`design_label`**: what tells this design from the template's others (`Grill
  house`). Required when a template has two or more designs; Queek writes one on
  every design.
- **`for`**: the business slugs the template is the right store for, in the same
  vocabulary as `categories`. Same on every design of a template.

**Design 1** of a template is the design whose id is its key (`foods`; `default` for
the main template). The others follow in `demos[]` order. `label` and `for` are the
template's, declared once on design 1; a later design declares only `id`, `template`,
`design_label` and `description` — it inherits `label` and `for` from design 1.

Once published, every design previews at its own URL under the theme's slug, and every link inside it stays on that design:

| URL | shows |
|---|---|
| `/my-theme` | the **template gallery** (a theme with 2+ templates) |
| `/my-theme~coffee` | the main design, `demo.json` (the main template's key) |
| `/my-theme~foods`, `/my-theme~foods/shop` | design 1 of the foods template |
| `/my-theme~foods-2` | design 2 of the foods template |
| `/my-theme` | the store of a single-template theme (no gallery) |

Queek publishes each design with its own preview URL, home composition, page
compositions and variant images.

What the checker asks of a store, primary or not: the minimums above, art Queek can
host (it rehosts every file on submission), block types core renders, `profile.slug` and
`config.theme` naming this theme, `products[].shop_id` equal to `profile.id`, and a
`profile.id` no other store in the theme uses — the cart is keyed by it, so two
stores on one id would share a cart in the preview. Only the primary is required to
demonstrate every auto-pickable variant; an alternative that skips one gets a
warning, because a store built from it falls back to the primary's art for that
variant.

## Templates

**Theme → template → design.** The **theme** is the look. A
**template** is a business the theme is dressed as (Food, Hair). A **design**
is one concrete store of a template, one demo file: `food` and `food-2` are the Food
template's two designs. "Version" and "preset" are not words Queek uses.

A merchant (or Queek's AI, on their behalf) picks ONE design, and Queek builds
the vendor's store from its layout — its sections and variants, its header and
footer, its dials and each section's `style` — then fills every content slot with the
vendor's own material. The preview at `/<slug>~<id>` is what the vendor gets, content
aside. A theme ships one template per business it serves, and up to three designs of
each.

What each design must carry (`npm run check` rejects a gap):

- **`description`** (`theme/template-description`) — ≤ 300 characters, written
  for a model choosing on a merchant's behalf: who it fits · the look · the
  signature sections · what material it needs to look right. The main design's goes
  in `theme.config.json` → `default_demo.description`; each other design's
  on its `demos[]` entry.

  > "Premium food. Dark, photo-led: full-bleed dish hero, tabbed menu, chef story,
  > reviews strip. Best for restaurants with 6+ strong dish photos."

- **A screenshot** (`theme/template-screenshot`) — `theme.jpg` (or `.png`) for the
  main design, `demos/<id>.jpg` for the rest, 1280×800, the design's first screen,
  (see [theme.png](#themepng)). The AI looks at it before committing. Queek uploads it to
  its CDN when you submit, and publishes that URL as the design's preview image.
  Re-capture a screenshot after a design changes.
- **`for`** (`theme/template-business`) — the business the template is for, in the
  platform's vocabulary only (`docs/business-vocabulary.json`): service
  slugs a vendor registers as (`foods`, `beauty-cosmetics`…) and the marketplace
  catalogue's roots and branches (`beauty-personal-care` → `makeup`,
  `wigs-extensions-hair-accessories`…). The catalogue keys are
  what tell a wig seller from a makeup seller; Queek reads a vendor's business
  from what they sell and ranks a specific match above a broad one. The main
  template's goes in `default_demo: { for }` and names **its own** business, not
  the theme's `categories`. Every design of a template has the same `for`.
  **General or niche:** Queek matches a store first by the
  business category the merchant picked at setup (the service slugs), and by product
  categories only as the fallback and the niche signal. A **general** template (a
  business as a whole: clothes, food, beauty) **leads with** its business category
  (`fashion`, `foods`, `beauty-cosmetics`) and may add catalogue keys after it. A **niche** template (one
  kind of product inside a business: hair, shoes, jewellery) names **only**
  its catalogue keys (`["jewelry", "bags-accessories"]`, `["shoes"]`): naming the
  business would make it compete as a general template, and a makeup seller with no
  categorised products could be handed the wig store.
- **A `template` key and a `label`** naming the business the template is dressed as —
  `Restaurant & kitchen`, not `Food`. The main template's go in
  `default_demo.template` and `default_demo.label` (the label falls back to the theme's name, which
  tells a merchant nothing next to the others); each other template's on its design
  1's `demos[]` entry.
- **A `design_label`** on each design of a template with two or more designs,
  unique within the template and true of any store (the same copy rules as below:
  `Neighbourhood buka`, never `Brooklyn buka` or `Mama Tee's buka`).
- **Chrome the theme implements** (`theme/template-chrome`) — `config.header.variant`
  and `config.footer.variant` name variants the theme declares. Queek
  publishes them as `header_variant` / `footer_variant`.
- **Style keys the variant declares** (`theme/template-style`) — a section's
  presentational fields (enum, boolean and colour fields: a tone, an alignment,
  a tilt, an overlay) are published per slot as `style`. Setting one the
  section's own variant does not declare is rejected: it would be copied onto
  every store built from the template and do nothing.

The design checks (explicit `template` on every design, one `for` per template,
`design_label` for 2+ designs, at most three designs per template, keys and ids in one
namespace) are `theme/template-designs`. `theme/template-versions` checks that no two
designs share a home composition. A design is grouped by the explicit `template` it
declares, never by an id's `-2` suffix.

What Queek publishes per design:
`id, template, template_label, design_index, design_label, label, for, description,
preview_url, preview_image, screenshot, header_variant, footer_variant, tokens`,
plus `home_composition` / `page_compositions` whose slots are
`{type, variant, style?, copy?}`, and `variant_images`.

- `template` / `template_label` — the template's key and label; `design_index` —
  1 for design 1, then 2, 3 with no gaps; `design_label` — as declared (null only on
  a one-design template that declares none).
- `label` — for readers that know no templates: the template label for a one-design
  template, `template_label — design_label` on **every** design of a 2+ design
  template, design 1 included (`Restaurant & kitchen — Dining room`,
  `Restaurant & kitchen — Neighbourhood buka`), so two cards never read alike.
- `for` — the template's, identical on each of its designs.
- `preview_url` — the design's own URL: `/my-theme~food-2`; `/my-theme~beauty` for the
  main design of a theme with a gallery; `/my-theme` for a single-template theme.
- Theme level: `preview_url` is the main design's URL (it matches `preview_image`,
  `theme.jpg`), and `gallery_url` is `/<slug>` for a theme with 2+ templates, else `null`.

`copy` is the section's words — its declared text fields and the
text keys of its list entries (steps, slides, FAQ), never links, images, alt text,
ids, prices or the demo store's own facts (email, phone, address, hours, coupon
code); Queek builds a section with no vendor facts behind it from them and its
AI rewrites them. A section still carrying template copy stays hidden from a
real store's shoppers until it is rewritten in the store's own words, so demo
copy may persuade: how things are made, the services, the story
and the claims are the demo's to tell ("Filled by hand", "Book a *fitting*").
What must not carry over is the demo store's identity: **no store name** (say
"our kitchen", "the studio"), **no place** ("across the city", or drop it), **no
price amount and no promise only the vendor can make** (delivery windows, return
periods, free delivery, guarantees), **no opening hours or schedules**, and **no
founding date** ("since 2014") or email and phone number in the words.
Testimonials and reviews are exempt: their copy never reaches a real store.
Manifest notes and their quoted examples are different: Queek's AI writes fields from
them directly and they are never hidden, so they carry no claim, service,
turnaround or offer either. `theme/template-copy` rejects the rest.
`tokens` is the store's `config.tokens` — always the dials (sizes, weights,
spacing, radius, motion); the colours and faces only when the theme's CSS reads
Queek's colour and face variables (`--brand-*`, `--font-heading`/`--font-body`). A theme
that hard-codes its palette varies designs by layout, chrome, dials and
section `style`.

Rules for template authors:

- **A template is a business; the theme is the look.** One
  template per business the theme serves (`food`, `hair`, `clothes`…), each with
  that business's own sections (a priced menu, table booking, a size guide, install
  steps). The vendor's business picks the template through `for`; the merchant or
  Queek's AI picks the theme. **Never rename a shipped id or key**: vendors store the design
  id they picked (`foods` stays `foods`), and old links redirect by the key.
- **Designs** (`theme/template-designs`): up to three designs of one template —
  `{ id: 'food' }`, `{ id: 'food-2', template: 'food' }`, `{ id: 'food-3', template: 'food' }` —
  with exactly the same `for`; Queek spreads matching vendors across them. The id
  of a later design is any unused slug (`<key>-2` by habit): the grouping is the
  explicit `template`, never the suffix. Each has its own `design_label` saying what
  differs, its own description and screenshot, and is a different design, not a
  recolour: its own home order and section variants, plus its own header, footer and
  palette where the theme allows. No two designs in a theme may list the same home
  sections in the same order (`theme/template-versions`).
- **Designed pages** (`theme/template-pages`): every design ships `about`, `sales`
  and `landing` pages (page versions `about-2`…`-5`, `sales-2`/`-3`, `landing-2`/`-3`
  optional: the `-N` suffix still means something for page slugs), each previewable at
  `/<slug>~<id>/<page>`. Queek's AI clones the page for a
  vendor and fills it. On `sales` and `landing` every products section receives the
  products the merchant names — a single-product section (`featured`/`spotlight`) one
  each, in order, a list all of them — and the first hero is dressed with their
  photos. So design them for 1–3 products: a products section in the first three,
  closing on a contact card (both warned). `about` versions differ in story shape
  (how it started, team or kitchen, values and process, timeline, press); every
  section must be fillable from a vendor's real facts or photos, or it is dropped.
  The single-page default theme is exempt: every URL draws its one page.
- **Design for a thin vendor.** Slots the vendor has no data for are dropped
  (products, collections, reviews, blog); image slots fall back to the template's
  own art. Check the template still looks complete with 8 products, 3
  collections, 0 reviews and 2 photos.
- **Contact and FAQ** go where the design wants them; a template without them gets
  them appended at the end.

**The preview.** For a theme with two or more templates (and a main key):

- **The gallery.** `/<slug>` is the template gallery: one card per template (design
  1's screenshot, the template label, design 1's description, how many designs), each
  linking to `/<slug>~<key>`. It is Queek's own preview page, never a theme component:
  no theme CSS, header or footer. A single-template theme keeps `/<slug>` as its store.
- **The redirect.** The main store lives at `/<slug>~<main key>`, so an old link to
  `/<slug>/<page>` (sent in chats, saved in the dashboard) is a **308** there, query
  kept, answered before anything renders. Not moved: `/<slug>` itself, any `~`
  segment, single-template and unknown themes, a last segment with a dot.
- **All templates link and Designs dropdown.** The gallery `/<slug>` is the only page
  that lists a theme's templates; a template's store never lists the other templates.
  Every store of a gallery theme gets one **All templates** link at
  the end of the header menu, back to the gallery. A store whose template has two or
  more designs also gets a **Designs** item listing that template's designs by
  `design_label`, the one on screen marked `✓`.
  Every store, gallery theme or not, also gets a **Style guide** link to its own
  `/<slug>[~<id>]/style-guide` (left out when the demo's menu already links one).
  All are added at render time, never written into the demo JSON — Queek copies
  that into real stores — and carry `meta: { preview: true }`, so a theme that hides its
  own menu (the one-page default theme) can still show them. Designs is a `group` item
  with `url` children, so every header variant a design uses must draw a menu item's
  children (a dropdown on desktop, indented under it in the mobile menu), and each
  design's own header must render the gallery link and its Designs entries. The extra
  items make the menu longer: a header that sets the menu beside a centred logo must
  give it its own row when it does not fit on one line, never wrap it under itself or
  run it into the logo.
- **Embed.** When the merchant dashboard frames a preview, the frame shows exactly
  the design the merchant is about to activate: no All templates link and no Designs
  dropdown. The gallery requested in embed is a **307** (never cached) to the main design.

### Placeholder content

`theme/placeholder-content` rejects the stand-ins a new theme starts with, so none is
ever submitted:

- the skeleton's products: any demo product whose `slug` starts with `placeholder-`;
- the skeleton's placeholder photos, `media.usequeek.com/theme-assets/_bare/…`, matched by
  their exact URLs;
- a theme `description` in `theme.config.json` that starts "Replace before publishing"
  (what `npm create @usequeek/theme` writes; each template's own placeholder
  description is `theme/template-description`'s).

Every theme's preview must look like itself, and shared stand-ins would make every store
look the same. A theme scaffolded with `npm create @usequeek/theme` therefore fails this
rule until you replace them. That is the first item on your to-do list, not a fault in the
scaffold. The starter repository itself fails it on purpose, so an unedited copy cannot be
submitted.

## theme.png

1280x800 screenshot of the homepage (`theme.jpg` or `theme.png`): the main design's screenshot; see [Templates](#templates). Each other design ships `demos/<id>.jpg` at the same size. It is the design's first screen, and the AI looks at it before committing to a design. Queek uploads the screenshots when you submit and records them in `screenshots.json`.

## Registration

A theme is one name, and it has to be the same everywhere: the `slug` in `theme.config.json` and `theme_info.theme_slug` in `config/settings_schema.json`, the `.theme-<slug>` root class that `layout/theme.liquid` puts on its root element (your whole stylesheet is scoped to it), and `profile.slug` and `config.theme` in every demo store. `npm create @usequeek/theme` sets all of them; if you rename a theme by hand, change all of them. You register nothing else: Queek registers the theme under that slug when you submit it, so there is no loader to edit and no registry step to run.

## Validation

```bash
npm run check                            # what would block this theme from publishing
npx queek theme check --json             # same findings, machine-readable
npx queek theme check --quiet            # errors only
npx queek theme check --fail-level warning   # exit 1 on warnings too
```

`queek theme check` packages your theme and checks the packaged files with the rules Queek runs on an upload. Each finding names the rule, where it is, what is wrong, and what to do:

```
sections/header--default.liquid:26
  error    an island inside `<p>` ends up somewhere else: the HTML parser closes or moves `<p>` around block content   liquid/island-placement
           Fix: Move the island out of the paragraph, into a `<div>`.
```

**These are the rules Queek runs when you submit.** A few need Queek's side (the demo-art host check, the render probe and the divergence check); the report lists them at the end. A pass here is not a promise: Queek also compares the upload's slug and version with the record it holds, and runs its own pinned version of the rules.

**A theme publishes only when every blocking finding is clear**: no partial publish. A variant that does not render is not quietly dropped, because Queek composes real stores from your sections and demo, and a hole there becomes a hole in a vendor's storefront.

`--json` exists for agents: each finding carries a stable `rule` id, a `level`, `where`, `message`, `fix` and a `fixable` flag, and `summary` counts the errors and warnings. The exit code is non-zero while any error blocks. Point your tooling at it and iterate until `summary.errors` is 0.

### Rule index

| Rule | Checks |
|---|---|
| `upload/files` | The theme holds only theme files in the contract's folders, declares itself in `theme.config.json`, and stays within the size limits |
| `liquid/schema-valid` | Every section has one valid `{% schema %}`; `config/settings_schema.json` declares `theme_info` and `core_variants` |
| `liquid/file-name`, `liquid/no-framework-section` | Section and template names are the ones Queek renders; the cart files exist; no file for a block Queek draws itself |
| `liquid/reserved-page-templates`, `liquid/page-kind-templates`, `liquid/alternate-template-name` | Alternate templates are named `<type>.<suffix>`, never claim a policy value, and a product alternate places `product-metafields` |
| `liquid/syntax-error`, `liquid/unsupported-tag-filter`, `liquid/reserved-word` | Every file parses; only the tags and filters Queek has; no variable named like a Liquid literal |
| `liquid/missing-snippet`, `liquid/missing-asset` | `{% render %}` and `asset_url` name files that exist |
| `liquid/json-in-attribute`, `liquid/no-inline-script`, `liquid/no-raw-text-in-foreign`, `liquid/reserved-attribute` | Nothing a page could run, and no `data-qk-*` attributes |
| `liquid/island-known`, `liquid/island-placement` | Every island exists, gets the arguments it reads and sits where the HTML parser keeps it |
| `liquid/layout-single-root`, `liquid/announcement-class`, `liquid/product-marker` | One root in the layout; the announcement keeps its class; products sections mark each product |
| `liquid/max-file-size`, `liquid/nesting-depth`, `liquid/complexity` | A file stays small, shallow and simple enough to render fast |
| `liquid/remote-asset`, `liquid/img-width-and-height` | Images, media and stylesheets come from the theme or the store; a literal `<img>` has width and height |
| `liquid/style-vars` | `{% style %}` only in the layout, holding only theme variables |
| `liquid/css-scoped`, `liquid/no-core-flow-styles`, `liquid/logical-properties`, `liquid/asset-size` | CSS sits under `.theme-<slug>`, leaves Queek's flows alone, mirrors for right-to-left and stays small |
| `liquid/js-boundary`, `liquid/cart-uses-api`, `liquid/cart-change-loop` | Scripts stay out of tokens, cookies, checkout and account, and change the cart only through `Queek.cart` |
| `theme/locale-key-naming`, `theme/locale-file-parity` | Locale keys are well formed; every language file's keys exist in English |
| `theme/demo-store`, `theme/demo-stores`, `theme/demo-completeness`, `theme/demo-block-types`, `theme/composition-variants` | Demo stores are complete, name this theme, show every variant, and use only renderable blocks and declared variants (held at submission) |
| `theme/demo-art-hosting` | Demo images are on Queek's CDN (submission run only) |
| `theme/template-description`, `theme/template-business`, `theme/template-designs`, `theme/template-versions`, `theme/template-pages`, `theme/template-chrome`, `theme/template-style`, `theme/template-screenshot` | The template and design rules in [Templates](#templates) (held at submission) |
| `theme/template-copy`, `theme/vendor-facts` | Demo copy carries no store identity, offer or promise (held at submission) |
| `theme/footer-shows-powered-by`, `theme/placeholder-content` | Every footer places `powered-by`; no starter placeholders remain (held at submission) |

Two things only Queek can check, listed at the end of every report: that the design is its own and not a copy of an existing Queek theme, and that every declared variant renders visible content with sample data.

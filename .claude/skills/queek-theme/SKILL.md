---
name: queek-theme
description: Use when building or changing this Queek storefront theme: Liquid templates and sections, CSS, demo stores, templates and designs, theme.config.json or config/settings_schema.json. Covers the theme contract, the objects and islands a template gets and the rules npm run check enforces.
---

# Queek theme

Read `AGENTS.md` first, then `docs/THEME.md` (the contract). Work loop:

1. Change the theme's files (`layout/`, `templates/`, `sections/`, `snippets/`, `assets/`, `locales/`, `demo.json`).
2. `npm run check` — fix every error it prints; its message says how.
3. Read the findings with `npx queek theme check --json` when you iterate as a tool.

Data comes only from the objects Queek hands a template: `shop`, `settings`, `linklists`, `routes`,
`product`, `collection`, `page`, `blog`, `article`, `search`, `cart` and, in a section, `section.settings`
and `section.products`. Links: `linklists` and `routes` already carry the right URLs. Images:
`| image_tag`. Money: `| money` on the `Money` object, never your own arithmetic. Behaviour is an
island (`{% island 'add-to-cart', product: product.p_id %}`) or a `data-queek-*` attribute
(`data-queek-action="open-cart"`, `data-queek-bind="cart-count"`).

Every section ends with a `{% schema %}` declaring exactly the settings it reads. The theme also
needs `config/settings_schema.json` (`theme_info` with the design tokens, and `core_variants`) and
a `subscribe` scope with one default variant. Style from the tokens (`var(--brand-*)`, `var(--font-*)`),
with every selector under `.theme-<slug>`. Fonts ship as files in `fonts/`, never from a remote stylesheet.

Photos: licensed and unique to this theme (your own, or a free licence that allows commercial use).
Never another store's or a brand's photography, and never the starter's placeholders.

Copy in demo stores is a template: true of any store in that business. No store name,
place, price, offer, hours, delivery or reply times, returns, guarantees, founding date,
email or phone number outside testimonials and reviews.

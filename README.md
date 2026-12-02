# Queek theme starter

Build a theme for [Queek](https://usequeek.com) storefronts. This is a complete,
design-free Liquid theme and the contract it is checked against. The tools that
check and package it come from npm as
[`@usequeek/cli`](https://github.com/usequeek/theme-tools), so this
repository holds only your theme and updating the tools never touches it.

**Guides:** [docs.usequeek.com/docs/themes](https://docs.usequeek.com/docs/themes): the
quickstart, how themes work, the requirements, and the CLI and checks reference.

```bash
npm create @usequeek/theme my-theme
cd my-theme
npm run check        # what would block your theme, and why
```

`create` asks for the theme's name, the businesses its templates are for, its tags and
the AI assistants you use (each is also a flag: `npm create @usequeek/theme -- --help`),
then names everything for you. A plain `git clone` of this repository leaves the
skeleton's own name everywhere, so start with `create`.

A theme is Liquid, JSON and CSS. This repository's root **is** the theme folder: Queek renders
your Liquid on the server with the store's data, so there is no framework to configure and no
build step.

## Commands

| | |
|---|---|
| `npm run check` | Check the theme against the Queek theme contract, the rules Queek runs when you submit. |
| `npm run package` | Zip the theme for submission. |

Each is a `queek theme` command; run `npx queek theme <command> --help` for its options.
CI (`.github/workflows/ci.yml`) runs the theme check and the packager on every push, and
annotates pull requests with any findings.

## What is in here

| Path | What it is |
|---|---|
| `layout/`, `templates/`, `sections/`, `snippets/`, `assets/`, `config/`, `locales/` | **Your theme.** A skeleton that already meets the contract: the layout, one template for each page a store opens, a header, a footer and the sections of a home page, the cart and the search, `assets/theme.css`, and the theme's English. Replace the design; keep the contract. |
| `theme.config.json` | The theme's name, slug, version, tags and templates (see below). |
| `demo.json` | The demo store the preview and the section library are built from. |
| `docs/THEME.md` | **The contract.** It is what Queek checks every submitted theme against. |
| `docs/business-vocabulary.json` | The business keys a template's `for` may use. |
| `AGENTS.md` | Instructions for AI coding assistants: what a Queek theme is, the commands, and what fails a submission. Codex, Cursor and Copilot read it as it is. |
| `CLAUDE.md`, `GEMINI.md` | Point Claude Code and Gemini CLI at `AGENTS.md`. `create` keeps the ones you pick (`--ai`), or no AI files at all (`--no-ai`). |
| `.claude/skills/queek-theme/` | A Claude Code skill: the contract on demand (sections, islands, templates and their copy, photos). |

Only the theme's own folders and files go into the zip: this README, `package.json`, `docs/`
and the AI files never do.

## Building your theme

1. **Name it.** `npm create @usequeek/theme` names it for you: the slug, the CSS prefix and
   every demo store's identity, with one demo store per template you picked.
2. **Design it.** Write the layout, the sections and the templates in Liquid. Style from the design
   tokens (`var(--brand-*)`, `var(--font-*)`), with every selector under `.theme-<slug>`: a hard-coded
   colour is a setting that does nothing in the merchant's editor.
3. **Declare your sections.** Each `sections/<type>--<variant>.liquid` ends with a `{% schema %}`
   naming the settings the file reads.
4. **Replace the stand-ins** the skeleton ships: the placeholder products and photos in the
   demo stores, the theme's description and each template's description in
   `theme.config.json`, and a `theme.jpg` screenshot per design (1280×800).
5. **Check it:** `npm run check` until there are no errors.
6. **Submit it** (below).

### Rules that get a theme rejected

- Never print a script of your own into a page, and never reach the checkout, the account or
  the sign-in token.
- Use only the Liquid tags and filters the contract lists.
- Never render data the store should supply. A section with hard-coded products looks right
  here and is empty on a real store.
- Never print copy a merchant cannot change. Take it from the section's settings, and render
  nothing when it is empty.
- Draw images with `| image_tag`, never a raw `<img>`.

## Translatable text

Every word your theme prints (headings, button labels, `aria-label`s, placeholders, empty
states) comes from `{{ 'key' | t }}`, never a hard-coded string. Merchant data (product titles,
menu labels, the store's name) is printed as it is: only your theme's own chrome is translatable.

`locales/en.default.json` holds every key with its English value. Each extra language is
`locales/{lang}.json` with the same keys. A shopper whose language has no file, or a key missing
from it, reads the English default value, never a blank and never the raw key.

Keys are dotted lowercase (`[a-z0-9]+(\.[a-z0-9]+)*`, at most 40 characters). A key is
either a leaf value or a parent scope, never both: `header.cart` beside `header.cart.count` is
rejected. Counts need plural maps, not conditionals:
`{ "header.cart.count": { "one": "Cart ({count})", "other": "Cart ({count})" } }`, printed with
`{{ 'header.cart.count' | t: count: n }}`.

## Templates and designs

Your theme is the look. A **template** is a business it is dressed as (food, hair,
clothes), and a **design** is one concrete demo store of a template. A Queek merchant picks a
design, and Queek builds their store from it. It copies the design's page layouts, header,
footer, design settings and each section's style, then fills them with the merchant's own
products, photos and copy. What the design shows is what the merchant gets.

- **One template per business** your theme serves, for example `food`, `hair` and `clothes`,
  each with that business's own sections: a priced menu, table booking, a size guide. A
  template can have up to three designs (`food`, then `food-2` with `"template": "food"`),
  with the same `for`, a `design_label` each and a different design.
- **Declare each design** in `theme.config.json`, with the `template` it belongs to. The
  main one goes in `default_demo`, the others in `demos`:
  ```json
  "default_demo": { "template": "beauty", "label": "Skincare & make-up", "for": ["beauty-cosmetics", "makeup", "skincare"], "description": "…" },
  "demos": [
    { "id": "food", "template": "food", "label": "Restaurant & kitchen", "for": ["foods"], "description": "…" }
  ]
  ```
  `template` is the business's key, a slug that never changes once published. A template's
  first design has the key as its id (`food`); `label` names the business.
  `for` uses only keys from `docs/business-vocabulary.json`. A template
  for a whole business (clothes, food) leads with its business category (`fashion`, `foods`); a
  template for one kind of product (hair, shoes, jewellery) names only its product keys
  (`wigs-extensions-hair-accessories`), never the business.
  `description` is at most 300 characters and says who the template fits, the look, its
  signature sections and the photos it needs. Queek's AI picks templates for merchants from
  it. The starter ships a placeholder description, so write yours.
- **Each template ships an `about`, a `sales` and a `landing` page.** A sales page sells one to
  three products: a hero of the product's photos, a `spotlight`/`featured` product section in
  the first three sections, and a contact section at the end. A landing page is a campaign.
- **No two designs may share a home page.** Use a different section order and different
  variants.
- **Write copy as a template, not as one shop.** "Wash, deep condition and braid" works for
  any hair store. Queek publishes a template's copy onto new stores as it is, so never name
  your demo store, a place, the year it opened or its email and phone, and never state a price or promise
  (delivery times, return periods, free delivery, guarantees). Testimonials and reviews are exempt.
- **Photos:** reference any public URL. Queek moves them to its CDN when your theme is
  published. Never use a real brand's photography.
- **Screenshots:** a 1280×800 capture of each design's first screen, `theme.jpg` for
  the main one and `demos/<id>.jpg` for the others.

Every rule is in `docs/THEME.md` → Templates.

## Submitting

Send the zip from `npm run package` to the Queek team. Queek uploads your demo images and
screenshots to its CDN, runs every check (the ones `npm run check` runs plus a few only Queek
can, which it lists) and either publishes the theme or tells you exactly what failed. Nothing
is half-published.

## Requirements

Node.js 22.12 or later.

## License

See [LICENSE.md](LICENSE.md). You may use this code to build and submit themes for Queek
storefronts. All other uses are prohibited.

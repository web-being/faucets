# Cranes — Bathroom Faucets Catalog

## Purpose
Static landing page catalog for bathroom faucets (cranes), replica of kohler.ca/en/products/bathroom-faucets.
Single landing page with product grid; individual product details open in modal.

## Stack
- **Jekyll** (GitHub Pages) — static site generator
- **Sprae** (CDN) — reactive DOM directives, loaded via `<script data-prefix="data-" data-start>`
- **PagesCMS** (pagescms.org) — edits `_cranes/*.md` files via GitHub API

## Structure
```
_config.yml          # Jekyll config, `cranes` collection (output: false)
_layouts/default.html  # Single layout: injects crane data as JSON, loads sprae CDN
index.html           # Landing page: sidebar filters, product grid, modal (sprae directives)
assets/style.css     # All styles
assets/media/        # Product images
_cranes/*.md         # One file per product (frontmatter + body description)
.pages.yml           # PagesCMS collection/field config
```

## Data flow
1. Jekyll reads `_cranes/*.md` frontmatter + rendered body
2. `_layouts/default.html` serializes all cranes into `window.__CRANES__` JSON array
3. Sprae hydrates `index.html` — filtering, sorting, search, modal all run client-side
4. Helper functions (`filterCranes`, `uniqueVals`, `fmtPrice`, `starsStr`, `finishClr`) defined as `window.*` in layout, called from sprae directive expressions

## Crane frontmatter schema
```yaml
name, series, price, price_max, image, finishes[], mounting, handles, style, features[], rating, reviews
```
`style` in frontmatter maps to `designStyle` in JS (avoids collision with sprae's `data-style` directive).

## Commands
- `npm start` — `bundle exec jekyll serve`
- `npm run build` — `bundle exec jekyll build`
- Requires Homebrew Ruby (`/opt/homebrew/opt/ruby/bin/bundle`)

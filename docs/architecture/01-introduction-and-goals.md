# 1. Introduction and goals

## Purpose

ZENJI is an anime ink-brush streetwear storefront. It is a front-end demo: visitors browse
ten products, view details, filter the collection, and build a bag and a wishlist. The
bag and wishlist are kept in the browser. There is no checkout (see the
[README](../../README.md), "Notes for anyone editing this").

The live site is https://alphaman-0.github.io/zenji_shop/ (from `README.md`).

## Key features

- Home page with a full-screen hero and the "first stroke" intro (`index.html`, `js/effects/hero.js`).
- Collection page with a grid of ten products, a sale / full-price filter and a quick view.
- Quick view with size choice, add to bag and wishlist toggle (`js/components/quickview.js`).
- Bag and wishlist drawer with quantity controls and removal (`js/components/drawer.js`).
- Product card that turns to show the back image on hover or on a centred card (`js/components/card.js`).
- Lookbook page with parallax panels (`lookbook.html`, `js/effects/lookbook.js`).
- Our Story page (`story.html`) and a 404 page (`404.html`).
- Motion preference: system, full or reduced, set from the footer switch (`js/components/motion-toggle.js`).
- Bag and wishlist persist in `localStorage` and sync across tabs (`js/core/store.js`, `js/core/bag.js`).

## Quality goals

| Priority | Goal | Why it matters here |
|----------|------|---------------------|
| 1 | Pages always show content | A failed script must not leave a blank page. Every init is guarded (`js/main.js`). |
| 2 | Smooth motion on mid-range phones | The brand relies on mask animations, which are costly to paint. Concurrency is capped (`js/core/reveal.js`). |
| 3 | Respect reduced motion and photosensitivity | Motion can be turned off, and full-screen flashes are limited (`js/core/motion.js`, `js/effects/shuchusen.js`). |
| 4 | Simple to host and edit | No build step, no dependencies, relative paths for a GitHub Pages project page (`README.md`). |
| 5 | Data does not break the page | Stored bag data is sanitised before use (`js/core/bag.js`). |

## Stakeholders

| Role | Interest |
|------|----------|
| Shoppers (visitors) | Browse, filter, view details, build a bag and wishlist |
| Repository maintainers | Edit HTML, CSS and product data by hand; keep the site working on GitHub Pages |
| Content owners | Product photography and copy. The README says the photography and reference content structure come from zenji.shop. |

No other stakeholders are named in the repository.

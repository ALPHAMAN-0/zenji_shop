# 1. Introduction and goals

ZENJI is a front-end demo of an anime ink-brush streetwear storefront. Visitors browse ten
products, view details, filter the collection, and build a bag and a wishlist. The bag and the
wishlist are kept in the browser. There is no checkout (see the [README](../../README.md),
"Notes for anyone editing this").

The live site is https://alphaman-0.github.io/zenji_shop/ (from `README.md`).

## Requirements overview

The system does the following. The full list, with status, is in the [RTM](../05-rtm/README.md).

- Home page with a full-screen hero and the "first stroke" intro, behind a first-visit preloader
  plate (FR-15).
- Collection page with a grid of ten products, a sale and full-price filter, and a quick view (FR-01, FR-02, FR-03).
- Quick view with size choice, add to bag and wishlist toggle, and a `?p=` link (FR-04, FR-06, FR-13).
- Bag and wishlist drawer with quantity controls and removal (FR-05).
- Product card that turns to show the back image on hover or on a centred card (FR-09).
- Lookbook page with parallax panels (FR-12).
- Our Story page and a 404 page, with footer links to story sections (FR-14).
- Motion choice (system, full or reduced) from the footer switch (FR-10, NFR-02).
- Bag and wishlist persist in `localStorage` and sync across tabs (FR-07, FR-08).

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Reliability: pages always show content | A failed script must not leave a blank page. Every init is guarded (`js/main.js`). | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Performance efficiency: smooth motion on mid-range phones | The brand relies on mask animations, which are costly to paint. Concurrency is capped (`js/core/reveal.js`). | NFR-03, NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Accessibility (usability): respect reduced motion and photosensitivity | Motion can be turned off, and full-screen flashes are limited (`js/core/motion.js`, `js/effects/shuchusen.js`) (inferred from the code, the README states reduced motion). | NFR-02, NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Maintainability: simple to host and edit | No build step and no dependencies. Relative paths for a GitHub Pages project page (`README.md`). | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 5 | Reliability: stored data does not break the page | Stored bag data is sanitised before use (`js/core/bag.js`). | NFR-10 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| End user (Shopper) | Browse, filter, view details, build a bag and wishlist without waiting for the page |
| Maintainer | Edit HTML, CSS and product data by hand; keep the site working on GitHub Pages |
| Content owner | Product photography and copy. The README says the photography and reference content structure come from zenji.shop |

No other stakeholders are named in the repository.

**Evidence:** `README.md`, `js/main.js`, `js/core/reveal.js`, `js/core/motion.js`,
`js/core/bag.js`, `js/effects/shuchusen.js`, `js/data/products.js`

# 5. Building block view

This section describes the static decomposition of the code. The diagrams are in the C4 pages:
[Level 2, containers](../03-c4-model/02-container.md) and
[Level 3, components](../03-c4-model/03-component.md). The names are the same as in those pages.

## Level 1: whole system

Every source path below exists in the repository.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| HTML pages | Static content, navigation markup, dialogs, live regions | `index.html`, `collection.html`, `lookbook.html`, `story.html`, `404.html` |
| CSS styles | Tokens, base rules, layout, components, sections, motion | `css/` (six files) |
| Entry module | Starts every subsystem in its own guard, then reveal and hero | `js/main.js` |
| Core modules | Storage, bag state, motion preference, reveal queue, frame loop, navigation, DOM helpers | `js/core/` |
| UI components | Cards, quick view, bag drawer, filter, seal button, preloader, motion switch | `js/components/` |
| Visual effects | Hero intro, lookbook parallax, footer canvas, flash, folding screen, flood | `js/effects/` |
| Product data | Catalogue, prices, image references, formatting helpers | `js/data/products.js` |
| Dev checks | Localhost-only image and data check | `js/dev/verify-data.js` |
| Authoring tools | Path gate, product markup generator, shell sync | `tools/` |
| Assets | Images, video, fonts, photographs | `image/`, `font/`, `photo/` |

The dependencies between these blocks follow the imports in `js/main.js`,
`js/components/quickview.js`, `js/components/drawer.js`, `js/core/bag.js` and
`js/dev/verify-data.js`. The HTML and CSS reference the assets with `img src`, `link` and `url()`.

## Level 2: JavaScript

Level 2 details the blocks that the [C4 Level 3](../03-c4-model/03-component.md) page details.

### Core (`js/core/`)

| Module | Responsibility | Source path |
|--------|----------------|-------------|
| DOM helpers | Query helpers, event helper, small element builder, live-region announcer | `js/core/dom.js` |
| Store | Versioned `localStorage` access with fallback to memory; cross-tab change events | `js/core/store.js` |
| Bag | Bag and wishlist state, sanitising, persistence, subscriptions | `js/core/bag.js` |
| Motion | Reduced-motion decision (system, full or reduced) | `js/core/motion.js` |
| Reveal | Single `IntersectionObserver` with a queue capped at six concurrent reveals | `js/core/reveal.js` |
| Frame loop | The shared `requestAnimationFrame` loop, read and write passes | `js/core/raf.js` |
| Navigation | Current-page marking and mobile sheet | `js/core/nav.js` |

### Components (`js/components/`)

| Module | Responsibility | Source path |
|--------|----------------|-------------|
| Card | Back-image turn on hover, or on the centred card on touch | `js/components/card.js` |
| Quick view | Product dialog with size choice, add to bag, wishlist, and `?p=` deep link | `js/components/quickview.js` |
| Drawer | Bag and wishlist dialog, quantity controls, scroll lock | `js/components/drawer.js` |
| Filter | Sale and full-price filter with a result count and live announcement | `js/components/filter.js` |
| Hanko | Press animation on primary buttons, which are styled as seals | `js/components/hanko.js` |
| Motion toggle | Footer switch for the motion preference | `js/components/motion-toggle.js` |
| Preloader | First-visit "grinding" plate, with a promise that gates the reveal | `js/components/preloader.js` |

### Effects (`js/effects/`)

| Module | Responsibility | Source path |
|--------|----------------|-------------|
| Hero | First-stroke intro; loads the hero video after the poster, when the page is idle and the connection is not slow | `js/effects/hero.js` |
| Lookbook | Parallax on lookbook panels, drawn in the frame loop | `js/effects/lookbook.js` |
| Ink basin | Footer canvas animation, drawn only while visible. **Runs its own frame loop** (see R-13) | `js/effects/inkbasin.js` |
| Shuchusen | Full-screen flash, limited to two per page load and about three per second | `js/effects/shuchusen.js` |
| Byobu | Folding-screen stagger for the byobu block of the Origin Collection (inferred from the markup) | `js/effects/byobu.js` |
| Flood | Ink-flood headline effect; moves the ink front with scroll (inferred from the README) | `js/effects/flood.js` |

### Data and dev

| Module | Responsibility | Source path |
|--------|----------------|-------------|
| Products | Ten products with prices, sale prices, sizes, image references and copy | `js/data/products.js` |
| Verify data | Localhost-only check that images load and declared sizes match | `js/dev/verify-data.js` |

## Level 2: authoring tools

| Tool | Responsibility | Source path |
|------|----------------|-------------|
| Path gate | Pre-push checks for paths, CSS and assets | `tools/check-paths.sh` |
| Markup generator | Rewrites product markup between grid markers from the product data | `tools/gen-markup.mjs` |
| Shell sync | Copies nav, footer and dialog blocks from `index.html` into the other pages | `tools/sync-shell.mjs` |

## Important interfaces between blocks

- `js/core/bag.js` exposes `addToBag`, `setQty`, `removeLine`, `toggleWish` and the counts.
  Components subscribe with `subscribe` and receive a change descriptor.
- `js/core/store.js` exposes `read`, `write`, `sessionSeen`, `markSeen` and `onExternalChange`.
- `js/core/raf.js` exposes `add` for a task with `read` and `write` functions.
- `js/data/products.js` exposes `PRODUCTS`, `FEATURED`, `SIZES`, `byId`, `priceOf`, `discountOf`,
  `fmt` and `CARD_RATIO`.

**Evidence:** `js/main.js`, `js/core/*.js`, `js/components/*.js`, `js/effects/*.js`,
`js/data/products.js`, `js/dev/verify-data.js`, `tools/*`, `index.html`, `css/`

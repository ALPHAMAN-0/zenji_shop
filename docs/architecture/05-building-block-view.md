# 5. Building block view

## Level 1: whole system

```mermaid
flowchart TD
    Pages["HTML pages"]
    Styles["CSS styles"]
    Main["Entry module js main.js"]
    Core["Core modules"]
    Components["UI components"]
    Effects["Visual effects"]
    Data["Product data"]
    DevCheck["Dev checks localhost only"]
    Tools["Authoring tools"]
    Assets["Images fonts photos"]

    Pages -->|"module script"| Main
    Pages -->|"link stylesheets"| Styles
    Pages -->|"img src"| Assets
    Styles -->|"url paths"| Assets
    Main -->|"init"| Core
    Main -->|"init"| Components
    Main -->|"init"| Effects
    Main -->|"import on localhost"| DevCheck
    Components -->|"read and write state"| Core
    Components -->|"read products"| Data
    Components -->|"flash effect"| Effects
    Effects -->|"frame loop and motion"| Core
    Core -->|"bag lookups"| Data
    DevCheck -->|"read products"| Data
    Tools -->|"read products"| Data
    Tools -->|"write markup"| Pages
```

Edges come from the import statements in `js/main.js`, `js/components/quickview.js`,
`js/components/drawer.js`, `js/core/bag.js` and `js/dev/verify-data.js`. The Styles and
Assets edges come from the `link` and `url()` references in the HTML and CSS.

## Level 1 table

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| HTML pages | Static content, navigation markup, dialogs, live regions | `index.html`, `collection.html`, `lookbook.html`, `story.html`, `404.html` |
| CSS styles | Tokens, base rules, layout, components, sections, motion | `css/` |
| Entry module | Starts every subsystem in its own guard, then reveal and hero | `js/main.js` |
| Core modules | Storage, bag state, motion preference, reveal queue, frame loop, navigation, DOM helpers | `js/core/` |
| UI components | Cards, quick view, bag drawer, filter, seal button, preloader, motion switch | `js/components/` |
| Visual effects | Hero intro, lookbook parallax, footer canvas, flash, folding screen, flood | `js/effects/` |
| Product data | Catalogue, prices, image references, formatting helpers | `js/data/products.js` |
| Dev checks | Localhost-only image and data check | `js/dev/verify-data.js` |
| Authoring tools | Path gate, product markup generator, shell sync | `tools/` |
| Assets | Images, video, fonts, design reference | `image/`, `font/`, `photo/` |

## Level 2: JavaScript

### Core (`js/core/`)

| Module | Responsibility | Source path |
|--------|----------------|-------------|
| DOM helpers | Query helpers, event helper, small element builder (`el`) | `js/core/dom.js` |
| Store | Versioned `localStorage` access with fallback to memory; cross-tab change events | `js/core/store.js` |
| Bag | Bag and wishlist state, sanitising, persistence, subscriptions | `js/core/bag.js` |
| Motion | Reduced-motion decision (system, full or reduced) | `js/core/motion.js` |
| Reveal | Single IntersectionObserver with a queue capped at six concurrent reveals | `js/core/reveal.js` |
| Frame loop | The one `requestAnimationFrame` loop, read and write passes | `js/core/raf.js` |
| Navigation | Current-page marking and mobile sheet | `js/core/nav.js` |

### Components (`js/components/`)

| Module | Responsibility | Source path |
|--------|----------------|-------------|
| Card | Back-image turn on hover, or on the centred card on touch | `js/components/card.js` |
| Quick view | Product dialog with size choice, add to bag, wishlist, and `?p=` deep link | `js/components/quickview.js` |
| Drawer | Bag and wishlist dialog, quantity controls, scroll lock | `js/components/drawer.js` |
| Filter | Sale and full-price filter with a result count and live announcement | `js/components/filter.js` |
| Hanko | Press animation on primary buttons | `js/components/hanko.js` |
| Motion toggle | Footer switch for the motion preference | `js/components/motion-toggle.js` |
| Preloader | First-visit "grinding" plate, with a promise that gates the reveal | `js/components/preloader.js` |

### Effects (`js/effects/`)

| Module | Responsibility | Source path |
|--------|----------------|-------------|
| Hero | First-stroke intro; loads the hero video after the poster | `js/effects/hero.js` |
| Lookbook | Parallax on lookbook panels, drawn in the frame loop | `js/effects/lookbook.js` |
| Ink basin | Footer canvas animation, drawn only while visible | `js/effects/inkbasin.js` |
| Shuchusen | Full-screen flash, limited to two per page load and about three per second | `js/effects/shuchusen.js` |
| Byobu | Folding-screen effect for the Origin tees (inferred from the README) | `js/effects/byobu.js` |
| Flood | Ink-flood headline effect (inferred from the README) | `js/effects/flood.js` |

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

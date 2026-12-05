# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| Bag | The shopping bag: lines of product, size and quantity, stored in the browser (`js/core/bag.js`). |
| Wishlist | Saved product ids, stored in the browser (`js/core/bag.js`). |
| Drop | A limited release of products. The site says every drop is limited and there are no restocks (`index.html`). |
| Bleed | The ink-mask reveal that brings an element in. Elements with the bleed class use a mask driven by a registered property, not a fade (`css/motion.css`, `js/core/reveal.js`). |
| Reveal | The queue that starts bleeds as elements enter the viewport, capped at six (`js/core/reveal.js`). |
| Plate | The first-visit preloader panel, with the grinding monogram (`js/components/preloader.js`). |
| Hanko | A red seal. Primary buttons are styled and animated as seals (`js/components/hanko.js`). |
| Quick view | The product dialog opened from a card (`js/components/quickview.js`). |
| Card turn | The back image of a product card shown on hover, or on the centred card on touch (`js/components/card.js`). |
| Motion preference | The choice between system, full and reduced motion, set from the footer switch (`js/core/motion.js`). |
| Frame loop | The single `requestAnimationFrame` loop that all frame-based effects use (`js/core/raf.js`). |
| Shuchusen | 集中線, concentrated lines. The full-screen flash effect (`js/effects/shuchusen.js`). |
| Byobu | 屏風, a folding screen. The effect for the four Origin tees (`js/effects/byobu.js`). |
| Sumi-e | Japanese ink-brush painting. The visual style the site is built around (`README.md`). |
| SFX | Japanese onomatopoeia printed on each product card as an impact mark (`js/data/products.js`, field `sfx`). |
| Register and misregister | 版ずれ, the offset second colour impression in the headline. Part of the visual design (`README.md`). |
| Design tokens | Named values for colour, type, easing and duration in `css/tokens.css`. |
| Registered property | A CSS custom property declared with `@property`, so that it can be animated (`css/tokens.css`). |
| Project page | A GitHub Pages site served from a subpath of the account domain, here `/zenji_shop/` (`README.md`). |
| Shell | The nav, footer and dialog markup that is copied into each page (`tools/sync-shell.mjs`). |
| Gate | One check in the pre-push script `tools/check-paths.sh`. |
| ADR | Architecture Decision Record. See [../adr/README.md](../adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| RTM | Requirements traceability matrix. See [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md). |

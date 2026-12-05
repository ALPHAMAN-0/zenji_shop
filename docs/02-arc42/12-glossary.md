# 12. Glossary

Terms are sorted alphabetically. Japanese terms are given with their kanji where the code uses them.

| Term | Meaning in this repository |
|------|----------------------------|
| ADR | Architecture Decision Record. See [the ADR index](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| Bag | The shopping bag: lines of product, size and quantity, stored in the browser (`js/core/bag.js`). |
| Bleed | The ink-mask reveal that brings an element in. Elements with the `bleed` class use a mask driven by a registered property, not a fade (`css/motion.css`, `js/core/reveal.js`). |
| Byobu (屏風) | A folding screen. The staggered leaves of the byobu block in the Origin Collection (`js/effects/byobu.js`). |
| C4 | The diagram model used in [03-c4-model](../03-c4-model/README.md): context, container, component, code and deployment. |
| Card turn (裏) | The back image of a product card shown on hover, or on the centred card on touch (`js/components/card.js`). |
| Design tokens | Named values for colour, type, easing and duration in `css/tokens.css`. |
| Drop | A limited release of products. The footer says all drops are final and there are no restocks (`index.html`). |
| Frame loop | The shared `requestAnimationFrame` loop for scroll-driven effects (`js/core/raf.js`). The footer canvas has its own loop (R-13). |
| Gate | One check in the pre-push script `tools/check-paths.sh`. |
| Hanko (判) | A red seal. Primary buttons are styled and animated as seals (`js/components/hanko.js`). |
| MADR | Markdown Architectural Decision Records, the ADR format used here ([template](../04-adr/template.md)). |
| Motion preference | The choice between system, full and reduced motion, set from the footer switch (`js/core/motion.js`). |
| Plate (墨磨り) | The first-visit preloader panel, with the grinding monogram (`js/components/preloader.js`). |
| Project page | A GitHub Pages site served from a subpath of the account's Pages domain, here `/zenji_shop/` (`README.md`). |
| Quick view | The product dialog opened from a card (`js/components/quickview.js`). |
| Register and misregister (版ずれ) | The offset second-colour impression in the headline. Part of the visual design (`README.md`). |
| Registered property | A CSS custom property declared with `@property`, so that it can be animated (`css/tokens.css`). |
| Reveal | The queue that starts bleeds as elements enter the viewport, capped at six (`js/core/reveal.js`). |
| RTM | Requirements traceability matrix. See [the RTM](../05-rtm/README.md). |
| SFX | Japanese onomatopoeia printed on each product card as an impact mark (`js/data/products.js`, field `sfx`). |
| Shell | The nav, footer and dialog markup that is copied into each page (`tools/sync-shell.mjs`). |
| Shuchusen (集中線) | Concentrated lines. The full-screen flash effect (`js/effects/shuchusen.js`). |
| Sumi-e | Japanese ink-brush painting. The visual style the site is built around (`README.md`). |
| Wishlist | Saved product ids, stored in the browser (`js/core/bag.js`). |

**Evidence:** `js/core/bag.js`, `js/core/raf.js`, `js/core/reveal.js`, `js/components/*.js`,
`js/effects/*.js`, `js/data/products.js`, `css/tokens.css`, `css/motion.css`, `tools/sync-shell.mjs`,
`README.md`, `index.html`

# C4 Level 3: Component view, Site Scripts

This diagram zooms into the Site Scripts container. It shows the groups of ES modules, how they
depend on each other and what they read and write. The Web Pages container is not detailed:
it is static markup and CSS, with no internal structure that needs a component diagram.
Developers use this page to find the module for a change.

```mermaid
flowchart TB
    pages["<b>Web Pages</b><br/>[Container: HTML, CSS]"]
    store[("<b>Browser Storage</b><br/>[Container: localStorage]")]
    subgraph scriptsBoundary ["Site Scripts [Container: ES modules]"]
        entry["<b>Entry Module</b><br/>[Component: js/main.js]<br/>Starts each subsystem in its own guard, then reveal and hero"]
        ui["<b>Storefront UI</b><br/>[Component: js/components]<br/>Cards, quick view, bag drawer, filter, preloader, seal buttons"]
        effects["<b>Visual Effects</b><br/>[Component: js/effects]<br/>Hero intro, lookbook parallax, footer canvas, flash, flood, folding screen"]
        bag["<b>Bag State</b><br/>[Component: js/core/bag.js]<br/>Bag and wishlist lines, sanitising, change notices"]
        storeMod["<b>Store</b><br/>[Component: js/core/store.js]<br/>Guarded localStorage access, memory fallback, cross-tab events"]
        motion["<b>Motion Preference</b><br/>[Component: js/core/motion.js]<br/>System, full or reduced motion decision"]
        reveal["<b>Reveal Queue</b><br/>[Component: js/core/reveal.js]<br/>Starts reveals as elements enter, capped at six"]
        frame["<b>Frame Loop</b><br/>[Component: js/core/raf.js]<br/>Reads, then writes, once per frame"]
        nav["<b>Navigation</b><br/>[Component: js/core/nav.js]<br/>Current-page marking and the mobile sheet"]
        catalogue["<b>Product Catalogue</b><br/>[Component: js/data/products.js]<br/>Ten products, prices, sizes and image references"]
        devcheck["<b>Dev Data Check</b><br/>[Component: js/dev/verify-data.js]<br/>Localhost only: image loads and declared sizes"]
    end

    entry -->|"Initialises<br/>[function call]"| ui
    entry -->|"Initialises<br/>[function call]"| effects
    entry -->|"Initialises<br/>[function call]"| nav
    entry -->|"Starts reveals and hero after the plate<br/>[function call]"| reveal
    entry -->|"Imports on localhost only<br/>[dynamic import]"| devcheck
    ui -->|"Adds, changes and removes lines<br/>[function call]"| bag
    ui -->|"Reads product details<br/>[import]"| catalogue
    ui -->|"Sets the motion choice<br/>[function call]"| motion
    effects -->|"Checks reduced motion before work<br/>[function call]"| motion
    effects -->|"Schedules scroll-driven work<br/>[requestAnimationFrame]"| frame
    nav -->|"Schedules the header ground swap<br/>[requestAnimationFrame]"| frame
    reveal -->|"Checks reduced motion<br/>[function call]"| motion
    bag -->|"Looks up products and prices<br/>[import]"| catalogue
    bag -->|"Reads and writes bag and wishlist<br/>[localStorage via store]"| storeMod
    storeMod -->|"Notifies bag of other tabs' changes<br/>[storage event]"| bag
    motion -->|"Reads and writes the motion key<br/>[localStorage via store]"| storeMod
    devcheck -->|"Reads product image data<br/>[import]"| catalogue
    storeMod -->|"Reads and writes JSON<br/>[localStorage]"| store
    ui -->|"Marks the plate as seen this session<br/>[sessionStorage via store]"| storeMod
    pages -->|"Loads entry module<br/>[ES module]"| entry

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class pages,store c4container
    class entry,ui,effects,bag,storeMod,motion,reveal,frame,nav,catalogue,devcheck c4component
    style scriptsBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Entry Module | Component | ES module, the only module script | Runs each init inside its own `try` block, then starts the reveal and hero after the plate or the 3000 ms net | `js/main.js` |
| Storefront UI | Component group | ES modules | Card turn, quick view, bag and wishlist drawer, filter, preloader, seal press, motion switch | `js/components/` |
| Visual Effects | Component group | ES modules | Hero intro, lookbook parallax, footer ink canvas, full-screen flash, ink flood, folding-screen stagger | `js/effects/` |
| Bag State | Component | ES module | Holds bag and wishlist lines, sanitises stored and external values, notifies subscribers | `js/core/bag.js` |
| Store | Component | ES module | Reads and writes `localStorage` under the `zenji.v1.` prefix; memory fallback; `storage` events | `js/core/store.js` |
| Motion Preference | Component | ES module | Decides reduced motion from the user's choice and the system setting | `js/core/motion.js` |
| Reveal Queue | Component | ES module | One `IntersectionObserver`, queue capped at six concurrent reveals, full-bleed weight two | `js/core/reveal.js` |
| Frame Loop | Component | ES module | The shared `requestAnimationFrame` loop with batched reads, writes and a change guard | `js/core/raf.js` |
| Navigation | Component | ES module | Marks the current page with `aria-current`, runs the mobile sheet and its Escape key | `js/core/nav.js` |
| Product Catalogue | Component | ES module with plain objects | The ten products and the helpers `byId`, `priceOf`, `fmt` | `js/data/products.js` |
| Dev Data Check | Component | ES module | Checks image loads and declared sizes on localhost only; logs to the console | `js/dev/verify-data.js` |

Shared helpers in `js/core/dom.js` (query helpers and the live-region announcer) are used by
most modules and are left out of the diagram to keep it readable.

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Entry Module | Storefront UI, Visual Effects, Navigation | Calls each `init` in its own guard | Function call |
| Entry Module | Reveal Queue | Calls `observe` after the curtain promise settles | Function call |
| Entry Module | Dev Data Check | Imports it on localhost only | Dynamic import |
| Storefront UI | Bag State | Adds, changes and removes lines, and reads the counts | Function call |
| Storefront UI | Product Catalogue | Reads product details for cards and quick view | Import |
| Visual Effects | Frame Loop | Schedules scroll-driven work (hero, lookbook, flood) | `requestAnimationFrame` through `add` |
| Visual Effects | Motion Preference | Skips work when reduced motion is on | Function call |
| Navigation | Frame Loop | Schedules the header ground swap | `requestAnimationFrame` through `add` |
| Reveal Queue | Motion Preference | Adds the visible class at once when reduced motion is on | Function call |
| Bag State | Product Catalogue | Looks up products and prices | Import |
| Bag State | Store | Persists the bag and wishlist after each change | Store API |
| Store | Bag State | Passes changes made in other tabs | `storage` event (other tabs only) |
| Motion Preference | Store | Persists the motion choice | Store API |
| Storefront UI | Store | Marks the first-visit plate as seen for the session | `sessionStorage` through Store |
| Dev Data Check | Product Catalogue | Reads the image references | Import |

**Notes**

- The footer ink canvas (`js/effects/inkbasin.js`) starts its own `requestAnimationFrame`
  loop while it is on screen. It does not use the Frame Loop. This is a deviation from the
  README rule "one requestAnimationFrame loop only", and it is recorded in
  [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md) (R-13) and in
  [ADR-0006](../04-adr/0006-one-frame-loop-and-capped-reveal-queue.md).
- Card, lookbook, footer canvas and the reveal queue each create an `IntersectionObserver`.
  Only the reveal queue is described as the single reveal observer.
- The Product Catalogue is a plain module. The site has no ORM and no classes for products
  (see [Level 4](04-code.md)).

**Evidence:** `js/main.js`, `js/core/*.js`, `js/components/*.js`, `js/effects/*.js`,
`js/data/products.js`, `js/dev/verify-data.js`

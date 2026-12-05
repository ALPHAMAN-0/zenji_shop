# 6. Runtime view

Three scenarios cover the main runtime paths. The participants have the same names as in the
[C4 Level 2 and Level 3](../03-c4-model/03-component.md) pages. The code is in `js/main.js`,
`js/core/bag.js`, `js/core/store.js` and `js/components/filter.js`.

## Scenario 1: first visit and boot

Every init is guarded on its own. The reveal and the hero start only after the preloader promise
settles, or after a 3000 ms safety net.

```mermaid
sequenceDiagram
    participant B as Browser
    participant M as js main.js
    participant C as Core and components
    participant P as Preloader
    participant R as Reveal and Hero

    B->>M: load module after DOM ready
    M->>C: run each init in its own try block
    M->>P: Preloader run
    M->>M: race preloader against 3000 ms net
    P-->>M: promise settles when the plate clears
    M->>R: observe for data-reveal elements
    M->>R: Hero init
    Note over M: On localhost only the dev data check loads
```

- The inline script in each page `<head>` adds the `js-ready` class before first paint, so the
  hidden-until-revealed rules are live only when the script runs (`index.html`).
- A repeat visit in the same session skips the plate. The preloader returns an already-resolved
  promise in that case, and for reduced motion (`js/components/preloader.js`).
- If the promise never settles, the 3000 ms net starts the reveal anyway (`js/main.js`).
- The plate's own timing is set by design tokens: a total of 1520 ms against a 2200 ms cap
  (`js/components/preloader.js`).

## Scenario 2: add a product to the bag

```mermaid
sequenceDiagram
    participant U as Shopper
    participant Q as Quick view
    participant G as Bag state
    participant S as Store
    participant D as Drawer and header counts
    participant T as Other tab

    U->>Q: open product and choose size
    Q->>G: addToBag id size
    G->>G: merge line or push new line, cap qty at 99
    G->>S: write bag and wish keys
    S->>S: localStorage setItem with zenji.v1 prefix
    G->>D: notify subscribers with change descriptor
    S-->>T: storage event fires in other tabs
    T->>G: onExternalChange sanitises and notifies without writing
```

- `addToBag` refuses unknown product ids and sizes outside the list XS to XXL
  (`js/core/bag.js`, `js/data/products.js`).
- Other tabs do not write back, so the storage event cannot loop (`js/core/store.js`). The
  `storage` event fires only in the other tabs, by the browser's rule.

## Scenario 3: filter the collection

```mermaid
sequenceDiagram
    participant U as Shopper
    participant F as Filter
    participant C as Product cards
    participant L as Live region

    U->>F: click All, Origin Drop or Full Price
    F->>F: set aria-pressed on the chosen button
    F->>C: hide cards that do not match the filter
    F->>F: update the count shown
    F->>L: announce how many products are shown
```

- The filter uses the `hidden` attribute, so the accessibility tree and the layout agree
  (`js/components/filter.js`).
- The filter only runs when the page has a `collectionGrid` element. Otherwise it returns early.
- The sale button is labelled "Origin Drop" in `collection.html`.
- The announcement uses `requestAnimationFrame` to write the live region (`js/core/dom.js`).

**Evidence:** `js/main.js`, `js/core/bag.js`, `js/core/store.js`, `js/components/filter.js`,
`js/components/preloader.js`, `js/core/dom.js`, `index.html`, `collection.html`

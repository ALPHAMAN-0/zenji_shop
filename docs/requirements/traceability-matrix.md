# Requirements traceability matrix

Last reviewed: 2026-12-05.

## Where the requirements came from

No requirements document exists in the repository. The `README.md` describes the
storefront's features and rules. The rest were inferred from the code and its comments, and
their source column says so. Every requirement below is a statement of what the code does, not a
product decision by the owners.

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code path exists and matches the requirement, as read statically. |
| Partial | Some of the requirement is in code, and some is missing. |
| Not implemented | Described in the docs, but missing in the code. |
| Unverified | Cannot be confirmed from static reading. |

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | A shopper can browse the ten products on the collection page. | README.md, Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-product-catalogue-as-js-data-module.md) | `collection.html`, `js/data/products.js`, `js/components/card.js` | None (no automated test) | Implemented |
| FR-02 | A shopper can filter the collection to sale or full-price products. | Inferred from code | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `js/components/filter.js` | None (no automated test) | Implemented |
| FR-03 | A shopper can open a product in a quick view and see its details. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `js/components/quickview.js` | None (no automated test) | Implemented |
| FR-04 | A shopper can add a product in a chosen size to the bag. Sizes are XS to XXL. | Inferred from code | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `js/core/bag.js`, `js/components/quickview.js`, `js/data/products.js` | None (no automated test) | Implemented |
| FR-05 | A shopper can change the quantity of a bag line, or remove it. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `js/components/drawer.js`, `js/core/bag.js` | None (no automated test) | Implemented |
| FR-06 | A shopper can add or remove a product from the wishlist. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `js/core/bag.js`, `js/components/drawer.js` | None (no automated test) | Implemented |
| FR-07 | The bag and wishlist are kept after a page reload. | README.md | [ADR-0005](../adr/0005-client-side-state-in-local-storage.md), [§8](../architecture/08-crosscutting-concepts.md) | `js/core/store.js`, `js/core/bag.js` | None (no automated test) | Implemented |
| FR-08 | The bag and wishlist stay in step across open tabs. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `js/core/store.js`, `js/core/bag.js` | None (no automated test) | Implemented |
| FR-09 | A product card shows its back image on hover, or on the centred card on touch. | README.md | [§5](../architecture/05-building-block-view.md) | `js/components/card.js` | None (no automated test) | Implemented |
| FR-10 | A visitor can choose system, full or reduced motion from the footer switch. | README.md, Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `js/components/motion-toggle.js`, `js/core/motion.js` | None (no automated test) | Implemented |
| FR-11 | On small screens, the navigation opens as a sheet, and the current page is marked. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `js/core/nav.js`, `css/layout.css` | None (no automated test) | Implemented |
| FR-12 | The lookbook page shows panels that move with scrolling. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `lookbook.html`, `js/effects/lookbook.js` | None (no automated test) | Implemented |
| FR-13 | A product URL with a `?p=` parameter opens that product in the quick view. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `js/components/quickview.js` | None (no automated test) | Implemented |
| FR-14 | The footer links to FAQ, returns, privacy, terms and contact sections of the story page. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `index.html`, `story.html` | None (no automated test) | Unverified |
| FR-15 | The home page plays a first-visit intro (the first stroke) and a preloader plate. The plate is skipped on repeat visits in a session. | README.md | [§6](../architecture/06-runtime-view.md) | `js/effects/hero.js`, `js/components/preloader.js`, `js/main.js` | None (no automated test) | Implemented |

FR-14 is Unverified because the anchors (`#faq`, `#returns`, `#privacy`, `#terms`, `#contact`) were
not checked against the ids in `story.html`.

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Page content is visible when scripts do not run. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0002](../adr/0002-hand-written-static-site-no-build-step.md) | `index.html`, `js/main.js` | None (no automated test) | Implemented |
| NFR-02 | Reduced motion is honoured, and the reveal skips animation when it is on. | README.md | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `js/core/motion.js`, `js/core/reveal.js`, `css/motion.css` | None (no automated test) | Implemented |
| NFR-03 | At most six reveal animations run at once, and at most two full-bleed surfaces. | Inferred from code | [§10](../architecture/10-quality-requirements.md) | `js/core/reveal.js` | None (no automated test) | Implemented |
| NFR-04 | One animation frame loop is used, with reads before writes and a change guard. | README.md | [§4](../architecture/04-solution-strategy.md), [§8](../architecture/08-crosscutting-concepts.md) | `js/core/raf.js` | None (no automated test) | Implemented |
| NFR-05 | The full-screen flash is limited to two per page load and about three per second. | Inferred from code | [§10](../architecture/10-quality-requirements.md), [§11](../architecture/11-risks-and-technical-debt.md) (R-08) | `js/effects/shuchusen.js` | None (no automated test) | Implemented |
| NFR-06 | Links and asset paths are relative, so the site works on the GitHub Pages project subpath. 404.html is the exception. | README.md | [ADR-0003](../adr/0003-github-pages-project-page-relative-paths.md) | `404.html`, `.nojekyll`, `tools/check-paths.sh` | None (no automated test). Static gate: `tools/check-paths.sh` | Implemented |
| NFR-07 | Fonts are self-hosted, with no third-party font service. | Inferred from code | [§2](../architecture/02-architecture-constraints.md) | `css/tokens.css`, `font/anton-400.woff2` | None (no automated test) | Implemented |
| NFR-08 | The page has accessibility hooks: a skip link, current-page marking, live announcements and native dialogs. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `index.html`, `js/core/nav.js`, `js/components/filter.js` | None (no automated test) | Implemented |
| NFR-09 | Mobile performance is kept in check by a pixel-ratio cap on the footer canvas and a deferred hero video. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `js/effects/inkbasin.js`, `js/effects/hero.js` | None (no automated test) | Unverified |
| NFR-10 | Stored bag and wishlist data is checked on load and on change from another tab. | Inferred from code | [ADR-0005](../adr/0005-client-side-state-in-local-storage.md), [§8](../architecture/08-crosscutting-concepts.md) | `js/core/bag.js` | None (no automated test) | Implemented |

NFR-09 is Unverified because the frame rates and load times are not measured in the repository.

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 15 |
| Non-functional requirements (NFR) | 10 |
| Requirements with automated tests | 0 |
| Requirements with a static gate (not a test) | 1 (NFR-06, `tools/check-paths.sh`) |
| Implemented | 23 |
| Partial | 0 |
| Not implemented | 0 |
| Unverified | 2 (FR-14, NFR-09) |

## Gaps

### Requirements without automated tests
- All 25 requirements. No test suite, test folder or test configuration exists.
- Static gate `tools/check-paths.sh` covers NFR-06 and paths, but it is not a test and is run by hand.
- A runtime check, `js/dev/verify-data.js`, runs on localhost only. It checks image loading and declared sizes. It is not a test and is not part of the rows above.

### Documented features missing from the code
- None found. The README says there is no checkout, so checkout is not a requirement.
- Two items cannot be confirmed by static reading: the story page anchors used by the footer (FR-14) and the performance behaviour on devices (NFR-09).

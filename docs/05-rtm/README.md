# Requirements Traceability Matrix

The requirements below were traced against commit `07aaa1d` on 2026-12-06. The repository has no
requirements document. The README describes the storefront's features and rules, and the rest
were inferred from the code and its comments. The Source column says which is which. Each row is
a statement of what the code does, not a product decision by the owners. Status describes the
code. The Verification column lists automated tests, and there are none.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | A shopper can browse the ten products on the collection page. | `README.md`, Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-product-catalogue-as-js-data-module.md), [C4 Level 3](../03-c4-model/03-component.md) | `collection.html`, `js/data/products.js`, `js/components/card.js` | None (no automated test) | Implemented |
| FR-02 | A shopper can filter the collection to sale products or full-price products. | Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md#scenario-3-filter-the-collection) | `js/components/filter.js`, `collection.html` | None (no automated test) | Implemented |
| FR-03 | A shopper can open a product in a quick view and see its details. | Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md) | `js/components/quickview.js` | None (no automated test) | Implemented |
| FR-04 | A shopper can add a product in a chosen size to the bag. Sizes are XS to XXL. | Inferred from code | [arc42 §6](../02-arc42/06-runtime-view.md#scenario-2-add-a-product-to-the-bag), [§8](../02-arc42/08-crosscutting-concepts.md#validation-and-input-sanitising) | `js/core/bag.js`, `js/components/quickview.js`, `js/data/products.js` | None (no automated test) | Implemented |
| FR-05 | A shopper can change the quantity of a bag line, up to 99, or remove the line. | Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#validation-and-input-sanitising) | `js/components/drawer.js`, `js/core/bag.js` | None (no automated test) | Implemented |
| FR-06 | A shopper can add or remove a product from the wishlist. | Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md) | `js/core/bag.js`, `js/components/drawer.js` | None (no automated test) | Implemented |
| FR-07 | The bag and wishlist are kept after a page reload. | `README.md` | [ADR-0005](../04-adr/0005-client-side-state-in-local-storage.md), [arc42 §8](../02-arc42/08-crosscutting-concepts.md#persistence) | `js/core/store.js`, `js/core/bag.js` | None (no automated test) | Implemented |
| FR-08 | The bag and wishlist stay in step across open tabs. | Inferred from code | [arc42 §6](../02-arc42/06-runtime-view.md#scenario-2-add-a-product-to-the-bag), [ADR-0005](../04-adr/0005-client-side-state-in-local-storage.md) | `js/core/store.js`, `js/core/bag.js` | None (no automated test) | Implemented |
| FR-09 | A product card shows its back image on hover, or on the centred card on touch. | `README.md`, Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md) | `js/components/card.js` | None (no automated test) | Implemented |
| FR-10 | A visitor can choose system, full or reduced motion from the footer switch. | `README.md`, Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#motion-and-reduced-motion), [ADR-0005](../04-adr/0005-client-side-state-in-local-storage.md) | `js/components/motion-toggle.js`, `js/core/motion.js`, `index.html` | None (no automated test) | Implemented |
| FR-11 | On small screens, the navigation opens as a sheet, and the current page is marked. | Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#accessibility) | `js/core/nav.js`, `css/layout.css` | None (no automated test) | Implemented |
| FR-12 | The lookbook page shows panels that move with scrolling. | Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md), [C4 Level 3](../03-c4-model/03-component.md) | `lookbook.html`, `js/effects/lookbook.js` | None (no automated test) | Implemented |
| FR-13 | A product link with a `?p=` parameter opens that product in the quick view. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#urls-and-navigation) | `js/components/quickview.js` | None (no automated test) | Implemented |
| FR-14 | The footer links to the FAQ, returns, privacy, terms and contact sections of the story page. | Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md) | `index.html`, `story.html` | None (no automated test) | Implemented |
| FR-15 | The home page plays a first-visit intro (the first stroke) behind a preloader plate. The plate is skipped on repeat visits in a session. | `README.md`, Inferred from code | [arc42 §6](../02-arc42/06-runtime-view.md#scenario-1-first-visit-and-boot), [C4 Level 3](../03-c4-model/03-component.md) | `js/effects/hero.js`, `js/components/preloader.js`, `js/main.js` | None (no automated test) | Implemented |
| FR-16 | Prices are shown in Australian dollars with two decimal places. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#internationalisation-and-locale), [ADR-0004](../04-adr/0004-product-catalogue-as-js-data-module.md) | `js/data/products.js` (`CURRENCY`, `fmt`, `priceOf`) | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Page content is visible when scripts do not run. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#error-handling-and-resilience), [ADR-0002](../04-adr/0002-hand-written-static-site-no-build-step.md) | `index.html`, `js/main.js` | None (no automated test) | Implemented |
| NFR-02 | Reduced motion is honoured, and the reveal skips animation when it is on. | `README.md` | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#motion-and-reduced-motion), [§10](../02-arc42/10-quality-requirements.md) | `js/core/motion.js`, `js/core/reveal.js`, `css/motion.css` | None (no automated test) | Implemented |
| NFR-03 | At most six reveal animations run at once, and at most two full-bleed surfaces. | Inferred from code | [arc42 §10](../02-arc42/10-quality-requirements.md), [ADR-0006](../04-adr/0006-one-frame-loop-and-capped-reveal-queue.md) | `js/core/reveal.js` | None (no automated test) | Implemented |
| NFR-04 | Scroll-driven effects share one animation frame loop, with reads before writes and a change guard. | `README.md`, Inferred from code | [arc42 §4](../02-arc42/04-solution-strategy.md), [§8](../02-arc42/08-crosscutting-concepts.md#performance), [ADR-0006](../04-adr/0006-one-frame-loop-and-capped-reveal-queue.md) | `js/core/raf.js`, `js/effects/inkbasin.js` (second loop) | None (no automated test) | Partial |
| NFR-05 | The full-screen flash is limited to two per page load and about three per second. | Inferred from code | [arc42 §10](../02-arc42/10-quality-requirements.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-08) | `js/effects/shuchusen.js` | None (no automated test) | Implemented |
| NFR-06 | Links and asset paths are relative, so the site works on the GitHub Pages project subpath. `404.html` is the exception. | `README.md` | [ADR-0003](../04-adr/0003-github-pages-project-page-relative-paths.md), [arc42 §7](../02-arc42/07-deployment-view.md) | `404.html`, `.nojekyll`, `tools/check-paths.sh` | None (no automated test). The static gate is listed under Gaps | Implemented |
| NFR-07 | Fonts are self-hosted, with no third-party font service. | Inferred from code | [arc42 §2](../02-arc42/02-architecture-constraints.md) | `css/tokens.css`, `font/` | None (no automated test) | Implemented |
| NFR-08 | The page has accessibility hooks: a skip link, current-page marking, live announcements and native dialogs. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#accessibility) | `index.html`, `js/core/nav.js`, `js/components/filter.js`, `js/core/dom.js` | None (no automated test) | Implemented |
| NFR-09 | Mobile performance is kept in check by a pixel-ratio cap on the footer canvas and a deferred hero video. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#performance), [§10](../02-arc42/10-quality-requirements.md) | `js/effects/inkbasin.js`, `js/effects/hero.js` | None (no automated test) | Unverified |
| NFR-10 | Stored bag and wishlist data is checked on load and on change from another tab. | Inferred from code | [ADR-0005](../04-adr/0005-client-side-state-in-local-storage.md), [arc42 §8](../02-arc42/08-crosscutting-concepts.md#validation-and-input-sanitising) | `js/core/bag.js` | None (no automated test) | Implemented |
| NFR-11 | External links open in a new tab and use `rel="noopener noreferrer nofollow"`. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md#security) | `index.html` (footer) | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 27 (16 FR, 11 NFR) |
| With an automated test | 0 |
| With a static gate (not a test) | 1 (NFR-06, `tools/check-paths.sh`) |
| Implemented / Partial / Not implemented / Unverified / Removed | 25 / 1 / 0 / 1 / 0 |

## Gaps

- **No automated test:** all 27 requirements. The repository has no test suite, test folder or
  test configuration. `tools/check-paths.sh` is a static gate, not a test, and is run by hand.
  `js/dev/verify-data.js` is a runtime check that runs on localhost only. It is not a test.
- **Partial:** NFR-04. The footer ink canvas (`js/effects/inkbasin.js`) runs its own
  `requestAnimationFrame` loop while it is on screen, so the site does not have a single loop.
  The README rule says it must have one. See [ADR-0006](../04-adr/0006-one-frame-loop-and-capped-reveal-queue.md)
  and [arc42 §11](../02-arc42/11-risks-and-technical-debt.md) (R-13).
- **Unverified:** NFR-09. Frame rates and load times are not measured in the repository, and the
  hero video load depends on the connection. Reading the code cannot confirm the result.
- **Stated but not implemented:** none found. The README says there is no checkout, so checkout
  is not a requirement.
- **Stated in the docs, not in code:** none found.

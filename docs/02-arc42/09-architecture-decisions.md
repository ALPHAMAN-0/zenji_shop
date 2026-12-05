# 9. Architecture decisions

Each significant decision is recorded as an ADR in [../04-adr/](../04-adr/README.md). The ADR index
is the authoritative list.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-hand-written-static-site-no-build-step.md) | Hand-written static site with no framework or build step | accepted | 2026-09-04 |
| [0003](../04-adr/0003-github-pages-project-page-relative-paths.md) | GitHub Pages project page with relative paths | accepted | 2026-09-04 |
| [0004](../04-adr/0004-product-catalogue-as-js-data-module.md) | Product catalogue as a JavaScript data module | accepted | 2026-09-04 |
| [0005](../04-adr/0005-client-side-state-in-local-storage.md) | Client-side state in localStorage | accepted | 2026-09-04 |
| [0006](../04-adr/0006-one-frame-loop-and-capped-reveal-queue.md) | One frame loop and a capped reveal queue for motion | accepted | 2026-09-04 |

New decisions get a new ADR. An accepted ADR is never rewritten. A decision that changes is
superseded by a new ADR, and the old one is marked as superseded.

**Evidence:** `docs/04-adr/`, `js/core/store.js`, `js/core/raf.js`, `js/core/reveal.js`,
`js/data/products.js`

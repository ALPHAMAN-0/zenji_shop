# Architecture Decision Records

This folder records the significant technical decisions of the ZENJI storefront in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-hand-written-static-site-no-build-step.md) | Hand-written static site with no framework or build step | accepted | 2026-09-04 |
| [0003](0003-github-pages-project-page-relative-paths.md) | GitHub Pages project page with relative paths | accepted | 2026-09-04 |
| [0004](0004-product-catalogue-as-js-data-module.md) | Product catalogue as a JavaScript data module | accepted | 2026-09-04 |
| [0005](0005-client-side-state-in-local-storage.md) | Client-side state in localStorage | accepted | 2026-09-04 |
| [0006](0006-one-frame-loop-and-capped-reveal-queue.md) | One frame loop and a capped reveal queue for motion | accepted | 2026-09-04 |

ADRs 0002 to 0006 were backfilled from the code on 2026-12-05 and converted to MADR on
2026-12-06. Each file's "More Information" section says so. The template is [template.md](template.md).

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it in the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change is on `main`, and add a row to this table and to
   [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.

**Evidence:** `docs/04-adr/*.md`, `README.md`, `js/core/store.js`, `js/core/raf.js`,
`js/core/reveal.js`, `js/data/products.js`

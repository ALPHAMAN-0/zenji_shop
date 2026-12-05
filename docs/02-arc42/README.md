# arc42 architecture documentation

This folder follows the [arc42](https://arc42.org) template, one file per section. ZENJI is a
hand-written static site: five HTML pages, six CSS files and about forty ES modules. It is served
by GitHub Pages with no build step and no backend. The C4 diagrams live in
[03-c4-model](../03-c4-model/README.md) and the decisions in [04-adr](../04-adr/README.md). The
requirements are traced in the [RTM](../05-rtm/README.md).

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A storefront demo: ten products, bag and wishlist in the browser, no checkout; five quality goals |
| 2 | [Architecture constraints](02-architecture-constraints.md) | No framework and no build; GitHub Pages project path; relative paths; no CI or tests |
| 3 | [Context and scope](03-context-and-scope.md) | Static files plus browser storage; footer links to three social sites; no server |
| 4 | [Solution strategy](04-solution-strategy.md) | Plain files, one entry module, one product data module, storage in the browser |
| 5 | [Building block view](05-building-block-view.md) | Pages, styles, entry module, core, components, effects, data, authoring tools |
| 6 | [Runtime view](06-runtime-view.md) | Boot with the preloader plate, adding to the bag, filtering the collection |
| 7 | [Deployment view](07-deployment-view.md) | Static hosting on GitHub Pages; local preview with a Python server |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Storage, validation, error resilience, accessibility, reduced motion, performance |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Six ADRs: MADR format, static site, Pages paths, catalogue module, localStorage, motion loop |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and ten scenarios, each tied to code and an NFR |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | No tests, a second frame loop, a probe page in the published root, duplicated shell markup |
| 12 | [Glossary](12-glossary.md) | Domain words (bag, bleed, plate, hanko) and the project's own terms |

## Quick tour

For a ten-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md),
[§4](04-solution-strategy.md) and [§5](05-building-block-view.md). Then open the
[C4 Level 2 container view](../03-c4-model/02-container.md).

**Evidence:** `README.md`, `index.html`, `js/main.js`, `ARCHITECTURE.md`

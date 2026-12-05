# ADR-0004: Product catalogue as a JavaScript data module

**Date**: 2026-09-04
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date above is the earliest
dated evidence: the header of `js/data/products.js` says the filenames were verified on 2026-09-04.
The original decision date may be earlier and is unknown.

## Context
The ten products need prices, sale prices, sizes, colour data, copy and image references.
Each product has a front and a back image with declared sizes, and most have a hero image.
The images are named by hand because the filenames are not uniform (for example, Warrior Spirit has no `-1` file). The Pages host is
case-sensitive, while a Mac checkout is not. Several pages need the same product data, and
`js/dev/verify-data.js` checks the declared image sizes against the files.

## Decision
We keep the whole catalogue in one ES module, `js/data/products.js`, as an array of objects.
Its helper functions format prices and look up products by id. Pages that list products are
generated from this module by `tools/gen-markup.mjs`, and the output is committed.

## Alternatives Considered
### Alternative 1: Build filenames from the product slug
- **Pros**: Less repeated text.
- **Cons**: Breaks on Warrior Spirit, which has no `-1` file. The data header forbids it.
- **Why not**: The filenames are hand-authored by rule (`js/data/products.js` header).

### Alternative 2: JSON file or a headless CMS
- **Pros**: Editable without code. A CMS adds a review and publishing workflow.
- **Cons**: A JSON file needs a fetch from the browser, which adds a request and a failure path. A CMS needs an account and a build step.
- **Why not**: (inferred) The site has no backend and no build step (see [ADR-0002](0002-hand-written-static-site-no-build-step.md)).

## Consequences
### Positive
- One place to change a price, a sale or an image reference.
- Static pages stay complete with scripts off, because the generated markup is committed.
- `js/dev/verify-data.js` can compare declared and real image sizes on localhost.

### Negative
- Adding a product means editing a JavaScript file and regenerating markup by hand.
- Image filenames must match case exactly, and the check depends on a manual gate.

### Risks
- Generated markup can drift from the data if `tools/gen-markup.mjs` is not run after an edit.

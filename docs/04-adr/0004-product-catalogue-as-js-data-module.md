---
status: accepted
date: 2026-09-04
decision-makers: project maintainers
---

# Product catalogue as a JavaScript data module

## Context and Problem Statement

The ten products need prices, sale prices, sizes, colour data, copy and image references. Each
product has a front and a back image with declared sizes, and most have a hero image. The image
filenames are not uniform: one product has no `-1` file, so names cannot be built from a pattern.
The Pages host is case-sensitive, while a Mac checkout is not. Several pages list the same
products. How should the catalogue be stored and shared?

## Decision Drivers

* One place to change a price, a sale flag or an image reference.
* Pages must stay complete when scripts do not run.
* Image filenames must match the files exactly.
* The site has no backend and no build step ([ADR-0002](0002-hand-written-static-site-no-build-step.md)).

## Considered Options

* One ES module, `js/data/products.js`, holding an array of product objects
* Image filenames built from the product slug and a number
* A JSON file fetched by the browser, or a headless CMS

## Decision Outcome

Chosen option: "One ES module, `js/data/products.js`", because it is the single source of product
data, needs no request or build step, and the generated markup can be committed for pages that
must work without scripts.

We keep the whole catalogue in one ES module, `js/data/products.js`, as an array of objects. Its
helper functions format prices and look up products by id. Pages that list products are generated
from this module by `tools/gen-markup.mjs`, and the output is committed.

### Consequences

* Good, because a price, a sale or an image change is made in one file.
* Good, because the static pages stay complete with scripts off, since the generated markup is committed.
* Good, because `js/dev/verify-data.js` can compare declared and real image sizes on localhost.
* Bad, because adding a product means editing a JavaScript file and running the generator by hand.
* Bad, because image filenames must match case exactly, and that check depends on the manual gate.

### Confirmation

The file header of `js/data/products.js` forbids building filenames from a template. The gate
`tools/check-paths.sh` checks image case on the files it reads. `tools/gen-markup.mjs` regenerates
the grid markup between its markers, and the output is committed. The dev check reads the same
module on localhost.

## Pros and Cons of the Options

### One ES module

* Good, because it is one source and needs no network request.
* Bad, because the generator must be run by hand after each edit, so the markup can drift
  (see [ADR-0002](0002-hand-written-static-site-no-build-step.md)).

### Image filenames built from the product slug

* Good, because there is less repeated text.
* Bad, because one product has no `-1` file, so the pattern fails. The data header forbids it.

### A JSON file or a headless CMS

* Good, because a JSON file is editable without code, and a CMS has a publishing workflow.
* Bad, because a JSON file needs a fetch in the browser, which adds a request and a failure path.
  A CMS needs an account and a build step (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`js/data/products.js` (header, `PRODUCTS`, `priceOf`, `fmt`), `tools/gen-markup.mjs`,
`js/dev/verify-data.js`, `tools/check-paths.sh`. The date is the first commit that added the
catalogue (`b0cb209`, 2026-09-04); the file header says the filenames were verified that day. The
original decision date may be earlier and is not recorded. The original reasoning was not
recorded; points marked (inferred) are reconstructed.

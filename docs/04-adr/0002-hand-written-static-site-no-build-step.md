---
status: accepted
date: 2026-09-04
decision-makers: project maintainers
---

# Hand-written static site with no framework or build step

## Context and Problem Statement

The storefront has five pages, six stylesheets and about forty small modules. The README says it
is built with hand-written HTML, CSS and JavaScript only, with no framework, library, bundler or
dependencies, and that a user should be able to clone it and open it. Its look depends on
precise CSS (registered custom properties and mask animations) that the author tunes by hand.
Which technology should the site use, and does it need a build step?

## Decision Drivers

* The site must run from a plain static host with no server code.
* A visitor or maintainer must be able to read each page without tooling.
* The custom motion must be expressed directly in CSS and JavaScript.
* A small team must be able to edit the files by hand.

## Considered Options

* Hand-written HTML, CSS and native ES modules, no framework and no build step
* React or Next.js with Tailwind CSS
* A static site generator such as Eleventy or Jekyll

## Decision Outcome

Chosen option: "Hand-written HTML, CSS and native ES modules", because the README rules out
frameworks and build steps, the site has no backend, and the motion work needs direct control of
CSS and the frame loop.

We build the site as plain HTML pages, plain CSS files and native ES modules. No framework,
bundler or package manager is used. The authoring helpers in `tools/` are optional, are run by
hand and are never run in the browser.

### Consequences

* Good, because there is no install step, no lock file and no build output to check in.
* Good, because each page can be read without tooling.
* Good, because hosting is simple ([ADR-0003](0003-github-pages-project-page-relative-paths.md)).
* Bad, because the markup of the navigation and footer is copied into four pages, and
  `tools/sync-shell.mjs` must be run by hand.
* Bad, because no modules can be imported from npm, so shared code is written by hand.
* Bad, because development needs a local HTTP server, since ES modules do not load from `file://`.

### Confirmation

The repository has no `package.json`, no lock file and no build configuration. Every page
loads `js/main.js` as an ES module. `tools/check-paths.sh` is the pre-push gate for paths, CSS
and module specifiers. Because no CI workflow runs it, the gate is manual.

## Pros and Cons of the Options

### Hand-written HTML, CSS and native ES modules

* Good, because it matches the README rule and the site's size.
* Bad, because there is no automatic syntax or CSS check, only the manual gate.

### React or Next.js with Tailwind CSS

`ARCHITECTURE.md` describes this as the intended stack. It describes an intention, not code.

* Good, because components, routing and a large ecosystem are available.
* Bad, because it needs a build, dependencies and a deploy step, and the repository would need a
  manifest and a lock file.
* Bad, because the custom motion would be harder to express (inferred).

### A static site generator such as Eleventy or Jekyll

* Good, because it provides templates for the repeated shell markup.
* Bad, because it adds a build step and its configuration. Jekyll also drops underscore-prefixed
  files unless `.nojekyll` is present (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`README.md` ("no framework, no library, no bundler, no build step, no dependencies"), `index.html`,
`js/main.js`, `tools/sync-shell.mjs`, `ARCHITECTURE.md`. The date is the first commit that added
the site's HTML and scripts (`b0cb209`, 2026-09-04). The original reasoning was not recorded;
points marked (inferred) are reconstructed. See [ADR-0003](0003-github-pages-project-page-relative-paths.md)
and [ADR-0005](0005-client-side-state-in-local-storage.md).

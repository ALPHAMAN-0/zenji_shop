# ADR-0002: Hand-written static site with no framework or build step

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown: no dated file in the repository shows when this choice was made.

## Context
The storefront has five pages, six stylesheets and about forty small modules. The README says
it is built with hand-written HTML, CSS and JavaScript only, with no framework, library,
bundler or dependencies, and that a user should be able to clone it and open it. The
site has no package manifest. Its look depends on precise CSS, such as registered custom
properties and mask animations, which the author tunes by hand. The `tools/` scripts are
run by hand and their output is committed.

## Decision
We build the site as plain HTML pages, plain CSS files and native ES modules. No framework,
bundler or package manager is used. Authoring helpers in `tools/` are optional and never run in the browser.

## Alternatives Considered
### Alternative 1: React or Next.js with Tailwind CSS
- **Pros**: Components, routing and a large ecosystem. `ARCHITECTURE.md` says this was the
  intended stack, and it describes the stack as an intent rather than as code.
- **Cons**: Needs a build, dependencies and a deploy step. The brand's custom motion would
  be harder to express. The repository would need a manifest and lock file.
- **Why not**: (inferred) The README rules out frameworks and build steps for this project.

### Alternative 2: Static site generator (for example Eleventy or Jekyll)
- **Pros**: Templates for repeated markup such as the shell.
- **Cons**: Adds a build step and its configuration. Jekyll would also drop underscore files
  unless `.nojekyll` is used.
- **Why not**: (inferred) The repository avoids any build step, and the shell is copied by `tools/sync-shell.mjs` instead.

## Consequences
### Positive
- Clone and open. No install step, no lock file, no build output to check in.
- Each page is readable without tooling.
- Hosting is simple (see [ADR-0003](0003-github-pages-project-page-relative-paths.md)).

### Negative
- Shared markup is duplicated across four pages. `tools/sync-shell.mjs` must be run by hand.
- No modules can be imported from npm. Shared code is written by hand.
- Development needs a local HTTP server, because ES modules do not work from file://.

### Risks
- Without a build, there is no automatic check of syntax or CSS. The pre-push gate in
  `tools/check-paths.sh` is the only check, and it is manual.

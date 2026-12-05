---
status: accepted
date: 2026-09-04
decision-makers: project maintainers
---

# GitHub Pages project page with relative paths

## Context and Problem Statement

The live site is a GitHub Pages project page under the `/zenji_shop/` path, not a site at the
root of the account's Pages domain. A URL that starts with a slash points to the account root,
which is a different site, and the README warns about it. The 404 page is served for any
requested URL, so it cannot rely on relative paths. A `<video>` with a wrong source fails
silently. How should links and asset paths be written so the site works on that subpath?

## Decision Drivers

* The site must work at the project path that GitHub Pages gives it.
* Broken paths must be caught before a push, because some failures are silent.
* The rule must be simple enough for a hand-written site.

## Considered Options

* Relative URLs everywhere, with one exception for `404.html`, and a pre-push gate
* A custom domain at the root, so absolute paths work
* A `<base href>` element, so relative paths are easier to write

## Decision Outcome

Chosen option: "Relative URLs everywhere, with one exception for `404.html`", because it works at
any subpath without a domain or server setup, and the repository can check it with a script.

We use relative URLs everywhere except `404.html`, which uses absolute paths that start with the
project name. We commit a `.nojekyll` file at the root, so Pages serves underscore-prefixed files
and inline scripts unchanged. The pre-push gate `tools/check-paths.sh` checks these rules.

### Consequences

* Good, because the site works at the project path and keeps working if the project moves.
* Good, because no server configuration is needed beyond Pages.
* Bad, because the author must remember the rule, and an absolute path is an easy mistake.
* Bad, because `404.html` is an exception and must be edited with the project name in it.

### Confirmation

`tools/check-paths.sh` rejects absolute paths outside `404.html`, a `<base>` element, and missing
`.nojekyll`. The README tells the maintainer to run it before every push. No CI workflow runs it,
so this is a manual check. Gate 3 rules out `<base href>`.

## Pros and Cons of the Options

### Relative URLs with a pre-push gate

* Good, because it works without a custom domain.
* Bad, because the check is manual.

### A custom domain at the root

* Good, because absolute paths work everywhere.
* Bad, because it needs a domain and DNS setup, which the repository does not show (inferred).

### A `<base href>` element

* Good, because relative paths are easier to write.
* Bad, because it breaks in-page anchors, and the project's own gate rejects it.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`README.md` ("Always relative paths, no leading `/`"), `404.html`, `.nojekyll`,
`tools/check-paths.sh`, `sitemap.xml`, `robots.txt`. The date is the first commit that added
`.nojekyll`, `404.html` and the gate (`b0cb209`, 2026-09-04). The original reasoning was not
recorded; points marked (inferred) are reconstructed. If the repository is renamed, the project
name in `404.html` and the URLs in `sitemap.xml`, `robots.txt` and the canonical link must change
too. See [ADR-0002](0002-hand-written-static-site-no-build-step.md).

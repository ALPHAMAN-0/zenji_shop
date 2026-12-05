# ADR-0003: GitHub Pages project page with relative paths

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown: no dated file in the repository shows when this choice was made.

## Context
The live site is a GitHub Pages project page under the zenji_shop project path, on the account's Pages domain
(`README.md`, `sitemap.xml`). A leading slash in a URL points to the account root, which is a
different site, and `README.md` warns about it. The 404 page is served at
any requested URL, so it cannot use relative paths. A video with a bad source fails silently, so
paths must be right.

## Decision
We use relative URLs everywhere, except `404.html`, which uses absolute paths that start with the project name.
We commit a `.nojekyll` file at the root, so Pages serves underscore-prefixed files and
inline scripts unchanged. The pre-push gate `tools/check-paths.sh` checks these rules.

## Alternatives Considered
### Alternative 1: Use a custom domain at the root
- **Pros**: Absolute paths would work everywhere.
- **Cons**: Needs a domain and DNS setup that the repository does not show.
- **Why not**: (inferred) No custom domain is configured in the repository. The canonical URL is the project page.

### Alternative 2: Use `<base href>`
- **Pros**: Makes relative paths easier to write.
- **Cons**: Breaks in-page anchors. `tools/check-paths.sh` (gate 3) rejects it.
- **Why not**: It was ruled out by the project's own gate.

## Consequences
### Positive
- The site works at any subpath, and when the project moves.
- No server configuration is needed beyond Pages.

### Negative
- The author must remember the rule. Absolute paths are an easy mistake.
- `404.html` is an exception, and must be edited with the project name in it.

### Risks
- If the repository is renamed, the project name in the absolute paths of `404.html`, and the URLs in `sitemap.xml`, `robots.txt` and the canonical link, must change too.

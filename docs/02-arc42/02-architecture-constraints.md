# 2. Architecture constraints

Constraints are rules the design must follow. Most come from the README. The code enforces some
of them; the rest are rules the maintainer follows by hand.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Hand-written HTML, CSS and JavaScript only. No framework, library, bundler or build step. | `README.md` ("No framework, no library, no bundler, no build step, no dependencies"); [ADR-0002](../04-adr/0002-hand-written-static-site-no-build-step.md) |
| Hosted as a GitHub Pages project page under the path `/zenji_shop/`. | `README.md`, `sitemap.xml`, `robots.txt` |
| All asset paths are relative. A leading slash escapes the project page. The only exception is `404.html`. | `README.md`, `404.html`; [ADR-0003](../04-adr/0003-github-pages-project-page-relative-paths.md) |
| ES modules need an HTTP server. The `file://` scheme does not work. | `README.md` ("Run it") |
| Fonts are self-hosted. No CDN. | `css/tokens.css` (font-face comment); `font/` |
| The published tree must include `.nojekyll`, so Jekyll does not drop underscore-prefixed files. | `.nojekyll`, `tools/check-paths.sh` (gate 6) |
| Browser storage may be blocked or throw. Every read and write is guarded. | `js/core/store.js` |
| Module specifiers must be relative and end in `.js`, because there is no resolver on a static host. | `js/main.js` header comment |
| Only one `requestAnimationFrame` loop is allowed. **Not met:** the footer ink canvas runs its own loop (see R-13 in [§11](11-risks-and-technical-debt.md)). | `README.md`, `js/core/raf.js` header; `js/effects/inkbasin.js` |
| Durations and time literals live in `css/tokens.css`. | `README.md`, `tools/check-paths.sh` (gate 8) |
| Reduced motion changes token values. It never removes animations with a blanket rule. | `README.md`, `css/motion.css` |

## Organisational constraints

- The site has no CI workflow, no test suite and no linter configuration. There is no `.github/`
  folder in the repository.
- Authoring helpers in `tools/` are run by hand. The site never runs them, and their output is
  committed (`README.md`, "tools/ are authoring helpers").
- The pre-push gate is `tools/check-paths.sh`. The README says to run it before every push. No
  automation enforces it (inferred from the absence of CI files).

## Conventions

- Product image filenames are hand-authored and case-exact. They must never be built from a
  template such as slug plus a number and extension (`js/data/products.js` header).
- The nav and footer markup is copied into each HTML page. `tools/sync-shell.mjs` keeps the copies
  in step (see [ADR-0002](../04-adr/0002-hand-written-static-site-no-build-step.md)).
- Storage keys use the prefix `zenji.v1.` (exported from `js/core/store.js`).
- Each concern has its own folder under `js/`: `core`, `components`, `effects`, `data` and `dev`.
- Reduced motion changes token values. It never removes animations with a blanket rule (`README.md`).

**Evidence:** `README.md`, `.nojekyll`, `404.html`, `css/tokens.css`, `css/motion.css`,
`js/main.js`, `js/core/store.js`, `js/core/raf.js`, `js/effects/inkbasin.js`, `js/data/products.js`,
`tools/check-paths.sh`, `tools/sync-shell.mjs`

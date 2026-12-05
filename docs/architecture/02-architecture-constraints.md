# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Hand-written HTML, CSS and JavaScript only. No framework, library, bundler or build step. | `README.md` ("No framework, no library, no bundler, no build step, no dependencies") |
| Hosted as a GitHub Pages project page under the path /zenji_shop/. | `README.md`, `sitemap.xml`, `robots.txt` |
| All asset paths are relative. A leading slash escapes the project page. The only exception is `404.html`. | `README.md`, `404.html` |
| ES modules need an HTTP server. The file:// scheme does not work. | `README.md` ("Run it") |
| Fonts are self-hosted. No CDN. | `css/tokens.css` (font face comment) |
| Pages must include `.nojekyll`, so Jekyll does not drop underscore-prefixed files. | `.nojekyll`, `tools/check-paths.sh` (gate 6) |
| Browser storage may be blocked or throw. Every read and write is guarded. | `js/core/store.js` |
| Modules must use relative import specifiers that end in the js extension, because there is no resolver on a static host. | `js/main.js` header comment |
| Only one `requestAnimationFrame` loop is allowed. | `js/core/raf.js` header comment |
| Durations and time literals live in `css/tokens.css`. | `README.md`, `tools/check-paths.sh` (gate 8) |

## Organisational constraints

- The site has no CI workflow, no test suite and no linter configuration. No `.github/` folder exists in the repository.
- Authoring helpers in `tools/` are run by hand. The site never runs them, and their output is committed (`README.md`, "tools/ are authoring helpers").
- The pre-push gate is `tools/check-paths.sh`. The README says to run it before every push. No automation enforces it (inferred from the absence of CI files).

## Conventions

- Product image filenames are hand-authored and case-exact. They must never be built from a template such as slug plus a number and extension (`js/data/products.js`).
- The nav and footer markup is copied into each HTML page. `tools/sync-shell.mjs` keeps the copies in step.
- Storage keys use the prefix zenji.v1. (exported from `js/core/store.js`).
- Reduced motion changes token values. It never removes animations with a blanket rule (`README.md`).

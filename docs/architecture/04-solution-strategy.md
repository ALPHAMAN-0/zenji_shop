# 4. Solution strategy

The site is built as plain files that a browser can run directly. Each choice below
trades build tooling and framework features for something simpler to host and edit.

| Area | Choice | Why (source) | Decision |
|------|--------|--------------|----------|
| Language and UI | Hand-written HTML, CSS and ES modules. No framework. | `README.md` states the site is built with hand-written HTML, CSS and JavaScript only. | [ADR-0002](../adr/0002-hand-written-static-site-no-build-step.md) |
| Hosting | GitHub Pages project page, with relative paths and `.nojekyll` | `README.md`, `tools/check-paths.sh` | [ADR-0003](../adr/0003-github-pages-project-page-relative-paths.md) |
| Product data | One hand-maintained JavaScript array, `js/data/products.js`, used by every page | `js/data/products.js` header says it is the single source of truth | [ADR-0004](../adr/0004-product-catalogue-as-js-data-module.md) |
| State | Browser `localStorage` with a versioned prefix. No server. | `js/core/store.js`, `README.md` ("no checkout, front-end demo") | [ADR-0005](../adr/0005-client-side-state-in-local-storage.md) |
| Structure | One entry module (`js/main.js`) that starts each subsystem in its own guard | `js/main.js` | Not recorded as an ADR (inferred: a plain pattern) |
| Motion | Motion is driven by design tokens in `css/tokens.css` and by one scheduling loop | `css/tokens.css`, `js/core/raf.js`, `README.md` | Not recorded as an ADR |
| Performance | Concurrency cap of six reveals, weights for full-bleed surfaces, quantised progress, resize-time measurement | `js/core/reveal.js`, `js/core/raf.js` | Not recorded as an ADR |
| Progressive enhancement | Content is in the HTML. The `js-ready` class is added before first paint, so the page still works without script. | `index.html` head script | Not recorded as an ADR |

## Structure choices

- Each concern has its own folder: `core` for shared state and loops, `components` for
  UI widgets, `effects` for visual animations, `data` for the catalogue, and `dev` for
  localhost-only checks. See [section 5](05-building-block-view.md).
- The entry point is the only module script. Every other module is imported from there.
- Failures stay local. Every init runs inside its own guard, so one failing subsystem does
  not stop the rest (`js/main.js`, `run`).
- Pages are separate HTML files, not a single-page app. Each page includes the same
  stylesheets and the same entry module.

## Quality strategy

Quality goals are listed in [section 10](10-quality-requirements.md). The main
mechanisms are the reveal queue (`js/core/reveal.js`), the single frame loop
(`js/core/raf.js`), reduced-motion handling (`js/core/motion.js`), and the
photosensitivity cap for the full-screen flash (`js/effects/shuchusen.js`).

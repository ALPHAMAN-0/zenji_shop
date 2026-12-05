# 4. Solution strategy

The site is built as plain files that a browser can run directly. Each choice below trades build
tooling and framework features for something simpler to host and edit.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Language and UI | Hand-written HTML, CSS and ES modules. No framework. | [ADR-0002](../04-adr/0002-hand-written-static-site-no-build-step.md) |
| Hosting | GitHub Pages project page, with relative paths and `.nojekyll` | [ADR-0003](../04-adr/0003-github-pages-project-page-relative-paths.md) |
| Product data | One hand-maintained JavaScript array, `js/data/products.js`, used by every page that lists products | [ADR-0004](../04-adr/0004-product-catalogue-as-js-data-module.md) |
| State | Browser `localStorage` with a versioned prefix. No server. | [ADR-0005](../04-adr/0005-client-side-state-in-local-storage.md) |
| Motion performance | One frame loop for scroll effects, and a reveal queue capped at six. The footer canvas has its own loop (see R-13). | [ADR-0006](../04-adr/0006-one-frame-loop-and-capped-reveal-queue.md) |
| Structure | One entry module (`js/main.js`) starts each subsystem in its own guard | Not recorded as an ADR (inferred: a plain pattern) |
| Motion | Motion is driven by design tokens in `css/tokens.css`. Reduced motion swaps token values. | Not recorded as an ADR; the rule is in the README |
| Progressive enhancement | Content is in the HTML. The `js-ready` class is added before first paint, so the page still works without script. | Not recorded as an ADR |
| Quality gates | A Bash script checks paths, CSS and assets before each push | Not recorded as an ADR; see [§2](02-architecture-constraints.md) |

## Quality goals, and how they are met

| Quality goal | Main mechanism |
|--------------|----------------|
| Reliability: content visible when scripts fail | Each init runs in its own `try` block; the reveal waits for the plate or a 3000 ms net (`js/main.js`) |
| Performance: smooth motion | Reveal queue capped at six, one frame loop with a change guard (`js/core/reveal.js`, `js/core/raf.js`) |
| Accessibility: reduced motion and photosensitivity | Reduced motion from the system or the footer switch; the flash is limited (`js/core/motion.js`, `js/effects/shuchusen.js`) |
| Maintainability: simple hosting | Relative paths and a pre-push gate (`tools/check-paths.sh`) |
| Robust stored data | Sanitising on load and on external change (`js/core/bag.js`) |

## Structure choices

- Each concern has its own folder: `core` for shared state and loops, `components` for UI widgets,
  `effects` for visual animations, `data` for the catalogue, and `dev` for localhost-only checks.
  See [section 5](05-building-block-view.md).
- The entry point is the only module script. Every other module is imported from there, except the
  footer canvas loop and the one-shot calls noted in [section 8](08-crosscutting-concepts.md).
- Failures stay local. Every init runs inside its own guard, so one failing subsystem does not stop
  the rest (`js/main.js`, `run`).
- Pages are separate HTML files, not a single-page app. Each page includes the same stylesheets and
  the same entry module.

## Quality strategy

The quality goals are listed in [section 10](10-quality-requirements.md). The main mechanisms are
the reveal queue (`js/core/reveal.js`), the frame loop (`js/core/raf.js`), reduced-motion handling
(`js/core/motion.js`), and the photosensitivity cap for the full-screen flash
(`js/effects/shuchusen.js`).

**Evidence:** `README.md`, `js/main.js`, `js/core/reveal.js`, `js/core/raf.js`, `js/core/store.js`,
`js/core/motion.js`, `js/effects/shuchusen.js`, `js/data/products.js`, `css/tokens.css`,
`tools/check-paths.sh`

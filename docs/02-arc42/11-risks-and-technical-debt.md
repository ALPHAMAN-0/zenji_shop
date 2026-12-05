# 11. Risks and technical debt

Each item lists the evidence in the repository and a suggested mitigation, highest priority first.
Nothing here has been changed. The mitigations are suggestions for the maintainer to decide on.

| ID | Type | Risk or debt | Evidence | Suggested mitigation |
|----|------|--------------|----------|----------------------|
| R-01 | Quality | No automated tests. Browser behaviour is checked by hand. | No test folder or test configuration. `tools/check-paths.sh` (static) and `js/dev/verify-data.js` (localhost only) are the only checks. | Add a small browser smoke test for boot, bag and filter. Keep `tools/check-paths.sh` as the static gate. |
| R-02 | Debt | A probe page is in the published root. It is served by GitHub Pages and is not linked from the pages read. | `_probe.html` (a standalone page with the site's stylesheet links and one inline script) is tracked at the repository root. | Remove it or move it outside the published tree, after the maintainer confirms it is not needed. |
| R-03 | Debt | `ARCHITECTURE.md` describes an intended stack (Next.js, React, Tailwind CSS) and says no source exists. The code is hand-written HTML, CSS and JavaScript, and the README does not mention that stack. | `ARCHITECTURE.md` (Stack section) versus `README.md` and `js/`. | Update or retire `ARCHITECTURE.md` so that it matches the current code. |
| R-04 | Debt | Navigation and footer markup are copied into four pages. Copies can drift. The sync tool must be run by hand. | `index.html`, `collection.html`, `lookbook.html`, `story.html`, `tools/sync-shell.mjs` | Run `tools/sync-shell.mjs` after each change to the shell. Add the step to the pre-push checklist. |
| R-05 | Debt | The mobile breakpoint is written twice, once in CSS and once in JavaScript. | `js/core/nav.js` (`SHEET_MAX`, 959) and `css/layout.css` (media query) | Keep both in step. Record the value in one place if the design changes. |
| R-06 | Risk | Product photography is credited to zenji.shop. The repository states no licence for the images. | `README.md` (last line, "Product photography ... from zenji.shop") | Confirm the usage rights for the images before any public release, or replace them. |
| R-07 | Risk | Footer social links point to the home pages of TikTok, Instagram and Facebook, not to brand accounts. They may be placeholders. | `index.html`, footer "Follow the Lore" column | Confirm the intended accounts, or remove the links. |
| R-08 | Risk | Full-screen flashes and mask animations can affect some visitors, even though they are limited. | `js/effects/shuchusen.js`, `js/core/reveal.js` | Keep reduced motion honoured. Test with real devices before adding more effects. |
| R-09 | Debt | Stale ignore entries. The ignore file lists a Python script and a requirements file that are not in the repository. | `.gitignore` (`download_images.py`, `requirements.txt`) | Remove the stale entries, or add the files if they are needed. |
| R-10 | Debt | Root-level notes files (for example `Assets.md`, `Components.md`, `Core.md`) are short stubs with links. Their purpose is not documented, and they are published with the site. | Root folder listing | Document their purpose in the README, or remove them after review. |
| R-11 | Risk | The hero video is about 3 MB. It loads only after the poster and only on a fast connection. | `js/effects/hero.js` header comment, `image/hero.mp4` | Monitor load on real networks. Keep the deferred load. |
| R-12 | Scope | No checkout. The bag is a demo, and stored data lives only in the visitor's browser. | `README.md` | Record the business decision in an ADR if a checkout is planned. |
| R-13 | Debt | The footer ink canvas runs its own `requestAnimationFrame` loop, which breaks the README rule of one loop. The rule is also in [ADR-0006](../04-adr/0006-one-frame-loop-and-capped-reveal-queue.md). | `js/effects/inkbasin.js` (`schedule`, `frame`), `js/core/raf.js` header, `README.md` | Move the footer canvas into the frame loop as a task, or change the README rule and ADR-0006 with a new ADR. |

**Evidence:** `ARCHITECTURE.md`, `README.md`, `_probe.html`, `.gitignore`, `index.html`,
`js/core/nav.js`, `js/core/reveal.js`, `js/core/raf.js`, `js/effects/inkbasin.js`,
`js/effects/hero.js`, `js/effects/shuchusen.js`, `tools/sync-shell.mjs`

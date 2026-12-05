# 11. Risks and technical debt

Each item lists the evidence in the repository and a suggested mitigation. Nothing here
has been changed. Mitigations are suggestions for the maintainers to decide on.

| ID | Type | Risk or debt | Evidence | Suggested mitigation |
|----|------|--------------|----------|----------------------|
| R-01 | Quality | No automated tests. Behaviour in the browser is checked by hand. | No test folder or test config. `tools/check-paths.sh` (static) and `js/dev/verify-data.js` (localhost only) are the only checks. | Add a small browser smoke test for boot, bag and filter. Keep `tools/check-paths.sh` as the static gate. |
| R-02 | Debt | A probe page is in the repository root. It is served by GitHub Pages and is not linked from the pages read. | `_probe.html` (contrast probe with inline script). | Remove it or move it outside the published tree, after the maintainers confirm it is not needed. |
| R-03 | Debt | Outdated architecture file. It says the project is meant to use Next.js and Tailwind CSS, and that no source exists. This conflicts with the README. | `ARCHITECTURE.md` (stack section) versus `README.md`. | Update or retire `ARCHITECTURE.md` so that it matches the current code. |
| R-04 | Debt | Navigation and footer markup are copied into four pages. Copies can drift. The sync tool must be run by hand. | `index.html`, `collection.html`, `lookbook.html`, `story.html`, `tools/sync-shell.mjs` | Run `tools/sync-shell.mjs` after each change to the shell. Add the step to the pre-push checklist. |
| R-05 | Debt | The mobile breakpoint is written twice, once in CSS and once in JavaScript. | `js/core/nav.js` (SHEET_MAX comment) and `css/layout.css` | Keep both in step. Record the value in one place if the design changes. |
| R-06 | Risk | Product photography comes from a third-party site. The licence is not stated in the repository. | `README.md` (last line) | Confirm the usage rights for the images before any public release, or replace them. |
| R-07 | Risk | Footer social links point to the home pages of TikTok, Instagram and Facebook, not to brand accounts. They may be placeholders. | `index.html`, footer "Follow the Lore" column | Confirm the intended accounts, or remove the links. |
| R-08 | Risk | Full-screen flashes and mask animations can affect some visitors, even though they are limited. | `js/effects/shuchusen.js`, `js/core/reveal.js` | Keep reduced motion honoured. Test with real devices before adding more effects. |
| R-09 | Debt | Stale ignore entries. The ignore file lists a Python script and a requirements file that are not in the repository. | `.gitignore` | Remove the stale entries, or add the files if they are needed. |
| R-10 | Debt | Root-level notes files (`Assets.md`, `Core.md`, `Dev.md`, and similar) are short stubs with links. Their purpose is not documented. | Root folder listing | Document their purpose in the README, or remove them after review. |
| R-11 | Risk | Hero video is about 3 MB. It is loaded only after the poster and only on a fast connection. | `js/effects/hero.js` header comment | Monitor load on real networks. Keep the deferred load. |
| R-12 | Scope | No checkout. The bag is a demo, and stored data lives only in the visitor browser. | `README.md` | Record the business decision in an ADR if a checkout is planned. |

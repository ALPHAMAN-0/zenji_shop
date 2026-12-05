# 8. Crosscutting concepts

Concepts that apply across several building blocks. Each one names the code that implements it.

## Authentication and authorisation

Not applicable: the site has no accounts, no login and no protected pages.

## Persistence

| Store | Key (prefix `zenji.v1.`) | Holds | Source |
|-------|--------------------------|-------|--------|
| localStorage | `bag` | Array of lines: product id, size and quantity | `js/core/bag.js` |
| localStorage | `wish` | Array of product ids | `js/core/bag.js` |
| localStorage | `motion` | Motion choice: system, full or reduced | `js/core/motion.js` |
| sessionStorage | a session marker | Whether the first-visit plate has run in this session | `js/core/store.js`, `js/components/preloader.js` |

- Every read and write goes through `js/core/store.js`, inside try/catch. If storage is blocked,
  values are kept in memory for the session.
- The prefix is exported from `js/core/store.js`. The inline script in each page `<head>` reads the
  motion key before first paint (`index.html`, `collection.html`, `lookbook.html`, `story.html`).
- The bag and wishlist are saved as JSON and read back with a version prefix. A new version must use
  a new prefix. Changing the prefix would drop saved data (inferred).

## Validation and input sanitising

- Stored bag data is untrusted. It is filtered on load: entries need a string id, a valid size from
  XS to XXL, and a positive integer quantity capped at 99 (`js/core/bag.js`).
- Wishlist entries must be strings (`js/core/bag.js`).
- Unknown product ids and sizes are refused when adding to the bag (`addToBag`).
- Stored bag and wishlist values from other tabs go through the same sanitising.

## Error handling and resilience

- Each subsystem starts inside its own try block. A failure is logged with `console.warn` and boot
  continues (`js/main.js`, `run`).
- The reveal and the hero start are raced against a 3000 ms net, so content still shows if the
  preloader never settles.
- The inline script in each page head adds the `js-ready` class before first paint. If scripts do not
  run, the page stays a complete static document (`index.html`).
- Image and video failures are not reported at runtime, except by the localhost-only check. A video
  with a bad source fails silently, so paths must be checked (`js/effects/hero.js` comment).

## Logging

- Runtime logging is limited to `console.warn` for a failed init (`js/main.js`) and console output from
  the localhost-only data check (`js/dev/verify-data.js`).
- There is no analytics or remote logging in the files read.

## Accessibility

- Skip link to the main content (`index.html`).
- Current page is marked with `aria-current` (`js/core/nav.js`).
- Filter buttons use `aria-pressed`, and the result count is announced (`js/components/filter.js`).
- A polite live region and an assertive alert region are in the page shell (`index.html`).
- Quick view and the bag drawer use native `dialog` elements, which handle focus and Escape
  (`js/components/quickview.js`).
- Decorative Japanese text is marked with `lang="ja"` and `aria-hidden` where it is only decoration.

## Motion and reduced motion

- Durations and easing come from design tokens in `css/tokens.css`. The only time literals are there
  (enforced by `tools/check-paths.sh`, gate 8).
- Reduced motion is set by the system or by the footer switch. The switch overrides the system
  setting in both directions (`js/core/motion.js`).
- Reduced motion changes token values. It does not remove animations, so transition events still
  fire (`README.md`).
- The full-screen flash is limited to two per page load and about three per second
  (`js/effects/shuchusen.js`).

## Styling

- Registered custom properties (`@property`) in `css/tokens.css` allow animation of the mask values.
- Stylesheets load in a fixed order, with `css/motion.css` last (`index.html`, `README.md`).
- Typography uses self-hosted Anton and IBM Plex Mono (`css/tokens.css`, `font/`).

## Internationalisation and locale

- Interface text is English. Product names and labels include Japanese text with `lang="ja"`.
- Prices are in Australian dollars: the currency prefix is `A$` with two decimals (`js/data/products.js`,
  `CURRENCY` and `fmt`).

## Security

- External links use `rel="noopener noreferrer nofollow"` and open in a new tab (`index.html`).
- No user input is sent to a server. No forms are present in the files read.
- Stored values are not trusted. See Validation above.
- No secrets, tokens or credentials are present in the repository (checked by file list; no `.env`
  file is tracked).

## URLs and navigation

- All internal links and asset paths are relative, because the site is a project page (`README.md`).
- Deep link: `?p=` opens a product in the quick view, and browser history closes it
  (`js/components/quickview.js`).
- Nav matching compares file names only, because the site sits under a subpath (`js/core/nav.js`).

## Performance

- One `requestAnimationFrame` loop reads state first and writes after (`js/core/raf.js`). The footer
  ink canvas has a second loop, which runs only while the canvas is visible
  (`js/effects/inkbasin.js`, see R-13).
- Reveals are capped at six concurrent animations. Full-bleed surfaces weigh two (`js/core/reveal.js`).
- The hero video loads only after the poster, when the page is idle and the connection is not slow or
  metered, and motion is not reduced (`js/effects/hero.js`).
- The footer canvas caps device pixel ratio at 2, or 1.5 on coarse pointers (`js/effects/inkbasin.js`).

**Evidence:** `js/core/store.js`, `js/core/bag.js`, `js/core/motion.js`, `js/core/nav.js`,
`js/core/reveal.js`, `js/core/raf.js`, `js/components/*.js`, `js/effects/*.js`,
`js/data/products.js`, `index.html`, `css/tokens.css`, `css/motion.css`, `README.md`

---
status: accepted
date: 2026-09-04
decision-makers: project maintainers
---

# Client-side state in localStorage

## Context and Problem Statement

The bag, the wishlist and the motion preference must survive a page reload. The README says there
is no checkout and the site is a front-end demo, and the repository contains no server code.
Browsers can block storage or throw on access, for example in private browsing, and another tab
can write the same keys. Where should this state be kept?

## Decision Drivers

* The bag must survive a reload and stay in step across open tabs.
* The site must work without a server and without customer accounts.
* A blocked or corrupt store must not break the page.

## Considered Options

* Browser `localStorage` under a versioned prefix, guarded and with a memory fallback
* A server-side session or database
* Cookies
* `sessionStorage`

## Decision Outcome

Chosen option: "Browser `localStorage` under a versioned prefix", because it survives a reload, is
shared between tabs, needs no server, and the code can guard it.

We keep the bag, the wishlist and the motion preference in `localStorage`, under the prefix
`zenji.v1.`. Every read and write goes through `js/core/store.js` inside try/catch and falls back to
memory. Other tabs are notified through the `storage` event, and their values are sanitised before
use. `sessionStorage` holds only the first-visit plate marker.

### Consequences

* Good, because the bag works with no server and no account.
* Good, because a visitor whose storage is blocked still gets a working bag for the session.
* Good, because stored values are checked on load, so a corrupt entry cannot blank the page.
* Bad, because bag contents are lost if the visitor clears site data or uses another device.
* Bad, because changing the version prefix hides the existing data, so it must be changed with care.

### Confirmation

`js/core/store.js` is the only module that calls `localStorage` and `sessionStorage`, which a search
of `js/` confirms. `js/core/bag.js` sanitises the values it reads, including values from other tabs.
The prefix is exported from `js/core/store.js` and read by the inline script in each page head.

## Pros and Cons of the Options

### Browser localStorage with a memory fallback

* Good, because it needs nothing on the server.
* Bad, because the data is visible to any script on the same origin. The files read contain no
  third-party scripts.

### A server-side session or database

* Good, because state can survive a change of browser and can be shared.
* Bad, because it needs a backend, hosting and a privacy policy for stored data (inferred).

### Cookies

* Good, because they are sent with every request and are visible to a server.
* Bad, because they are sent with every request even when unused, and they are size-limited
  (inferred, since nothing on a server reads the state).

### sessionStorage

* Good, because it is cleared when the tab closes.
* Bad, because it is not shared across tabs, and a new tab starts empty. The bag must survive the
  visit and sync across tabs (inferred). It is used only for the first-visit marker.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`js/core/store.js`, `js/core/bag.js`, `js/core/motion.js`, `js/components/preloader.js`,
`index.html` (inline head script). The date is the first commit that added `js/core/store.js`
(`b0cb209`, 2026-09-04). The original reasoning was not recorded; points marked (inferred) are
reconstructed. See [ADR-0002](0002-hand-written-static-site-no-build-step.md) and
[ADR-0006](0006-one-frame-loop-and-capped-reveal-queue.md).

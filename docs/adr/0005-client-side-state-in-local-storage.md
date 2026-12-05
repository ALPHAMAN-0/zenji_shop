# ADR-0005: Client-side state in localStorage

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown: no dated file in the repository shows when this choice was made.

## Context
The bag, the wishlist and the motion preference must survive a page reload. The README says
there is no checkout and the site is a front-end demo. No server code exists in the repository.
Browsers can block storage or throw on access, for example in private browsing. Another tab can
also write the same keys.

## Decision
We keep the bag, the wishlist and the motion preference in `localStorage`, under a versioned
prefix. Every read and write goes through `js/core/store.js` inside try/catch and falls back to
memory. Other tabs are notified through the `storage` event, and their values are sanitised
before use.

## Alternatives Considered
### Alternative 1: Server-side session or database
- **Pros**: State survives a change of browser, and can be shared.
- **Cons**: Needs a backend, hosting and a privacy policy for stored data.
- **Why not**: (inferred) The project is a static site with no backend.

### Alternative 2: Cookies
- **Pros**: Sent with every request, and available to the server.
- **Cons**: Sent with every request even when unused. Size-limited.
- **Why not**: (inferred) Nothing on the server reads the state.

### Alternative 3: sessionStorage
- **Pros**: Cleared when the tab closes, which avoids long-lived data.
- **Cons**: Not shared across tabs, and lost on a new tab.
- **Why not**: (inferred) The bag must survive the visit and sync across tabs. `sessionStorage` is used only for the first-visit plate marker.

## Consequences
### Positive
- The bag works with no server and no account.
- A blocked-storage visitor still gets a working bag for the session.
- Stored values are checked on load, so a corrupt entry cannot blank the page.

### Negative
- Bag contents are lost if the visitor clears site data or uses another device.
- The version prefix must be changed with care, because changing it hides existing data.

### Risks
- Stored data is visible to any script on the same origin. The site has no third-party scripts in the files read.

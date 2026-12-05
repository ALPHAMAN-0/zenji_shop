# 3. Context and scope

## Business context

| Partner or user | Input to the system | Output from the system |
|-----------------|---------------------|------------------------|
| Shopper | Browsing, filters, size choice, bag and wishlist actions | Product pages, bag and wishlist views, sale prices |
| Repository maintainer | Edits to HTML, CSS, product data and images | The deployed static site |
| Content source (zenji.shop) | Product photography and reference content structure (README) | Images and layout under `image/` and `js/data/products.js` |

The site takes no payments, stores no customer data on a server and has no accounts.
The README states that there is no checkout.

## Technical context

The system is static. The browser loads files from GitHub Pages and runs everything on
the client. The only external network targets in the code are the social links in the
footer, which open in a new tab (`index.html`, footer "Follow the Lore" column).

```mermaid
flowchart LR
    Shopper["Shopper browser"]
    Site["ZENJI static site"]
    Pages["GitHub Pages host"]
    LS["Browser localStorage"]
    Social["Social sites TikTok Instagram Facebook"]
    Maint["Maintainer editor and git"]

    Maint -->|"edit and push"| Pages
    Pages -->|"serves HTML CSS JS image font"| Shopper
    Shopper -->|"runs modules"| Site
    Site -->|"bag wishlist motion"| LS
    LS -->|"storage event to other tabs"| Site
    Shopper -.->|"footer links open in new tab"| Social
```

### Channels

| Channel | Protocol or medium | Notes |
|---------|--------------------|-------|
| Browser to host | HTTPS (GitHub Pages) | Relative URLs, project-page subpath |
| Browser to storage | `localStorage` and `sessionStorage` | Wrapped in try/catch (`js/core/store.js`) |
| Tab to tab | `storage` event | Keeps bag and wishlist in step (`js/core/store.js`) |
| Footer links | Plain links with `rel="noopener noreferrer nofollow"` | Leave the site (`index.html`) |

## Scope

In scope: the static front end (pages, styles, scripts, data, images, fonts), the
authoring helpers in `tools/`, and the documentation under `docs/`.

Out of scope: checkout, payments, customer accounts, a backend API and server-side
rendering. None of these appear in the code. No analytics script was seen in the files
read for this review (inferred; the HTML files were not searched in full).

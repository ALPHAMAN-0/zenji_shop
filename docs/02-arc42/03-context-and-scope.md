# 3. Context and scope

The system is static. The browser loads files from GitHub Pages and runs everything on the client.
The only external network targets in the code are the social links in the footer, which open in a
new tab. The system context diagram is in
[C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Business context

| Partner or user | Input to the system | Output from the system |
|-----------------|---------------------|------------------------|
| Shopper | Browsing, filters, size choice, bag and wishlist actions | Product pages, bag and wishlist views, sale prices |
| Maintainer | Edits to HTML, CSS, product data and images | The deployed static site |
| Content source (zenji.shop) | Product photography and reference content structure (README) | Images and layout under `image/` and `js/data/products.js` |

The site takes no payments, stores no customer data on a server and has no accounts. The README
states that there is no checkout.

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser to host | HTTPS (GitHub Pages), relative URLs under the project path | Static file delivery |
| Browser to storage | `localStorage` and `sessionStorage`, JSON values | Wrapped in try/catch (`js/core/store.js`) |
| Tab to tab | `storage` event | Keeps the bag and wishlist in step (`js/core/store.js`) |
| Footer links | Plain links with `rel="noopener noreferrer nofollow"`, `target="_blank"` | Leave the site (`index.html`, footer "Follow the Lore" column) |

## Scope

In scope: the static front end (pages, styles, scripts, data, images, fonts), the authoring helpers
in `tools/`, and the documentation under `docs/`.

Out of scope: checkout, payments, customer accounts, a backend API and server-side rendering. None
of these appear in the code. No analytics or tracking script is present: a search of the site
files for common analytics names found none, and the Our Story page says no analytics are collected.

**Evidence:** `README.md`, `index.html`, `robots.txt`, `sitemap.xml`, `js/core/store.js`

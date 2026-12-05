# C4 Level 1: System context, ZENJI Storefront

This diagram shows the storefront as one box, the two people who use it and the external
systems it depends on. It is for everyone, including readers who have never seen the code.

```mermaid
flowchart TB
    shopper(["<b>Shopper</b><br/>[Person]<br/>Browses the collection, builds a bag and wishlist"])
    maint(["<b>Maintainer</b><br/>[Person]<br/>Edits the pages, data and images, publishes them"])
    site["<b>ZENJI Storefront</b><br/>[Software System]<br/>Static streetwear storefront demo with no checkout"]
    pages["<b>GitHub Pages</b><br/>[External System: static hosting]<br/>Serves the repository files over HTTPS"]
    social["<b>Social Networks</b><br/>[External System]<br/>TikTok, Instagram and Facebook home pages"]

    shopper -->|"Browses and uses the bag using<br/>[HTTPS, browser]"| site
    maint -->|"Pushes the repository to, using<br/>[git]"| pages
    pages -->|"Serves HTML, CSS, JavaScript and images to<br/>[HTTPS]"| shopper
    shopper -.->|"Opens footer links in a new tab using<br/>[HTTPS]"| social

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class shopper,maint c4person
    class site c4system
    class pages,social c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Shopper | Person | Web browser | Browses products, filters them, opens quick view, builds a bag and wishlist |
| Maintainer | Person | Editor and git | Edits HTML, CSS, product data and images, runs the authoring tools, pushes commits |
| ZENJI Storefront | Software system | Static HTML, CSS and ES modules | Presents the catalogue and keeps the bag and wishlist in the browser |
| GitHub Pages | External system | GitHub Pages project site | Hosts the published files at the project path `/zenji_shop/` |
| Social Networks | External system | Third-party websites | Receive visitors only through footer links; no data is sent to them by the code |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Shopper | ZENJI Storefront | Browses, filters, builds the bag and wishlist | HTTPS, browser |
| Maintainer | GitHub Pages | Publishes the repository files | git (`publish files from the repository`, Pages settings are not in the repository) |
| GitHub Pages | Shopper | Serves pages, styles, scripts, images and fonts | HTTPS |
| Shopper | Social Networks | Follows footer links, which open in a new tab | HTTPS, `rel="noopener noreferrer nofollow"` |

The site has no backend, no payment provider, no email service and no customer accounts. The
code makes no network request to any service of its own. The README states that there is no
checkout.

**Evidence:** `README.md`, `index.html` (footer "Follow the Lore" column), `sitemap.xml`,
`robots.txt`, `js/core/store.js`

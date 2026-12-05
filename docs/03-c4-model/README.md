# C4 model: architecture diagrams

The C4 model (https://c4model.com, by Simon Brown) shows the architecture as maps at
different zoom levels, from the whole system down to its code. The diagrams on these pages
are the single source: [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The storefront as one box, its users and the external systems it touches | Everyone |
| 2 | [Container](02-container.md) | The runnable and stored parts: web pages, site scripts, browser storage, authoring tools | Technical people |
| 3 | [Component](03-component.md) | The modules inside the site scripts | Developers |
| 4 | [Code](04-code.md) | The data shapes of the catalogue and the bag (only where it helps) | Developers |
| + | [Deployment](05-deployment.md) | Where the files are hosted and where the code runs | Developers, operators |

A "container" in C4 is anything that runs or stores data separately. Here that means the
static pages, the browser-side scripts, the browser storage and the authoring tools. It is not
a Docker container.

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules used here

1. Every element shows its name, its type in brackets, its technology (containers and
   components) and a one-line responsibility.
2. Every arrow has a label: what it does, and the protocol or technology in brackets.
3. Every diagram has a heading that says its level and scope.
4. No diagram has more than about 15 elements. Larger parts are split by area.
5. Names are the same on every level, in arc42, in the ADRs and in the RTM. The names are
   listed in the table below.
6. Only what exists. Every element and arrow is backed by code or configuration. Platform
   behaviour that the code relies on is marked `(inferred)`.

## Names used on every page

| Name | Kind | Meaning |
|------|------|---------|
| Shopper | Person (role: visitor) | Browses, filters and builds a bag and wishlist |
| Maintainer | Person (role: repository maintainer) | Edits the files, runs the authoring tools, publishes with git |
| ZENJI Storefront | Software system | The whole static site |
| Web Pages | Container (HTML and CSS) | The five HTML pages and six stylesheets |
| Site Scripts | Container (ES modules, JavaScript) | The modules loaded by every page through `js/main.js` |
| Browser Storage | Data store (localStorage, sessionStorage) | Bag, wishlist, motion choice, first-visit marker |
| Authoring Tools | Container (Node.js and shell scripts, run by hand) | Path gate, markup generator, shell sync |
| GitHub Pages | External system (static hosting) | Serves the repository files over HTTPS |
| Social Networks | External system | TikTok, Instagram and Facebook, linked from the footer |

## Pages in this folder

- [01-system-context.md](01-system-context.md): Level 1
- [02-container.md](02-container.md): Level 2
- [03-component.md](03-component.md): Level 3, Site Scripts
- [04-code.md](04-code.md): Level 4, data shapes
- [05-deployment.md](05-deployment.md): supplementary deployment view

**Evidence:** `index.html`, `js/main.js`, `js/core/store.js`, `tools/check-paths.sh`,
`tools/gen-markup.mjs`, `tools/sync-shell.mjs`, `README.md`

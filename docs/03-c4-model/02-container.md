# C4 Level 2: Container view, ZENJI Storefront

This diagram zooms into the storefront. It shows the four containers that make up the system,
the hosting platform and the external links. It is for technical readers.

```mermaid
flowchart TB
    shopper(["<b>Shopper</b><br/>[Person]"])
    maint(["<b>Maintainer</b><br/>[Person]"])
    subgraph boundary ["ZENJI Storefront [Software System]"]
        pages["<b>Web Pages</b><br/>[Container: HTML5, CSS]<br/>Static content, navigation markup, dialogs, stylesheets"]
        scripts["<b>Site Scripts</b><br/>[Container: JavaScript ES modules]<br/>Catalogue display, bag and wishlist, motion and effects"]
        store[("<b>Browser Storage</b><br/>[Data store: localStorage, sessionStorage]<br/>Bag, wishlist, motion choice, first-visit marker")]
        tools["<b>Authoring Tools</b><br/>[Container: Node.js and shell scripts]<br/>Generates product markup, copies the page shell, checks paths"]
    end
    pagesHost["<b>GitHub Pages</b><br/>[External System: static hosting]"]
    social["<b>Social Networks</b><br/>[External System]"]

    shopper -->|"Opens pages using<br/>[HTTPS]"| pages
    pages -->|"Loads the one module script<br/>[ES module, same origin]"| scripts
    scripts -->|"Reads and writes state using<br/>[localStorage JSON, try/catch]"| store
    store -->|"Notifies other tabs using<br/>[storage event]"| scripts
    maint -->|"Runs by hand, writes into<br/>[Node.js]"| tools
    tools -->|"Rewrites product markup and page shell in<br/>[file write]"| pages
    maint -->|"Publishes the repository through<br/>[git]"| pagesHost
    pagesHost -->|"Serves the files to the shopper using<br/>[HTTPS]"| shopper
    shopper -.->|"Follows footer links using<br/>[HTTPS, new tab]"| social

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class shopper,maint c4person
    class pages,scripts,tools c4container
    class store c4container
    class pagesHost,social c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Web Pages | Container | HTML5, CSS (six files in `css/`) | Five pages (`index.html`, `collection.html`, `lookbook.html`, `story.html`, `404.html`) with the markup of nav, footer and dialogs |
| Site Scripts | Container | ES modules, no build, no npm packages | Starts every subsystem from `js/main.js`, renders the interactive parts, keeps the bag and wishlist |
| Browser Storage | Data store | `localStorage` and `sessionStorage`, prefix `zenji.v1.` | Keeps the bag, wishlist and motion choice across visits, and the first-visit marker for the session |
| Authoring Tools | Container | Node.js ES modules (`tools/*.mjs`) and a Bash script (`tools/check-paths.sh`) | Run by the maintainer only; the site never runs them |
| GitHub Pages | External system | GitHub Pages | Hosts the repository files |
| Social Networks | External system | Third-party websites | Destination of the footer links |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Shopper | Web Pages | Opens a page | HTTPS |
| Web Pages | Site Scripts | Loads `js/main.js` as the only module script | ES module, relative path |
| Site Scripts | Browser Storage | Reads and writes the bag, wishlist and motion keys | `localStorage`, JSON |
| Browser Storage | Site Scripts | Tells other open tabs that a key changed | `storage` event (fires in other tabs only) |
| Maintainer | Authoring Tools | Runs the generator, the shell sync and the path gate | Node.js, Bash |
| Authoring Tools | Web Pages | Rewrites product markup between `<!--GRID:name-->` markers and copies the nav and footer | File write |
| Maintainer | GitHub Pages | Publishes the repository | git |
| GitHub Pages | Shopper | Serves the files | HTTPS |
| Shopper | Social Networks | Opens the footer links in a new tab | HTTPS |

## Notes

- Product data is not a container. It is a module inside Site Scripts
  ([Level 3](03-component.md)).
- The authoring tools write files only when the maintainer runs them. Their output is committed,
  so the pages work with JavaScript disabled.
- The site has no server-side container. Hosting is static.

**Evidence:** `index.html`, `collection.html`, `lookbook.html`, `story.html`, `404.html`,
`js/main.js`, `js/core/store.js`, `tools/gen-markup.mjs`, `tools/sync-shell.mjs`,
`tools/check-paths.sh`, `README.md`

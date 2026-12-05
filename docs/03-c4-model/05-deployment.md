# C4 Deployment view, ZENJI Storefront

This supplementary diagram shows where the containers run. The only deployment evidence in the
repository is `.nojekyll`, the README's "Run it" section and the live URL. The GitHub Pages
settings (branch and folder) are not in the repository and are not shown.

```mermaid
flowchart TB
    subgraph maintMachine ["Maintainer machine [Deployment node: developer laptop]"]
        toolsI["<b>Authoring Tools</b><br/>[Container: Node.js and shell scripts]"]
        localI["<b>Local preview server</b><br/>[Container: python3 -m http.server 8000]<br/>Serves the repository for manual checks"]
    end
    subgraph pagesNode ["GitHub Pages [Deployment node: static hosting]"]
        pagesI["<b>Web Pages and Site Scripts</b><br/>[Container: static files from the repository]<br/>Served at the project path /zenji_shop/"]
    end
    subgraph visitorNode ["Visitor browser [Deployment node: web browser]"]
        scriptsI["<b>Site Scripts</b><br/>[Container: ES modules run by the browser]"]
        storeI[("<b>Browser Storage</b><br/>[Data store: localStorage]")]
    end

    toolsI -->|"Writes markup into the files it generates<br/>[file write]"| localI
    maintMachine -->|"Publishes the repository files<br/>[git]"| pagesNode
    pagesI -->|"Delivers HTML, CSS, JavaScript and images<br/>[HTTPS]"| scriptsI
    scriptsI -->|"Stores bag, wishlist and motion choice<br/>[localStorage]"| storeI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class toolsI,localI,pagesI,scriptsI,storeI c4container
    style maintMachine fill:none,stroke:#444444
    style pagesNode fill:none,stroke:#444444
    style visitorNode fill:none,stroke:#444444
```

## Environments visible in the repository

| Environment | How it is reached | Evidence |
|-------------|-------------------|----------|
| Local | `python3 -m http.server 8000`, then `http://localhost:8000/` | `README.md` "Run it" |
| Production | `https://alphaman-0.github.io/zenji_shop/` | `README.md` |

No staging environment, preview deployment or build machine is visible. The Authoring Tools
run on the maintainer's machine only.

## Notes

- The published files are the repository files. There is no build output.
- The local server is needed because ES modules do not load from `file://`.
- If the Pages settings change (branch, folder, custom domain), this diagram changes too. The
  project-page URL is also written into `404.html`, `sitemap.xml` and `robots.txt`
  ([ADR-0003](../04-adr/0003-github-pages-project-page-relative-paths.md)).

**Evidence:** `README.md`, `.nojekyll`, `404.html`, `sitemap.xml`, `robots.txt`, `index.html`

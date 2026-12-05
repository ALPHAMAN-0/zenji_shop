# 7. Deployment view

## Build

There is no build. The files in the repository are the deployed site. The authoring
tools in `tools/` are run by hand and their output is committed. The site never runs them.

## Run locally

From the `README.md` "Run it" section:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

Serve the parent folder and visit the zenji_shop path below it to reproduce the GitHub Pages subpath.
Opening the files directly with the file:// scheme does not work, because ES modules are blocked there.

## Hosting

```mermaid
flowchart LR
    Repo["Git repository ALPHAMAN-0 zenji_shop"]
    Pages["GitHub Pages project site"]
    Browser["Visitor browser"]

    Repo -->|"publish files from the repository"| Pages
    Browser -->|"https GET"| Pages
    Pages -->|"HTML CSS JS image font"| Browser
```

- Live URL: https://alphaman-0.github.io/zenji_shop/ (`README.md`).
- `.nojekyll` is committed at the repository root. Without it, Jekyll drops underscore-prefixed files and changes inline scripts (`tools/check-paths.sh`, gate 6).
- `404.html` uses absolute paths that start with the zenji_shop project name, because Pages renders it at any requested URL.
- Hosting settings (branch, folder) are not in the repository. They are not visible from the files (TODO: verify in the repository settings).

## Configuration

- The site reads no environment variables and has no configuration file. All settings are hard-coded in the source (inferred from the files read).
- Browser settings are stored in `localStorage` under the prefix zenji.v1. (bag, wishlist and motion preference). See [section 8](08-crosscutting-concepts.md).

## Pre-push checks

`tools/check-paths.sh` is the documented pre-push gate. It has eleven gates that check
absolute paths, CSS url() paths, `<base>` tags, local URLs, module specifiers, `.nojekyll`,
asset case, timing literals, storage prefix drift, font preloads and CSS parsing.
The README says to run it before every push. No CI workflow runs it.

## Infrastructure not present

No Dockerfile, no compose file, no CI workflow, no `package.json`, and no `.github/` folder.

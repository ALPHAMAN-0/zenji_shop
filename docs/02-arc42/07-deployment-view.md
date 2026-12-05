# 7. Deployment view

The site is deployed as the repository's files. The deployment diagram is in the
[C4 deployment page](../03-c4-model/05-deployment.md).

## Build

There is no build. The files in the repository are the deployed site. The authoring tools in
`tools/` are run by hand, and their output is committed. The site never runs them.

## Run locally

From the `README.md` "Run it" section:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

Serve the parent folder and visit the `zenji_shop` path below it to reproduce the GitHub Pages
subpath (`README.md`). Opening the files directly with the `file://` scheme does not work, because
ES modules are blocked there.

## Hosting

- Live URL: https://alphaman-0.github.io/zenji_shop/ (`README.md`).
- The repository is published as a GitHub Pages project site. The branch and folder that Pages
  publishes are not in the repository and cannot be seen from the files (inferred).
- `.nojekyll` is committed at the repository root. Without it, Jekyll drops underscore-prefixed
  files and changes inline scripts (`tools/check-paths.sh`, gate 6).
- `404.html` uses absolute paths that start with the project name, because Pages renders it at any
  requested URL (`README.md`).

## Environments

| Environment | How it is reached | Evidence |
|-------------|-------------------|----------|
| Local | `python3 -m http.server 8000` | `README.md` |
| Production | GitHub Pages project site, live URL above | `README.md` |

No preview deployment or staging environment is visible in the repository.

## Configuration

- The site reads no environment variables and has no configuration file. Settings are hard-coded in
  the source (inferred from the files read).
- Browser settings are stored in `localStorage` under the prefix `zenji.v1.` (bag, wishlist and
  motion preference). See [section 8](08-crosscutting-concepts.md#persistence).

Not applicable: the site reads no environment variables, so there is no variable table.

## Pre-push checks

`tools/check-paths.sh` is the documented pre-push gate. It has eleven gates that check absolute
paths, CSS `url()` paths, `<base>` tags, local URLs, module specifiers, `.nojekyll`, asset case,
timing literals, storage prefix drift, font preloads and CSS parsing. The README says to run it
before every push. No CI workflow runs it.

## Infrastructure not present

No Dockerfile, no compose file, no CI workflow, no `package.json` and no `.github/` folder exist in
the repository.

**Evidence:** `README.md`, `.nojekyll`, `404.html`, `tools/check-paths.sh`, `robots.txt`,
`sitemap.xml`

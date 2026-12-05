# ZENJI storefront: documentation

ZENJI is a static streetwear storefront demo: ten products, a bag and a wishlist kept in the
browser, and no checkout. It is hand-written HTML, CSS and ES modules, served by GitHub Pages with
no build step and no backend.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

- [README](../README.md): the project's own readme. Run it locally, and the notes for editors.
- [ARCHITECTURE.md](../ARCHITECTURE.md): an older architecture note. Its stack section describes an
  intended stack that the code does not use. Treat it as out of date (see R-03 in
  [arc42 §11](02-arc42/11-risks-and-technical-debt.md)).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `07aaa1d` | Whole repository. Migrated from the 2026-12-05 layout to the five pillars. |

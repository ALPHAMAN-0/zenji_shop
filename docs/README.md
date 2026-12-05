# zenji_shop documentation

ZENJI is a static streetwear storefront (demo, no checkout). The docs below describe
the architecture, the decisions behind it, and which requirements the code covers.

Last reviewed: 2026-12-05 (reconstructed from the code, see the backfill notes in each ADR).

## What is where

| Folder | Holds |
|--------|-------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, twelve sections, one file each |
| [adr/](adr/README.md) | Architecture Decision Records (ADRs): why the system is built the way it is |
| [requirements/](requirements/traceability-matrix.md) | Requirements traceability matrix: requirement, design, code, tests, status |

Start with the [arc42 introduction](architecture/01-introduction-and-goals.md) for the
product view, or the [building block view](architecture/05-building-block-view.md) for
the code layout.

## Docs as code

These rules apply to every change in this repository.

- Docs live in the repository, next to the code. They are Markdown files with Mermaid diagrams.
- A change to behaviour, structure or configuration updates the matching docs in the same
  pull request as the code.
- A new architectural decision gets a new ADR in [adr/](adr/README.md). Never rewrite an
  accepted ADR. To change a decision, write a new ADR that supersedes the old one and mark
  the old one as superseded.
- Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
- Start a new ADR from [adr/template.md](adr/template.md).

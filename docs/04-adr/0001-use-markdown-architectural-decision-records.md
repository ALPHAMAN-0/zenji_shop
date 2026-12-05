---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down. Some are stated in the README,
and others appear only in code comments, so the reasons behind the current design are hard to
recover. A later change could reverse one of them without anyone noticing its cause. How should
decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Records must live in the repository and change with the code.
* A record must show the options and the trade-offs, not only the result.
* The format must be plain Markdown that renders on GitHub.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed with the code, and has a known structure that records options and
trade-offs, not only the result.

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`.
The number and the decision are kept; only the format changed.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the site is built the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change that alters the architecture comes with a new ADR in the same commit (or pull request)
as the code change. The [ADR index](README.md) lists every record. Reviewers check this with the
checklist in the [Docs as Code guide](../01-docs-as-code/README.md).

## Pros and Cons of the Options

### MADR in `docs/04-adr/`

* Good, because it has explicit options, drivers and consequences.
* Good, because the template is the same for every record.
* Neutral, because the front matter adds a few lines to each file.

### Nygard-style ADRs

* Good, because the format is short (inferred).
* Bad, because it has no fixed place for the options that were considered (inferred from the
  earlier record in this folder).

### A wiki page outside the repository

* Bad, because it can drift from the code and is not reviewed with the code change (inferred).

### No written records

* Bad, because the reasons for the design stay in people's heads (inferred).

## More Information

Decisions made before this record were backfilled from the code on 2026-12-05 and converted to
MADR on 2026-12-06. Evidence: `README.md`, `js/core/store.js`, `js/core/raf.js`,
`js/data/products.js`. Git history contains no earlier decision log, so the date stays 2026-12-05.
See the [ADR index](README.md). MADR: https://adr.github.io/madr/

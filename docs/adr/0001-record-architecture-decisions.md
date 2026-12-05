# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown; the date above is the date this record was written.

## Context
The site has several structural decisions that are visible only in the code and in
comments: no build step, relative paths, the product data module, and browser storage.
Some of them are stated in `README.md`, and others appear only in code comments. Without a
record, a later change could reverse one of them without anyone noticing its cause. The
repository has no existing decision log.

## Decision
We record architecture decisions as numbered ADRs in `docs/adr/`, in the Nygard format.
Each accepted ADR is kept unchanged. A changed decision is recorded by a new ADR that supersedes it.

## Alternatives Considered
### Alternative 1: Keep decisions in the README only
- **Pros**: Nothing extra to maintain.
- **Cons**: The README already mixes setup, style rules and decisions. Changes are hard to date.
- **Why not**: The README does not keep history, and it is the first file a new contributor edits.

### Alternative 2: Use a wiki outside the repository
- **Pros**: Easy to edit in a browser.
- **Cons**: Can drift from the code, and is not reviewed with the code change.
- **Why not**: (inferred) The project keeps its docs in the repository.

## Consequences
### Positive
- Decisions are reviewed in the same pull request as the code they describe.
- New contributors can read why the site is built this way.

### Negative
- Each significant change needs one more file.

### Risks
- ADRs can become stale if they are not updated when a decision is superseded.

# arc42 architecture documentation

This folder follows the [arc42](https://arc42.org) template, one file per section.
ZENJI is a hand-written static site: five HTML pages, six CSS files, and about forty
ES modules, served by GitHub Pages with no build step and no backend. The sections
below describe the product, the constraints, the building blocks, the runtime
behaviour, the deployment, and the cross-cutting concepts. They also list the decisions
(linked from section 9) and the known risks.

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Decisions are recorded in [../adr/README.md](../adr/README.md). Requirements are
traced in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).

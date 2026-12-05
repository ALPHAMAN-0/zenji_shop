# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality"]
    Q --> A["Reliability"]
    Q --> B["Motion and performance"]
    Q --> C["Accessibility"]
    Q --> D["Maintainability"]
    A --> A1["Content visible if a script fails"]
    A --> A2["Bad stored data does not break the page"]
    B --> B1["Reveal concurrency capped"]
    B --> B2["Single frame loop"]
    C --> C1["Reduced motion honoured"]
    C --> C2["Photosensitivity flash limited"]
    C --> C3["Filter results announced"]
    D --> D1["No build step to maintain"]
    D --> D2["Relative paths checked before push"]
```

## Quality scenarios

Each scenario lists the mechanism in the code. None of the timing or load figures below
were measured in this review.

| ID | Quality | Scenario | Mechanism | Source |
|----|---------|----------|-----------|--------|
| QS-01 | Reliability | A script throws during boot. The rest of the page still shows. | Each init is wrapped on its own, and the reveal runs after the preloader or the net. | `js/main.js` |
| QS-02 | Reliability | The bag value in storage is not an array. Boot continues with an empty bag. | Sanitise on load and on external change. | `js/core/bag.js` |
| QS-03 | Reliability | Storage is blocked. The site still lets a shopper add to the bag for the session. | Memory fallback in the store. | `js/core/store.js` |
| QS-04 | Performance | Many elements enter the viewport at once. At most six reveal at a time, and at most two full-bleed surfaces. | Queue with weights and a cap of six. | `js/core/reveal.js` |
| QS-05 | Performance | Scroll changes many effects in one frame. One loop reads all values, then writes once, and writes only when a value changed. | Single frame loop with a change guard. | `js/core/raf.js` |
| QS-06 | Accessibility | A visitor sets reduced motion in the footer switch. Reveals appear without animation. | Reveal adds the visible class directly when reduced motion is on. | `js/core/reveal.js`, `js/core/motion.js` |
| QS-07 | Accessibility | A shopper filters the collection. The new count is announced. | Live region announcement. | `js/components/filter.js` |
| QS-08 | Accessibility | Flash effects must stay rare. | Flash limited to two per page load and about three per second. | `js/effects/shuchusen.js` |
| QS-09 | Maintainability | A page is moved to a project subpath. Links still work. | Relative paths and a pre-push gate. | `tools/check-paths.sh`, `README.md` |
| QS-10 | Maintainability | A product's image filename changes case. The file would fail on the Linux host. | Exact-case gate and hand-authored filenames. | `tools/check-paths.sh`, `js/data/products.js` |

## Quality gaps

- No automated test checks QS-04, QS-05 or QS-06 in a browser. Only static gates exist.
- Frame rates and load times are not measured in the repository. The README gives a
  figure for mid-range Android (30fps with ten concurrent bleeds). It cannot be re-checked from the repository.

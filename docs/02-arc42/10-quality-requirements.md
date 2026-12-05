# 10. Quality requirements

This section ties the quality goals of [section 1](01-introduction-and-goals.md) to scenarios and
to the non-functional requirements in the [RTM](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart LR
    Q["Quality"]
    Q --> A["Reliability"]
    Q --> B["Performance efficiency"]
    Q --> C["Accessibility"]
    Q --> D["Maintainability"]
    A --> QS01["QS-01 content visible if a script fails"]
    A --> QS02["QS-02 bad stored data does not break the page"]
    A --> QS03["QS-03 blocked storage keeps the bag for the session"]
    B --> QS04["QS-04 reveal concurrency capped"]
    B --> QS05["QS-05 one frame loop with a change guard"]
    C --> QS06["QS-06 reduced motion honoured"]
    C --> QS07["QS-07 filter results announced"]
    C --> QS08["QS-08 photosensitivity flash limited"]
    D --> QS09["QS-09 relative paths checked before push"]
    D --> QS10["QS-10 image case checked before push"]
```

## Quality scenarios

Each scenario is written as source, stimulus and response, with the mechanism in the code. None of
the timing or load figures below were measured in the repository. The Measure column gives a value
only when the code or the README states one. Otherwise it says `Target not defined`.

| ID | Quality | Scenario | Measure | Related requirement | Source |
|----|---------|----------|---------|---------------------|--------|
| QS-01 | Reliability | A script throws during boot. The rest of the page still shows. | Each init in its own `try` block; net of 3000 ms | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `js/main.js` |
| QS-02 | Reliability | The bag value in storage is not an array. Boot continues with an empty bag. | Sanitise on load and on external change | NFR-10 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `js/core/bag.js` |
| QS-03 | Reliability | Storage is blocked. The shopper can still add to the bag for the session. | Memory fallback in the store; no measure | FR-07 ([RTM](../05-rtm/README.md#functional-requirements)) | `js/core/store.js` |
| QS-04 | Performance | Many elements enter the viewport at once. Reveals run in a queue. | Six concurrent reveals; full-bleed weight two; at most two full-bleed | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `js/core/reveal.js` |
| QS-05 | Performance | Scroll changes many effects in one frame. One loop reads all values, then writes, and writes only changed values. | One loop with a change guard. Footer canvas loop is a known exception (R-13) | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `js/core/raf.js`, `js/effects/inkbasin.js` |
| QS-06 | Accessibility | A visitor sets reduced motion in the footer switch. Reveals appear without animation. | Reveal adds the visible class at once when reduced motion is on; no measure | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `js/core/reveal.js`, `js/core/motion.js` |
| QS-07 | Accessibility | A shopper filters the collection. The new count is announced. | Live region text: "N of 10 products shown." | NFR-08 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `js/components/filter.js` |
| QS-08 | Accessibility | A flash effect fires during the visit. | Two flashes per page load, about three per second | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `js/effects/shuchusen.js` |
| QS-09 | Maintainability | A page is moved to a project subpath. Links still work. | Pre-push gate with eleven gates (README) | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `tools/check-paths.sh`, `README.md` |
| QS-10 | Maintainability | A product's image filename differs in case from the file. It would fail on the Linux host. | Exact-case gate; no measure | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `tools/check-paths.sh`, `js/data/products.js` |

## Quality gaps

- No automated test checks QS-04, QS-05 or QS-06 in a browser. Only static gates exist, and no
  test covers the behaviour of any scenario.
- Frame rates and load times are not measured in the repository. The `reveal.js` header gives a
  figure for mid-range Android (about 30 fps with ten concurrent bleeds). It cannot be re-checked
  from the repository (see NFR-09).
- QS-05 is not met in full: the footer canvas has its own frame loop (R-13).

**Evidence:** `js/main.js`, `js/core/bag.js`, `js/core/store.js`, `js/core/reveal.js`,
`js/core/raf.js`, `js/core/motion.js`, `js/components/filter.js`, `js/effects/shuchusen.js`,
`js/effects/inkbasin.js`, `tools/check-paths.sh`, `README.md`

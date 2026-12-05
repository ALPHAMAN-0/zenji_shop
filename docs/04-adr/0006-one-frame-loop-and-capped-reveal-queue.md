---
status: accepted
date: 2026-09-04
decision-makers: project maintainers
---

# One frame loop and a capped reveal queue for motion

## Context and Problem Statement

The site animates many elements: a mask "bleed" reveals each block as it enters the viewport,
and scroll moves the parallax panels, the flood and the hero. Animating a mask is a repaint, not
a compositor-only change. The `reveal.js` header states that ten bleeds at once drop a mid-range
Android phone to about 30 fps. How should the scheduling of these effects be controlled so that the page
stays smooth and the reads and writes of the layout do not fight each other?

## Decision Drivers

* Reveal animations must stay under a hard concurrency limit on mid-range phones.
* Layout reads and style writes must not interleave in one frame.
* Idle scrolling must cause no style writes.
* Reduced motion must be honoured by every effect.

## Considered Options

* One shared frame loop (`js/core/raf.js`) and one reveal queue with a cap (`js/core/reveal.js`)
* A separate `requestAnimationFrame` loop or observer in each effect, starting animations directly (inferred)
* Only CSS animations and CSS scroll-driven effects, with no JavaScript scheduling (inferred)

## Decision Outcome

Chosen option: "One shared frame loop and one reveal queue with a cap", because the cap and the
batched reads and writes are enforced in code, and a shared loop gives one place to check them.

Scroll-driven effects register a task with `add` in `js/core/raf.js`. The loop runs all reads
first, then all writes, and calls a write only when its value has changed. The reveal queue
starts at most six reveal animations at once, and at most two full-bleed surfaces. Reduced motion
adds the visible class at once and skips the queue.

Known deviation: the footer ink canvas (`js/effects/inkbasin.js`) runs its own frame loop while it
is on screen. This does not follow the rule in the README. It is recorded as R-13 in
[arc42 section 11](../02-arc42/11-risks-and-technical-debt.md).

### Consequences

* Good, because the concurrency cap is a mechanism, not a convention for reviewers.
* Good, because idle scrolling produces no style writes, and reads are not interleaved with writes.
* Good, because reduced motion is applied in one place per effect.
* Bad, because a second loop, such as the footer canvas, can run in parallel and break the
  one-loop model.
* Bad, because no automated test checks the cap or the frame timing in a browser.

### Confirmation

The header of `js/core/raf.js` states the three rules (batched reads, no layout reads in a frame,
change guard). `js/core/reveal.js` defines the cap (`CAP = 6`) and the weight of a full-bleed
element. A search of `js/` finds `requestAnimationFrame` in `raf.js`, in `inkbasin.js`, and in
one-shot calls in `dom.js`, `quickview.js` and `hero.js`. The inkbasin loop is the known
exception. No automated test covers this decision.

## Pros and Cons of the Options

### One shared frame loop and a capped reveal queue

* Good, because the limits are enforced in code.
* Bad, because the shared loop must be kept free of other loops, which is not enforced.

### A loop or observer in each effect

* Good, because each effect is self-contained (inferred).
* Bad, because reads and writes from several effects can interleave in one frame, and no single
  cap can be applied (inferred).

### CSS only, with no JavaScript scheduling

* Good, because the browser schedules the work (inferred).
* Bad, because the cap on simultaneous reveals and the reduced-motion decision would be harder to
  express in CSS alone (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`js/core/raf.js`, `js/core/reveal.js`, `js/effects/inkbasin.js`, `js/effects/hero.js`,
`js/core/motion.js`, `README.md` ("One requestAnimationFrame loop only"). The date is the first
commit that added `raf.js` and `reveal.js` (`b0cb209`, 2026-09-04). The 30 fps figure in the `reveal.js`
header is not measured in the repository and cannot be repeated from it. The original reasoning was not recorded; points marked
(inferred) are reconstructed. Revisit this ADR if a second frame loop is added on purpose.

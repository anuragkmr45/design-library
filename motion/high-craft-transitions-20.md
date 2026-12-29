# 20 high-craft transitions, and the detail that sells each

Source: reel Dg0WMxQxsHx, 4,100 likes, sampled 2026-12-12. The caption credits the inspiration to Jakub Antalik ("IB: Jakub Antalik") and asks "Which one are you adding to your site first?". The list of 20 names is the reel's own, read off its list card. The mechanics, timings and implementation notes are Builder extension unless marked as an on-screen note.

## The list (his names)

1. 3D tilt
2. Number pop-in
3. Text state swaps
4. Confetti burst
5. Gooey plus reveal
6. Icon swap
7. Success check
8. Avatar group hover
9. Card stack hover
10. Error state shake
11. Input clear with dissolve
12. Skeleton loader and reveal
13. Text reveal
14. Shimmer text
15. Organic shimmer
16. Dropdown menu morph
17. Toast open/close
18. Like button (approximate: the same row reads "Back button" earlier in the reel, so the label is animating or re-cropped)
19. Learn more hover
20. Checkbox (the reel's own crop cuts the rest of the label)

## The on-screen notes, which are the actual craft

He put one annotation on each demo. These are the parts that make the transition read as expensive rather than generic.

- Number pop-in: "Notice the staggered digits". Each digit lands on its own, about 30-40ms apart, overshoots to about 1.06 then settles. All digits landing together looks like a counter, not a change.
- Confetti burst: "Notice it landing on the button". Particles leave from the button's own centre and fall back onto it. Burst is 600-800ms, local to the control, never a full-screen explosion.
- Success check: "Notice the heavy blur". The tick draws while a blur of about 6px fades to 0, which hides the path joints. Without the blur the draw looks like a stroke animating.
- Error state shake: "Notice the smaller last shake". Three shakes, each roughly 60% of the previous amplitude, then stop. Constant-amplitude shaking reads as a broken component.
- Input clear with dissolve: "Notice the blurred cross-fade". The old value blurs out while the placeholder fades in, in place. No slide, no wipe.
- Organic shimmer: "Notice the edge glow". The glow travels the element's edge instead of a diagonal gradient sweeping the whole surface, which is what makes it look like light rather than a loading sheen.
- Toast open/close: "Notice it leaves faster than it arrives". Enter around 240ms, exit around 160ms.
- Learn more hover: "Notice the arrow opening up". The chevron rotates slightly and the gap between label and arrow widens about 4px. The label does not move; only the arrow does.

## Mechanics per item (Builder extension)

| # | Item | Trigger | Timing / implementation |
|---|---|---|---|
| 1 | 3D tilt | pointer move on a card | rotateX/Y up to 6-8deg, perspective 900-1200px, spring back 400ms; cap so text stays legible |
| 2 | Number pop-in | value change | per-digit 30-40ms stagger, scale 0.9 to 1.06 to 1, 220ms each, tabular figures so width does not jump |
| 3 | Text state swaps | copy change (e.g. "Add to cart" to "Added") | cross-fade plus 4px y-shift, 180-220ms, container width animates only if it must |
| 4 | Confetti burst | success of a small action | 12-20 particles, 1-2 colours from the accent, gravity, 600-800ms, transform-only, respect reduced motion |
| 5 | Gooey plus reveal | expanding an inline action | a plus rotates 45deg into a close while two panels split with a blur-merge at the seam; 260-320ms |
| 6 | Icon swap | hover or state change | old icon fades and scales to 0.9, new icon scales from 1.05 with a 4px blur clear, 160ms, no cross-rotation |
| 7 | Success check | form or payment success | circle draws 260ms, tick draws 200ms starting at 120ms, heavy blur clears over the draw |
| 8 | Avatar group hover | pointer over a social-proof stack | avatars fan out 6-10px with 20ms stagger, z-order raises the hovered one, name chip fades in |
| 9 | Card stack hover | pointer over stacked cards | the hovered card lifts 8-12px and rotates 0deg while the ones behind tilt 2-3deg away, 220ms |
| 10 | Error state shake | validation failure | 3 oscillations, amplitude 6px, 4px, 2.5px, 320ms total, once only per error |
| 11 | Input clear with dissolve | clearing a field | old text blurs out 200ms, placeholder fades in 160ms with 40ms delay |
| 12 | Skeleton loader and reveal | content load | skeleton pulse 1.4-1.6s ease-in-out; on arrival, real content fades in 200ms while skeleton fades 120ms, same box size |
| 13 | Text reveal | scroll into view or on mount | line-by-line mask wipe, 500-600ms, 60-80ms stagger, translateY 100% inside an overflow-hidden line box |
| 14 | Shimmer text | headline accent | background-clip: text with a moving highlight, 2.4-3s loop, low contrast; use on one phrase, never a paragraph |
| 15 | Organic shimmer | border or edge of a card | conic-gradient masked to the border, rotating 3-4s, blur 6-10px; feels like light, not a loading state |
| 16 | Dropdown menu morph | open a menu | the trigger's border radius and size morph into the panel, 200-260ms, content fades 100ms after the morph starts |
| 17 | Toast open/close | any async result | enter 240ms (slide 8px plus fade), exit 160ms, stack max 3, auto-dismiss 4-5s, pause on hover |
| 18 | Like button | toggle | fill scales 0.85 to 1.15 to 1 with 6 particles, 300ms; unlike is a plain fade, no particles |
| 19 | Learn more hover | pointer over a text link with an arrow | arrow translates 4px and rotates -8deg, label static, 180ms |
| 20 | Checkbox | check | box border morphs to fill, tick draws 160ms with a 1.06 overshoot on the box |

## Which are already in the library

Items 2, 6, 7 and 17 overlap the press, exit and icon rules in `motion/ui-motion-recipes-20.md` and `motion/timing-and-easing.md`. The new value here is the per-item note above: the stagger, the local burst, the blur that hides the draw, the shrinking amplitude.

## When to use which

- Booking or checkout: 7, 10, 12, 17. These carry trust.
- Shop or product page: 1, 8, 9, 19.
- Editorial or portfolio: 3, 13, 14, 16.
- Delight only, once per page: 4, 5, 15, 18, 20.
- Cap the delight group at two per page and keep it off the submit path. Everything else is fair game at 160-260ms.

## Checks

- Every one of these must survive `prefers-reduced-motion`: keep the state change, drop the motion.
- If the transition takes longer than the action it confirms, it is too slow. A save is 200ms, not 600ms.
- Transform and opacity only. A transition that animates layout is a jank generator.


## The ten-item version, with the demos (reel Dhga_iNRW4_)

Source: reel `Dhga_iNRW4_`, posted 28 Dec 2026, 43s, title card "10 High Craft Transitions AI Won't Do Unless You Ask (in under 45 seconds)". Caption: "Hopefully this was helpful!" He credits @theecommguy, @joshpuckett, Marijana Pavlinić, Jakub Antalik and Emil Kowalski. Tags: #transitiondesign #microanimations #motiondetails #interactiveui #craftedui. Engagement **as rendered: 2,188 likes / 9 comments / 32 reposts / 1,114 shares**. The page's og:description said 1,770 likes / 7 comments; the rendered column is what is logged, as always.

This is a shorter, demo-heavy second pass over the same territory as the 20 above. Four of the ten are already covered here (icon swap, counter, edge glow, checkbox). The value is the six that are not, and the demos, which show the motion rather than only naming it.

### His ten names (read off the list card at 39s)

1. Edge glow
2. Arc path
3. Squash and stretch
4. Text morph
5. Stagger
6. Genie effect
7. Icon swap
8. Counter
9. Input to search bar
10. Ring to checkbox

Items 7 to 10 were only legible in the final list frame; earlier in the reel the right-hand column was still blank, so the list builds as he talks.

### What the demos showed

Read at 2x across the 43s. Eight demos were identifiable; the reel runs about one every four seconds, so some share a frame. Three captions name their item outright, and those are marked.

- A dark phone-shaped loading card with an orange glow tracing the **device silhouette** (not a rounded-rect border), a percentage ring at 31%, and two completed steps underneath ("warming things up", "Aligning your social graph"). Caption: "just like Siri". This is the edge glow, and its point is that the glow has a job: it tracks progress.
- A beige textured card holding a switch that is mid-travel. Caption: **"Squash and stretch"**.
- A "Sign in" pill on a blue speckled field, with a pointer. Caption: "just slide over".
- A two-page notebook spreading apart. Caption: "and get sucked".
- Four white circular icon buttons orbiting a red X in a 2x2 arrangement. Caption: "one after another".
- A dark green card with a white X. Caption: **"Icon swap"**.
- A "Daily reading goal / 20 minutes" card with a slider under it. Caption: "as they move".
- A blue disc on a pale speckled card, then the same disc holding a white tick. Captions: **"Ring to checkbox"**, then "its own checkmark".

### Where each of the ten lands

| # | Item | In this library already | What is new here |
| --- | --- | --- | --- |
| 1 | Edge glow | Organic shimmer, #15 above | The glow follows the silhouette of the object, and it is tied to a progress value instead of looping for decoration |
| 2 | Arc path | no | An element travels a curve, not a straight line, when it changes role |
| 3 | Squash and stretch | no | Volume-preserving scale on the axis of travel; this is what gives a control mass |
| 4 | Text morph | Text state swaps, #3 above | The label's own box changes shape instead of cross-fading |
| 5 | Stagger | Text reveal, #13 above | Order by distance from the trigger, not by DOM order |
| 6 | Genie effect | no | The element is visibly sucked into its destination, with a trapezoid mask |
| 7 | Icon swap | #6 above | Repeated unchanged: no cross-rotation |
| 8 | Counter | Number pop-in, #2 above | Bound to a slider's position rather than to a load |
| 9 | Input to search bar | no | A field widens into a search bar and the icon slides to the leading edge |
| 10 | Ring to checkbox | Checkbox, #20 above | One continuous stroke unwinding from a full ring into the tick |

### The six new mechanics (Builder extension)

- **Arc path.** Two ways, both cheap: split the two axes so x is linear and y is eased (a parabola appears for free), or animate `offset-path` along a short SVG arc with `offset-distance`. Use it when a control changes role, a pill becoming a field or a button becoming a bar. 260 to 400ms, and do not put a bounce on the path itself; the curve is the interest.
- **Squash and stretch.** Compress on the axis of travel before the move and stretch along it during: scale 0.92/1.06 at the start, 1.06/0.94 mid, 1 at rest, 180 to 240ms. Keep volume constant, so `scaleX * scaleY` stays near 1. This is the whole difference between a switch that looks like a graphic sliding and one that looks like it has weight. Reduce-motion fallback: a plain 120ms translate.
- **Text morph.** Animate the label's own box (a `max-width`, or a clip on the container) rather than fading one string out and another in, and keep the baseline fixed. 200 to 260ms. Where the string length changes a lot, morph the box and cross-fade only the words that differ.
- **Genie effect.** Mask the source with a trapezoid that narrows toward the destination while the content scales down inside it, 320 to 420ms, and pop the destination 1.0 to 1.08 on arrival. Use for a close or minimise where the thing should visibly go somewhere rather than just vanish. This is the one on the list that costs real work; the honest CSS route is `clip-path: polygon()` with four animated points.
- **Input to search bar.** A field widens into a search bar while the magnifier slides from inside the field to the leading edge; 240 to 320ms. Shrink the placeholder rather than fading it, so the field never looks empty mid-morph.
- **Ring to checkbox.** The progress ring's stroke unwinds from a full circle into the tick's path in one continuous stroke, 260 to 320ms, and the disc fills on the same beat. Use at the end of any multi-step form: the user already watched the ring, so the tick is the same object changing job instead of a new element arriving.

### What to take

The list is a menu, but the transferable rule is in the demos, not the names: every one of them is a **single element changing job in place**. The pill becomes a field, the ring becomes a tick, the disc becomes a check, the page becomes a suck. That is why they read as craft and a cross-fade of two elements reads as a slideshow. When a state changes in one of our concepts, ask what the same object would look like doing the new job, and animate that.

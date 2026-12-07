---
name: svg-morph-loop
description: Build a looping SVG morph where one focal shape keeps turning into the next character or object (for example snowball → snowman → tree → star → gift → hat), each scene with its own motion and details, so the eye never leaves the element. Use for morphing loaders, themed animated placeholders, or "this shape turns into that shape" sequences (path morphing, shape tweening). A crossfade between unrelated images, a one-off state transition, or a spinner is a different task.
---

# SVG Morph Loop

Names to use with designers and other agents: a **morph** (one shape smoothly turns into another) running as a **loop**, keeping **spatial consistency** (the element keeps its identity while it changes). In SVG the technique is **path morphing** or **shape tweening**.

## Decide the sequence

- Keep one focal path on screen the whole time. The morph is the transition; never fade the focal shape out.
- Order scenes so neighbouring silhouettes are related (round → two rounds → tall → pointy → boxy → cone → round). Big jumps read as glitches.
- End on a shape that morphs cleanly into the first scene, so the loop has no seam.
- Give each scene one motion (bounce, sway, spin, hop, wobble) and a few details (eyes, ribbon, ornaments, sparkles) that appear only while it holds.
- Pick the most recognizable scene as the still frame for reduced motion.

## Build it

1. Draw every shape as a closed polygon outline (dense vertices for curves) in one viewBox.
2. Resample each outline to the same number of points (about 48) at equal arc-length steps, starting at the point nearest the top center and going clockwise. Mismatched counts, starts or directions make the shape tear, twist or flip.
3. Animate the focal path's `d` with SMIL `<animate attributeName="d">`. CSS `d: path()` animation does not work in Safari; SMIL does, and it also runs from server-rendered markup before any JavaScript.
4. Drive everything from one timeline: same `dur`, `repeatCount="indefinite"`, `keyTimes`, `calcMode="spline"` and `keySplines` on every animation. Each scene is a short eased morph followed by a linear hold.
5. Apply scene motion with `animateTransform` (translate, plus a nested rotate around the scene's pivot) whose values sample each scene's motion during its hold and stay at identity during morphs.
6. Fade each scene's details in after its morph and out before the next one, on the same timeline.
7. Animate `fill` with literal colors; SMIL cannot interpolate `var()`. Copy the design tokens' values.
8. Respect reduced motion in script: `svg.pauseAnimations()` then `svg.setCurrentTime(stillFrame)`. CSS cannot stop SMIL.
9. Hide the SVG from assistive technology and give its container `role="status"` with a "Loading…" label.

Read [implementation notes](references/implementation.md) for the timeline and resampling code, compound outlines, and size limits.

## Verify

- Pause the SVG and capture each scene at mid-morph and mid-hold with `setCurrentTime`. Wait a few hundred milliseconds before each capture; faster captures can show the previous frame.
- Check the shapes at the real rendered size, in dark mode, and with reduced motion on.
- Confirm `keySplines` has exactly one entry fewer than `values` on every animation; otherwise the browser ignores it.
- For review, export the captured frames as a GIF or contact sheet instead of describing the motion.

Provenance and adaptation notes are in [sources](references/sources.md).

---
name: character-state-morph
description: Design and review transitions for an animated character or indicator that switches between states (idle, thinking, listening, working, done, alert, sleeping, celebrating) by reshaping the same few parts, so every change reads as one continuous transformation instead of a fade or a jump. Use for agent avatars, assistant mascots, status orbs and voice indicators whose eyes, dots, bars or checkmark morph into each other. A looping decorative morph, a page transition, or a simple spinner is a different task.
---

# Character State Morph

Names to use with designers and other agents: a **morph** between states, keeping **spatial consistency** (the same parts stay on screen and visibly travel). The result to aim for: whatever state it leaves and whatever state it enters, the viewer sees the same few pieces calculate their way to a new place and shape, in one fluid gesture, and never sees anything blink out, pop in, restart, or wait.

## The model

- **The body never changes.** Only the features morph. The silhouette is the character's identity; if it changes, the character becomes a generic loader.
- **Always the same parts.** Pick a fixed small set (for a face: two eyes and a mouth). Every state is a different arrangement of those same parts: three dots, three bars, a triangle of spheres, a checkmark made of two strokes and an elbow.
- **Never fade a part.** A part that is not needed merges into another part (the mouth becomes the elbow of the checkmark) or shrinks into a sphere that joins the group. Opacity is for particles and accessories, not for the parts.
- **Parts are rounded capsules**, described by center, length, thickness, angle and an optional one-sided bend (smile, dome). Recompute the corner radius from the current size every frame so ends stay perfectly round. Change a bar's length, never its scale: scaling squashes the round ends into ovals.

## How a transition flows

Between states whose parts are different kinds of shape (face → dots, bars → triangle, anything → checkmark), run three overlapping stages:

1. **Become spheres where they are.** Each part brakes whatever it was doing (a spin decelerates, a bob settles) and rounds into a sphere in place.
2. **Travel to the nearest free slot.** Assign parts to target slots by minimum total distance, so nothing crosses the character: from a face, the mouth already sits in the middle and takes the middle bar; the eyes take the sides. For formations that can rotate (a triangle), also choose the orientation that best fits where the parts are now. Spheres can change orientation invisibly, so do every rotation during this stage.
3. **Grow into the target shape** from the slot.

Overlap the stages heavily (the next one starts before the previous ends) so the eye reads one motion, not three steps.

- **Like to like, no spheres.** Between states that are both faces (idle, alert, sleeping, celebrating, waking), interpolate each part directly to its counterpart. Keep the parts upright: a face part must never visibly rotate on its way to another face.
- **Hub states.** When a state is one connected figure (a checkmark), the parts first merge into a single sphere at the joint, then the strokes extend outward from it. Leaving reverses it: retract into one sphere, then split into the parts the next state needs.
- **Interruptible.** Every transition starts from what is on screen right now, including mid-transition or mid-loop poses.
- **Skip brief states.** Do not enter a state that will last less than about 300 ms (a fast reply should not flash "thinking").

## Loops are part of the arrival

- A state's loop (bobbing dots, voice bars, a spinning triangle) **starts while the parts are still travelling**, with its amplitude fading in. Arriving, settling, pausing and then starting the loop is the most visible defect.
- A loop starts from the value the morph ends on, runs on one continuous clock and never restarts. Avoid keyframe loops that jump back to their first frame.
- Spins accelerate from rest and brake to rest. When a symmetric shape stops spinning, let it settle on its nearest symmetric angle.
- **Leaving a moving formation keeps its momentum.** If the parts are orbiting when the state changes, they keep turning the same way while braking and spiral into the slots that lie ahead of them, choosing the assignment that needs the least forward travel. A part must never stop and reverse to reach a slot that happened to be just behind it; that reversal depends on the moment of the switch and reads as a glitch. Match the start of the settle to the speed the parts already had.
- Use a smooth curve without overshoot when heading into a looping state; overshoot followed by a loop reads as a hiccup. Keep a small springy overshoot for states that settle (done, faces).

## Everything else also transitions

- **Accessories** (a sparkle, a badge, a bell) have a target per state: position, size, color, rotation speed and opacity. Ease toward the target continuously; never swap them. A sparkle can move up, grow, take the accent color and spin while the character works, then drift back and calm down.
- **Rotate around the true visual center.** If a drawing is not centered in its own box, the spin wobbles. Check every rotating element by measuring the center of its drawn bounds at several angles: it must not move.
- **Particles are emitters.** Entering a state starts emitting (z's, confetti); leaving stops new emissions while the ones already alive finish their path. Continuous effects (drool, a glow) retract or fade along their own motion; they never vanish at once.
- **Body gestures are impulses.** A hop, a pop or a stretch fires once and decays. A repeating gesture (celebration hops) finishes its current cycle when the state changes. An entrance accessory (an alert bell) scales in and out from its anchor.

## Timing that felt right

- Whole staged transition: about 0.5–0.7 s. Spheres 150–260 ms, travel 300–380 ms, growth about 260 ms, all overlapped.
- Face-to-face morphs: about 400 ms; falling asleep and waking slower and softer (600–650 ms, then a blink sequence when waking).
- With reduced motion, keep the state readable from the static pose: no travel bounce, no loops, no particles.

## Verify

- Render a filmstrip: capture frames at fixed timestamps (for example every 80–120 ms) for every pair of states you ship, and review the strips side by side. Do not judge from a single live viewing.
- Check each strip for: a part fading instead of transforming, a face part rotating, a part crossing to a far slot, a part reversing direction, a pause between arrival and loop, a squashed round end, an off-center spin, an accessory or particle disappearing at once.
- Switch states at many different moments of a loop (for example every 50 ms across one spin), not just once. Some defects, such as a reversal when leaving a spin, only appear at certain phases. Where you can, check the motion numerically: the angle of each orbiting part must never decrease while it settles.
- Check it at the smallest size it will ship (a tab bar icon) to confirm dots, bars and the checkmark still read.

Provenance is in [sources](references/sources.md).

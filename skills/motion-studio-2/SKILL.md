---
name: motion-studio-2
description: Animated scene, 2D/3D loop, cartoon, product ad, explainer, logo animation or launch film built with code in four passes: sketch, colour, light, final.
---

# Motion Studio 2 (four passes)

From the Awesome Muse Skills catalogue (see `muse-skills`). Pure code animation (Canvas/WebGL or Python), no AI video model.

## The four passes

1. **Sketch** — block the composition in flat grey shapes: where the subject sits, the camera move, the rhythm. No colour. Render 3 frames (start, middle, end) and check the silhouette reads.
2. **Colour** — commit the palette: one saturated accent, two supporting, one ground. Fill shapes with flat colours and real brand assets if any.
3. **Light** — add gradients, shadows, glow, depth fog and light direction. This is what stops the "flat template" look.
4. **Final** — micro-motion: overshoots, secondary motion, particles, texture, film grain, motion blur. Render the loop.

## Rules

- Never skip a pass: a finished look over a weak sketch stays weak.
- One idea per scene; change framing or state every 2 to 4 s.
- Everything is a pure function of `t` (seeded randomness only), so any frame can be re-rendered alone.
- Check the first and last frame loop cleanly for a loop.
- Deliver the MP4 plus the code so the user can change colours and text.

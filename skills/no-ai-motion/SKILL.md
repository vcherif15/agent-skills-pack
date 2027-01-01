---
name: no-ai-motion
description: Motion design video, promo, launch film, reel, kinetic type or animated poster built as an After Effects script project (ExtendScript), rendered in After Effects with the user's own plugins and templates.
---

# No-AI motion (After Effects scripted project)

Source: formistra motion-skills. Produces an After Effects project from code: no AI render, real AE layers and keyframes.

## When to use it

When the user has After Effects on their machine and wants a real editable AE project (not a flat MP4). For a pure code render without AE use saas-launch-director or motion-studio-2.

## Workflow

1. **Brief**: one sentence, duration, aspect (16:9, 9:16), brand colours and fonts, and what the viewer should think before and after.
2. **Board**: 6 to 12 frames sketched as a beat list (time, what is on screen, what moves).
3. **Assets**: collect real logos, screenshots and fonts first; store them next to the project in `assets/`.
4. **Script build**: a `.jsx` file that creates the composition, places layers, sets keyframes with eases, adds text and expressions. Keep every constant (colours, durations, margins) at the top.
5. **Run in AE** (`File > Scripts > Run Script File`) or via aerender; check a few frames before rendering the whole clip.
6. **Deliver** the project folder, the `.jsx`, and the rendered MP4.

## Rules

- Keyframes with real easing; no linear moves.
- One typography system, one palette, three depth planes.
- Text: 1 to 7 words per card; numbers only from real sources.
- Say that AE is required; the script cannot render without it.

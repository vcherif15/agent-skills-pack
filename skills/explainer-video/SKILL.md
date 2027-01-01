---
name: explainer-video
description: Replicate the visual styles of 100+ viral YouTube 3D & animation channels (Vox, Kurzgesagt, Fern, 3Blue1Brown, Johnny Harris, LEMMiNO, Branch Education, TED-Ed, Hoog, MetaBallStudios) in pure Three.js and Canvas code at $0 AI generation cost. 133 deterministic templates, 8 categories, 33 developer 3D launch styles, CLI demos and Shorts. Renders 1080p MP4 in 16:9 or 9:16 with neural TTS, captions, procedural Foley, -14 LUFS mastering and readcheck QA.
---

# Explainer Video Studio

Turn any topic into a 1080p H.264 MP4 drawn 100% in deterministic code (HTML5 + HiDPI Canvas + SVG + Three.js). Zero image/video generation bills.

## Setup (full engine needed)

```bash
npx skills add doorlessai/explainer-video          # skill only
git clone --depth 1 https://github.com/doorlessai/explainer-video ~/.cache/doorlessai/explainer-video
npm --prefix ~/.cache/doorlessai/explainer-video install
export EXPLAINER_ROOT=~/.cache/doorlessai/explainer-video
node "$EXPLAINER_ROOT/core/cli.mjs" --help
```

The root must contain `core/runtime/stage.js`, `styles/`, and `node_modules/three` + `node_modules/playwright-core`. Rendering uses a headless Chromium (played by playwright-core), ffmpeg and ffprobe. Any modern laptop works; GPU is not required.

## Workflow

1. **Style & aspect.** Browse `$EXPLAINER_ROOT/styles/INDEX.md` (or `references/style-catalog.md`), read `styles/<style-id>/STYLE.md` and inspect `styles/<style-id>/demo/index.html` as the visual quality bar. Pick 16:9 (1920x1080) or 9:16 (1080x1920); author with `st.isPortrait` and `st.safe`.
2. **Narration and shot plan.** See `references/retention-hooks.md` and `references/director-playbook.md`. Hook in the first 0-3.5 s (visual paradox, stark number, contrast; never a welcome slide). Change framing every 3.5-5 s. Generate the voice first: `python3 "$EXPLAINER_ROOT/core/audio/tts_align.py" --script-file narration.txt --lang fr --out-wav out/voice.wav --out-json out/captions.json --out-srt out/captions.srt` (free edge-tts, gives exact duration and word-aligned captions).
3. **Scene HTML.** `<project>/index.html` imports from `/core/runtime/stage.js`, `motion.js`, `physical-world.js`, `cinema.js`, `cinema-fx.js`, `primitives.js`, `sketch-fx.js`, `shaders.js`, `three-helpers.js`. Use lit physical 3D worlds instead of dark SaaS boxes; 4-6 camera acts with `resolveScene(t, SCENES)` and `drawCutTransition`; pure function of `t` (`createRng`, `noise2D`, never `Math.random`/`Date.now`); camera always breathing through `st.useCamera({ zoom, x, y, shake, t })`; all text through `st.drawText` so `readcheck` can verify bounds; sound events in `events: [{ t, sfx, gain }]` with the 14 built-in Foley cues (paper_flip, marker, whoosh, pop, click, keystroke, riser, sub_drop, chime, radar_ping, data_tick, glitch, shutter, stamp).
4. **Render and QA.** `node core/render/render-video.mjs` then `node core/render/readcheck.mjs` (checks text bounds and collisions in both aspects).
5. **Thumbnails (optional).** `references/thumbnails.md`: five grounded hooks, three layouts, SVG/JPG exports.

## Rules that matter

- No AI video model: everything is code so text and numbers stay exact.
- Never a slideshow: every beat has a continuous camera move and a state change.
- Real numbers and real labels only; a chart that lies kills the channel.
- Output: H.264 MP4, 1080p, 30 fps, audio at -14 LUFS.

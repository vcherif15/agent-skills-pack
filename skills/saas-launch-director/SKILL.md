---
name: saas-launch-director
description: Directs and renders SaaS launch and explainer films (15-60 s) that do not look machine-made. Eight measured templates, a code engine with real depth, camera, motion blur and footage in 3D, coded effects and bed, and gates that measure the result. Use for launch videos, product promos, explainers and UI demos.
---

# SaaS launch director

Upstream: https://github.com/vcherif15/saas-launch-director. Engine in `engine/mo.py` (Python, skia + numpy + ffmpeg; `pip install -r requirements.txt`, Linux also libEGL).

You decide what each picture proves and what causes the next. The engine moves it.

## Contract

1. Three gates, stop at each: 5 s teaser, full preview, pack. Only the user opens a gate. Notes are not approval.
2. Look at pictures. A passing check means unbroken, not good.
3. Real UI, logo, fonts, words only. No invented number, customer, review or price. Demo is labelled demo.
4. Same input, same frames: use `rnd(key)`, never `random`.
5. Say what was not tested.

## Order

1. **Sentence.** Before the viewer thinks X, after the viewer thinks Y. One true sentence; every scene moves it or goes.
2. **Start point.** Template, mix, or from scratch. Read ONE file in `references/templates/`. Always change at least the opening object, the palette and two transitions.
3. **Reference**, if given: tile it every 0.5 s, list cuts, entries, scale and tempo in `beats.md`. Take the system, never words, brand, footage or music.
4. **Thread.** One object that causes each change. Write it as a chain, then the scene table: picture, words, what moves first, what crosses the cut, sound.
5. **Pictures before motion.** `media.py find|get|cutout` (licence recorded), real screenshots. Type-only films fail.
6. **Voice or music first**, then time scenes to it. Voice: one take, ~145 words/min, digits spelled as said. `film.music = dict(mood=...)` is a coded bed, say so.
7. **Film as code** (see `examples/chatgpt63/film.py`), then `mo.py check`, `sheet`, `cuts`. Replace the weakest scene; two rounds.
8. **Teaser**: best scene plus one change, `mo.py render film.py --from A --to B --name teaser`. Send. STOP.

## Pacing

30 s holds 10-13 scenes of 1.2-3.6 s. 15 s: 6-7. 60 s: 16-20. Spread durations. Trouble 15%, turn 10% and loudest, relief 15%, proof 40%, short giant words 8%, rest 12%.

## Engine in one minute

Positions are screen pixels from the centre at 1920x1080. `z` only adds depth: far -1400..-300, subject -100..200, near 500..800. Blur, parallax and shadow follow from it. `s.text s.pic s.prop s.card s.window s.place s.frame`; `strike spring io keys drift`; `s.cam.push/x/ry/rx`; `s.sfx(t, kind, on=layer)`. Text modes: rise sweep type strike spread. Enter by: left right up down through iris flip fall slats rack match card. `carry=` names what crosses the cut. Keep the camera creeping (`s.cam.push = 40 * t`).

## Core numbers

Subject 30-45% of width at rest, type 35-60, logo 5-20, margins 8-12%, one too-big moment. Three planes. 1-7 words, 0.2 s per word + 0.35. Pull the camera back before enlarging.

## Never

Navy or purple gradient, glass, glow rings, orbs, particles, invented dashboard, eyebrow labels, comma lists, final stop or dots after a headline, emoji, heading after heading, the same transition twice, one whoosh for all, beeps, black tail.

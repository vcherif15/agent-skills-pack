---
name: 2d-animation
description: Short flat 2D cartoon clips made from a locked character sheet plus Python animation (held poses, wind-ups, in-betweens, overshoot, blinks, lip sync, sound). Two styles: storytime (funny, talking characters with lip sync) and nightfall (dark painted night, quiet, no words). No video model.
---

# 2D animation from generated drawings

Upstream: https://github.com/sanskarprajapati/claude-2D-animation (MIT). Scripts, references and examples live in `skills/2d-animation/` of that repo; dependencies: opencv, numpy, pillow, ffmpeg.

## First: which style?

| Style | Looks like |
|---|---|
| **storytime** | flat colours, thick black outline, funny, characters talk, lip sync |
| **nightfall** | dark painted night, thin ink lines, moonlight, one warm colour; quiet, no words |

No style named: a joke, a character who talks or a voice means storytime; night, mood, cinematic, sad, scary or no words means nightfall. Never mix the two in one clip.

**The idea:** an image model makes a small number of key drawings from one locked character sheet, then Python plays them like an animator: held poses, wind-ups, in-betweens, overshoot, blinks, lip sync. No video model.

**The usual failure:** the pictures look right but the clip is a slideshow. The second failure is too much happening too fast. Acting is the goal.

## Steps (storytime; nightfall replaces 3-9 with references/nightfall.md)

1. **Tools.** `python3 -m venv .venv && pip install -r requirements.txt`, then `python scripts/doctor.py`. Needs Python 3.10+, ffmpeg, opencv, numpy, pillow.
2. **Image tool** that accepts a reference picture (`references/image-tools.md`).
3. **Story** in story.md: 3-5 shots, one joke or turn, few words, different framing per shot.
4. **Acting plan** in acting.md (`references/acting.md`, `references/shots.md`): thoughts map one-to-one to drawings, wind-ups and in-betweens with frame numbers; 6-10 drawings per 3-5 s shot.
5. **Lock the character.** 2-3 designs then a model sheet (4 views, 8 expressions). Prompts in `references/prompts.md`; sample assets Theo/Dolly in `assets/`.
6. **Voice first** (`scripts/voice.py`, local Kokoro) then `scripts/lips.py` for mouth per frame.
7. **Drawings** shot by shot: from the sheet, then edit the first drawing of the shot ("same camera, same position, only this changes"). Throw out bad ones (wrong fingers, changed face, gradients in flat style).
8. **Animate**: `scripts/catalog.py`, then the engine (`references/engine.md`, `references/motion.md`); every new pose gets `act.land`; test single frames before rendering.
9. **Sound**: `scripts/sfx.py`.
10. **Check**: `scripts/check.py out/clip.mp4`, `scripts/motion.py out/clip.mp4` (WEAK / JUMPY), `scripts/frames.py` contact sheets, read frames in pairs.
11. **Fresh eyes**: `references/review.md`.

## Rules that make the difference

- More drawings beat more warping: 30-45 pictures for a first 15 s clip, 70-100 with repairs; 5 per second for action.
- Never slide or zoom a still as the only motion; never cross-fade between poses.
- Hold strong poses and draw the way between them: hold, wind-up, 1-3 in-betweens, new pose, soft settle.
- A big body change takes 8-14 frames; a feeling needs half a second.
- Same camera inside one shot, same character in all shots.
- Original characters only; do not copy someone else's character or channel.
- Privacy: never print API keys; never buy credits.

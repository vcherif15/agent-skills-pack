---
name: muse-skills
description: Find, install or use a skill from the Awesome Muse Skills catalogue (motion, video, documents, browser, automation) stored under muse-skills/.
---

# Muse skills catalogue

A catalogue of third-party agent skills collected for the Muse agent (Awesome Muse Skills) and kept locally under `muse-skills/` with `catalog.csv`, `skills.json` and one folder per skill.

## How to use it

1. **Find**: search `muse-skills/catalog.csv` or `skills.json` by keyword (motion, video, pdf, browser, finance...).
2. **Read** the matching `skills/<name>/SKILL.md` fully before using or installing it.
3. **Install** by copying the skill folder into the agent's skills directory (`~/.claude/skills/<name>/` or the equivalent).
4. **Report** what the skill needs (Node, Python, API keys) and whether it was tested.

## Rules

- Skills are third-party: keep the author and licence line when copying.
- Do not install a skill that asks for credentials you cannot verify.
- A skill that needs a paid API key is only installed if the user asks for it.

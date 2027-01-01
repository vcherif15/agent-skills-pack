# agent-skills-pack

12 skills prêtes à donner à un agent de code sur PC (Claude Code, Codex, Antigravity, Cursor, OpenCode…). Chaque dossier `skills/<nom>/SKILL.md` suit le format standard des skills d'agents (frontmatter `name` + `description`, puis les étapes).

## Installation dans un agent

- **Claude Code** : copier chaque dossier dans `~/.claude/skills/` (ou `.claude/skills/` du projet).
- **Codex / Cursor / OpenCode** : copier dans `~/.codex/skills/` (ou le dossier skills de l'outil).
- **Antigravity** : `agy plugin install .` depuis le dépôt complet du skill quand il y en a un.
- **skills.sh** : `npx skills add <owner>/<repo>` pour ceux qui viennent d'un dépôt (voir la ligne « Upstream » de chaque skill).

## Les 12 skills

| Skill | Ce qu'elle fait | Upstream |
|---|---|---|
| `explainer-video` | Vidéos explainer 3D/Canvas par code, 133 styles (Vox, Kurzgesagt, 3Blue1Brown…), voix TTS et sous-titres | doorlessai/explainer-video |
| `2d-animation` | Courts dessins animés 2D (storytime parlant ou nightfall silencieux) par images générées + animation Python | sanskarprajapati/claude-2D-animation |
| `saas-launch-director` | Films de lancement SaaS/explainer 15-60 s : moteur Python/skia, caméra 3D, musique codée, gates de mesure | vcherif15/saas-launch-director |
| `no-ai-motion` | Motion design en script After Effects (promo, reel, kinetic type) | formistra motion-skills |
| `motion-studio-2` | Scène animée par code en 4 passes (croquis, couleur, lumière, final) | catalogue Muse |
| `launch-video` | Plan de lancement produit : histoire, rythme, style, mouvement, son | formistra motion-skills |
| `ffmpeg-skill` | Montage et audio avec ffmpeg : couper, joindre, 9:16, sous-titres, loudness, GIF, miniatures | yunvarilabs/yunvari-agent-skills |
| `colab-operator` | GPU gratuit via Google Colab (CLI officielle, MCP Colab, recettes) | googlecolab/google-colab-cli |
| `blood-browser` | Navigateur headless en langage Blood (sans Chromium) : fetch, liens, captures, PDF | Blood d'OpenCode/Context.dev |
| `documents-enstp` | Documents de cours au format du support du professeur (en-tête, logo, formules composées) | interne |
| `quickvoice` | Réponses vocales courtes hors ligne (NeuTTS Mini 1) | interne |
| `muse-skills` | Trouver et installer une skill du catalogue Awesome Muse Skills | interne |

## Note

Les gros moteurs (code, styles, modèles) ne sont pas recopiés ici : chaque SKILL.md dit où l'obtenir (clone du dépôt upstream ou `npx skills add`). Les dépendances courantes sont Node 20+, Python 3.10+, ffmpeg et ffprobe.

by Cherif Tas

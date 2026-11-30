# Meta Ads Video Editor — Claude Skill

Turns raw footage into Meta Ads (Reels/Feed) video ads with multiple hook versions for A/B testing, captions, color by numbers and pre-render checks.

> Skill folder: `edicao-video-anuncio/` · Instructions written in **Portuguese (pt-BR)**.

## What it does

Built for paid ads that sell tickets (concerts, shows, events), it walks Claude through:

1. **3 inputs** collected up front: reference, source material, brand assets
2. **2 checkpoints** where the user approves the plan before anything is rendered
3. **1 change at a time** during revisions
4. Layered editing rules (talking-head vs. performance footage, format)
5. Retention-to-conversion structure and **hook variations for A/B tests** in every delivery
6. Color grading by numbers, an FFmpeg pipeline, and moderated use of generative AI
7. A checklist before uploading to Meta Ads Manager

## When to use

Use it when you have raw video and need ready-to-run ad versions.

## Install

**Claude.ai / Claude desktop:** download this repo as a ZIP, then upload the `edicao-video-anuncio` folder in *Settings → Capabilities → Skills*.

**Claude Code:** copy the folder into your skills directory:

```bash
git clone https://github.com/diogonascimento-droid/claude-skill-meta-ads-video-editor.git
cp -r claude-skill-meta-ads-video-editor/edicao-video-anuncio ~/.claude/skills/
```

## Credits

Adapted from the "3 inputs, 2 checkpoints, 1 change" method of the *Claude Video Editing Kit* by Alex (growwithalex), extended for paid ticket-sales ads.

---

Created by **Diogo Nascimento** · Heat Marketing

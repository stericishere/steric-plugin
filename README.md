# steric video skill

A Claude Code skill for producing video end to end — organized **by video type**,
running on one shared production engine.

## Install

Copy `video-meta/` into your user skills directory:

```bash
cp -R video-meta ~/.claude/skills/video-meta
```

## How it's organized

`video-meta/SKILL.md` is the router — the only file loaded by default. It routes
by video type first; each type tunes the shared engine.

```
video-meta/SKILL.md                     router (start here)
└─ references/
   ├─ commercial/        type: brand film, product spot, TVC — tuning card
   ├─ saas-intro/        type: product demo, launch/explainer — tuning card
   ├─ video-pipeline/    THE ENGINE: intake → references-first (user picks style)
   │                     → topics+shots (with user) → reverse-engineered asset list
   │                     → pilot test shot → batch footage → assembly → captions
   │                     → QC & fine-tuning
   ├─ ai-video-generation/   model choice, prompt grammar, Comfy Cloud execution
   │  └─ references/         cinematic-looks.md (27 styles) · shot-design-library.md
   ├─ programmatic-video/    templated/data-driven video from code
   ├─ ai-avatars/            talking-head presenters
   └─ video-editing/         cutting footage, beat-sheet reverse-engineering
```

Core philosophy (from the pipeline): **assets provide the specific information;
prompts define the relationships among them** — reverse-engineer the asset list
before writing any prompt, and prove the bindings with one pilot shot before
batching.

## Optional companions (referenced by name, degrade gracefully if absent)

- [`visual-skills`](https://github.com/smixs/visual-skills) plugin — dramaturgy-first
  prompt craft for Seedance / Kling / Veo (video) and still assets (image).
- [`hand-drawn-video-prompts`](https://github.com/kaomei/hand-drawn-video-prompts) —
  Q-version crayon-style 9:16 videos from Chinese scripts.
- Comfy Cloud MCP (`comfy-cloud` plugin) — the default generation backend; any
  model API or aggregator works instead.

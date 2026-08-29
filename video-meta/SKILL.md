---
name: video
description: "Router for making video — running a brief through script → shots → generated footage → assembled cut, generating original footage from text/image prompts (Veo, Sora, Runway, Kling, Seedance, Hailuo, Pika, Hunyuan, Wan), rendering templated video from code (Hyperframes, Remotion), producing talking-head avatars (HeyGen, Synthesia), and cutting long-form into clips or copying a reference video's edit. Use when asked to make, generate or produce a video, build a video pipeline, pick a video model, render video programmatically, or match a reference edit. For what video to post and its hook, use `social-media`; for paid video ad creative, use `marketing` → `ad-creative`. Route by video type first — commercial and saas-intro are the entry points; each tunes and refers to the shared video-pipeline engine. Read this FIRST to pick the right workflow, then load only that one file."
---

# Video

Workflows live in `references/`. **Only this file is in context.** Load one with
`Read references/<name>/SKILL.md`. Load **one**, not several. If none fits, proceed without one.

## By video type (start here)

Route by **what kind of video** is being made. Each type is the entry point: its
file sets the dials (duration, structure, footage mix, look, CTA, inspiration) and
refers to `video-pipeline` — the shared engine — for what to do first and next.

| Video type | Load |
|---|---|
| **Commercial** — brand film, product spot, organic ad, TVC | `commercial` |
| **SaaS introduction** — product demo, app walkthrough, launch/explainer video | `saas-intro` |
| **Hand-drawn / doodle explainer** — Q-version crayon-style 9:16 B-roll from a Chinese script | global `hand-drawn-video-prompts` skill (upstream, MIT — prompt craft for Flow/Veo + Nano Banana; execute via this stack) |
| Any other "make me a video" | `video-pipeline` directly, no type — tune from intake |

A type workflow + the pipeline it refers to count as ONE load, not two. New type =
one new `references/<type>/SKILL.md` (same tuning-card shape) + a row here.

## The engine layer (types refer here; load directly only when no type fits)

| The purpose | Load |
|---|---|
| **The shared engine** — style → topics+shots → assets → test shot → footage → cut → captions → QC | `video-pipeline` |
| **Generate original footage** from a text or image prompt — model choice, prompt grammar, cost | `ai-video-generation` |
| **Render from code** — templated, data-driven, batch video (HTML or React → MP4) | `programmatic-video` |
| **Put a presenter on screen** without filming — talking head from a script | `ai-avatars` |
| **Cut existing footage** — long-form → clips, or copy a reference video's editing grammar | `video-editing` |

`video-pipeline` orchestrates: it decides which of the other four each stage needs
and hands off. Load a single engine workflow directly only when you already know
the approach and there is no full video to produce (e.g. "just generate one clip").

## Picking the approach

```
Need footage that doesn't exist yet? ──── yes ──→ ai-video-generation
Content is data/text on screen? ───────── yes ──→ programmatic-video
Someone has to say it to camera? ──────── yes ──→ ai-avatars
Footage already exists? ───────────────── yes ──→ video-editing
```

Most real videos mix them — generated B-roll under a programmatic title card, avatar
narration over a screen recording. `video-pipeline` is what composes them.

## Requirements

- **Generation executes through Comfy Cloud MCP** (`comfy-cloud` plugin — installed
  and wired). `ai-video-generation` runs its prompts via the `comfy-cloud` MCP tools /
  `/comfy-cloud:generate-video` and `generate-image`; discover what's actually hosted
  with `/comfy-cloud:search-models` before promising a specific model. A direct model
  API key or an aggregator (Replicate / fal.ai) remains a valid alternative when a
  needed model isn't on Comfy Cloud. `ai-avatars` still needs its own HeyGen or
  Synthesia account — Comfy doesn't cover avatars.
- `programmatic-video` and `video-editing` need only Node and `ffmpeg` locally, no
  API spend. Prefer them when the content allows it.
- Every workflow parameterizes model choice — never hard-code a model, read the
  comparison table and pick against the actual budget and platform.

## Companion prompt-craft skills (`visual-skills` plugin)

If the `visual-skills` plugin is installed, two of its skills supply the prompt
craft this stack's workflows consume. Which is which:

- **`visual-skills:video`** — writes the *prompts* for video generation models:
  dramaturgy method, shot cards, and per-model grammar for **Seedance, Kling, and
  Veo only**. It produces text, never footage — `ai-video-generation` is what picks
  the model and executes the prompt. For models it doesn't cover (Sora, Runway,
  Hailuo, Pika, Hunyuan/Wan), `ai-video-generation`'s own prompting reference
  stays authoritative.
- **`visual-skills:image`** — writes prompts for the *still assets* that feed the
  pipeline: keyframes for image-to-video, character sheets, storyboards, animatic
  panels (Nano Banana / GPT Image 2). Generate the still first, then hand it to
  `ai-video-generation` as the i2v input.

Not installed? Every workflow here runs standalone on its own references.

## Rules

- **Decide the video before the tool.** Platform sets aspect ratio and length; those
  set the approach. Picking a model first is the most common way this goes wrong.
- **Never ask a generation model to render readable text** — overlay it
  programmatically instead.
- **Always caption.** Most social video is watched without sound.

## Boundaries

- **What to post, the hook, the calendar** → `social-media`.
- **Paid video ad creative and variant iteration** → `marketing` → `ad-creative`.
- **The script's words** → `marketing` → `copywriting`.
- **Watching or summarizing an existing video** → global `claude-real-video`.

<!-- MAINTAINERS: adding a workflow to references/ REQUIRES adding a row/entry above,
     then reinstalling the plugin. A workflow with no entry is invisible.
     A row must name a task the agent would do DIFFERENTLY with this file loaded;
     if the honest answer is "general knowledge", delete the row.
     Two skills in the same group may never both appear as bare names — annotate BOTH
     with the discriminating noun, answering the same question.
     Sub-workflows of an entry point (e.g. x/sub/*) belong to that entry point and are
     NOT listed here — the entry point routes to them.
     Cross-stack redirects must be reciprocal: if you add "for X use stack Y" here,
     add the mirror note in Y's router.
     Never hard-code workflow counts in prose — they drift.
     See "Skills — check the router first" in ~/.claude/CLAUDE.md. -->

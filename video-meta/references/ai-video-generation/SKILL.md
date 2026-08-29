---
name: ai-video-generation
description: "Generate original footage from a text or image prompt — pick a model against budget and duration, write prompts that survive the model, and control cost. Use when the shot doesn't exist and can't be filmed: B-roll, hero shots, scenes you can't practically shoot. Covers Veo 3, Sora 2, Runway Gen-4, Kling, Seedance, Hailuo/MiniMax, Pika, and self-hosted Hunyuan/Wan."
---

# AI Video Generation

Generate footage that doesn't exist. Good for B-roll, establishing shots, and
visuals you can't film. Bad for anything with readable text, a real location, or a
specific product — those go to `programmatic-video` or real footage.

## Model comparison

| Model | Resolution | Max duration | Best for | Cost |
|---|---|---|---|---|
| **Veo 3** (Google) | Up to 1080p (4K varies) | Variable | Top overall quality, synced audio | API-based |
| **Sora 2** (OpenAI) | Up to 1080p | ~20 sec | Cinematic + synced audio | API + ChatGPT |
| **Runway Gen-4** | Up to 4K | ~10 sec/gen | Motion control, temporal consistency | $12–76/mo |
| **Kling 2.5/3.0** (Kuaishou) | Up to 1080p | Up to 2 min | Long takes, low per-second cost | ~$0.03/sec |
| **Seedance** (ByteDance) | Up to 1080p | Short clips | Fast, cheap, batch-friendly | Per-credit |
| **Hailuo / MiniMax** | Up to 1080p | Short clips | Character consistency across shots | Per-credit |
| **Pika 2.x** | 1080p | Short clips | Quick effects, image-to-video | Per-credit |
| **Hunyuan Video / Wan 2** | 720p–1080p | Variable | Self-hosted, full control, no API fees | Free (GPU) |

Prices and limits move fast — verify against the vendor before quoting a budget.

**Quick picks**

- Highest quality + audio → Veo 3 or Sora 2
- Batch / volume / cost → Kling, Seedance
- Same character across several shots → Hailuo
- Self-hosted, brand-controlled → Hunyuan Video or Wan 2 (open weights)
- Storyboard → video → Runway, LTX Studio
- Image-to-video from a still you have → Kling, Pika, Runway

## Executing the generation — Comfy Cloud MCP (the wired backend)

For a multi-reference shot (identity + scene + motion), run `video-pipeline`
Stages 3–4 first — reverse-engineer the asset list, then one pilot test shot:
assets carry the specifics; the prompt only defines the relationships between them.

This project generates through **Comfy Cloud MCP** (`comfy-cloud` plugin; runs on
Comfy Cloud GPUs, OAuth via `/mcp`). The workflow:

1. **Check what's hosted first**: `/comfy-cloud:search-models` (and
   `search-templates` for prebuilt workflows). The comparison table above is the
   wish list; Comfy Cloud's catalog is the menu — re-target the prompt to the
   closest hosted model rather than assuming.
2. **Generate**: `/comfy-cloud:generate-video` (text- or image-to-video) and
   `/comfy-cloud:generate-image` (keyframes/stills for i2v — pair with the
   `visual-skills:image` prompt). `upscale-image` and `remove-background` cover
   asset prep.
3. **Model-grammar note**: prompts written for a specific model's syntax
   (Seedance `Cut to` / `@img1`, Kling labels, Veo JSON) only behave on that
   model. If Comfy Cloud hosts a different lineup (Wan, LTX, Hunyuan…), strip
   model-specific markers and re-shape to the hosted model's grammar before
   submitting.

Fallback: an aggregator (Replicate, fal.ai) fronts most models behind one key and
is the fastest way to compare two models on the same prompt, or to reach a model
Comfy Cloud doesn't host.

## Prompting

**Which skill writes the prompt:**

- **Seedance, Kling, or Veo** → load `visual-skills:video` (if installed). It is the
  dedicated prompt-craft skill for those three models — dramaturgy method plus a
  grammar file per model. It writes the prompt; this workflow picks the model,
  controls cost, and executes.
- **Sora, Runway, Hailuo, Pika, Hunyuan/Wan** — not covered there; this section and
  [references/ai-video-prompting.md](references/ai-video-prompting.md) stay
  authoritative.

Specify **subject + action + camera + style + mood**. Missing any one of these is
what produces generic output.

```
A close-up shot of hands typing on a laptop keyboard,
shallow depth of field, warm office lighting,
camera slowly pulls back to reveal a modern workspace,
cinematic color grading, 4K
```

**Lock style once.** Write one style suffix — lighting + grade + lens — and append it
verbatim to every prompt in the same video. Style drift between shots is the clearest
tell that footage was assembled from separate generations.

Common mistakes:

- Too vague ("a person working") — add specifics
- No camera movement — say dolly, pan, or static
- No style — "cinematic," "documentary," "commercial"
- **Asking for text in frame** — models can't render legible type. Overlay it with
  `programmatic-video` instead.

Camera vocabulary, per-model quirks, style keyword libraries, aspect ratios and
cost-optimization tactics: [references/ai-video-prompting.md](references/ai-video-prompting.md).

Picking the look itself — 27 named cinematic looks/lighting styles with verbatim
style-suffix phrases and when each reads right (High Key, Golden Hour, CineStill
800T, Nordic Noir, Solarpunk…): [references/cinematic-looks.md](references/cinematic-looks.md).

Filling the camera slots — 26 shot sizes/angles/perspectives, 42 camera-movement
phrases, focal-length/aperture vocab, the still-camera fix, and the 10
two-character pan-reveal transitions: [references/shot-design-library.md](references/shot-design-library.md).

## Generation vs. stock

| Use case | AI generation | Stock |
|---|:---:|:---:|
| The exact scene you imagined | Yes | Rarely matches |
| Consistent style across clips | Yes | Hard to match |
| Recognizable real locations | No (hallucinates) | Yes |
| Specific products or brands | No | No — use `programmatic-video` |
| Quick generic B-roll | Either | Faster |

## Cost control

Generation is priced per second and capped per clip, so a 30-second video is several
separate calls. **Retries dominate the bill** — assume 2× your first-pass count.

- Prototype prompts at the lowest resolution the model offers, then re-render the
  keepers at full res.
- Generate cheap/simple shots first; they surface script and timing problems before
  you've spent on hero footage.
- Cap it: decide a dollar ceiling at intake and stop at it rather than "one more try."

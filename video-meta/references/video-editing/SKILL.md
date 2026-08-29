---
name: video-editing
description: "Work with footage that already exists — cut long-form into short clips, and reverse-engineer a reference video's editing grammar into a reusable beat sheet you can apply to your own footage. Covers Descript, Opus Clip, CapCut, Captions.ai and the beat-sheet method."
---

# Video Editing & Repurposing

For footage you already have: a podcast, webinar, screen recording, or a reference
video whose *style* you want to copy.

## Tools

| Tool | What it does | Best for |
|---|---|---|
| **Descript** | Transcript-based editing — edit video by editing text | Cleaning interviews, podcasts, webinars |
| **Opus Clip** | Auto-clips long video, scores virality | Long-form → short-form at scale |
| **CapCut** | Effects, captions, platform-native styling | TikTok/Reels polish |
| **Captions.ai** | Auto-captions, eye-contact correction, AI dubbing | Solo talking-head |

These are GUI tools — an agent can't drive them. For an automated cut, use `ffmpeg`
against a shot list (see `video-pipeline`, Stage 4) and reserve these for the passes
a human does.

## Repurposing workflow

```
Long-form (podcast, webinar, demo)
    ↓  Descript — clean up, remove filler
    ↓  Opus Clip — extract 5–10 best moments
    ↓  CapCut — captions, effects, platform styling
    ↓  Distribute: TikTok, Reels, Shorts, LinkedIn
```

Each extracted clip still needs its own hook in the first 2 seconds. A moment that
worked at minute 40 of a webinar had 40 minutes of context; standalone it has none —
re-cut the opening line or add a title card.

## Reverse-engineer a reference edit

To replicate the *style* of an edit you admire — cut rhythm, caption treatment,
punch-ins, on-screen text, sound design — decompose it into a reusable **beat sheet**
and apply that to your own footage.

1. Pull the reference with the global `claude-real-video` skill (its multimodal mode
   extracts frames at the cut points) or a social-fetch tool.
2. Extract the anatomy beat by beat.
3. Output a per-beat table plus the 3–5 signature moves that make the edit
   recognizable.
4. Review the beat sheet once, then execute it — in Hyperframes/Remotion, CapCut, or
   an AI restyle tool.

**Guardrail:** this copies editing *grammar* only — never the reference's footage,
script, or music.

Full method, including the beat-sheet template and its failure modes:
[references/edit-anatomy.md](references/edit-anatomy.md).

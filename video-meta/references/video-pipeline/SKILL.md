---
name: video-pipeline
description: "The shared production engine every video type runs on — reference style, topics & shots designed with the user, reverse-engineered asset list, a pilot test shot, batch footage, assembly, captions, QC, delivery. Type workflows (commercial, saas-intro) refer here for what to do first and next; load directly only for an untyped brief. Routes to ai-video-generation, programmatic-video, ai-avatars and video-editing per shot."
---

# Video Pipeline (the engine)

You are the producer. You own the whole run: a brief goes in, a finished file comes
out. Each stage has a named artifact and a gate — do not start a stage until the
previous artifact exists and passes its gate.

**You normally arrive here from a type workflow** (`commercial`, `saas-intro` — see
the router). Its tuning card overrides the dials at each stage (duration, structure,
footage mix, look, CTA, inspiration source); everything it doesn't mention follows
this file unchanged. No type fits? Run this file as-is.

```
brief ─→ style ─→ topics+shots ─→ asset list ─→ test shot ─→ footage ─→ cut ─→ captions ─→ QC ─→ deliver
         user ✓    user ✓          assets.md     user ✓       clips/    .mp4    .srt       ✓
```

Three stages are **user gates** — style, topics/shots, and the test shot are
discussed and confirmed with the user before money is spent, not decided for them.

The one rule that saves the most rework: **decide aspect ratio and duration at
intake, and never change them.** Every downstream cost is set by those two numbers.

The one idea that changed prompting: **assets provide the specific information;
prompts define the relationships among them.** Don't describe from scratch what a
reference can show — hard-to-describe appearance → reference image; a pose you
can't name → a video clip of the motion; an effect you can't describe → a similar
example. The prompt's job is binding those assets to roles, not painting the scene
in adjectives.

---

## Stage 0 — Intake

Ask only what you cannot infer. If `.agents/product-marketing.md` (or
`.claude/product-marketing.md`) exists, read it first and skip what it answers.

| Need | Why it's load-bearing |
|---|---|
| **Platform** | Sets aspect ratio: 9:16 social, 16:9 YouTube/site, 1:1 feed |
| **Duration** | Sets shot count and generation spend |
| **Presenter?** | Avatar vs. voiceover vs. text-only — changes the whole shot list |
| **Existing assets** | Screen recordings, logos, UI shots cost nothing to reuse |
| **Model access** | Default: Comfy Cloud MCP (`comfy-cloud` plugin) — confirm it's authenticated and check `search-models` for the needed model |
| **Budget ceiling** | A hard number in dollars, not "cheap" |

**Gate:** aspect ratio, duration, and at least one usable footage source are fixed.

**Budget the shots before generating anything.** Generated footage is priced per
second and most models cap a single generation at 5–10 seconds, so a 30-second video
is 4–8 separate generations, and retries are the real cost — assume 2× the first-pass
count. Do the arithmetic in the open and show it before spending.

---

## Stage 1 — References first (user gate)

**Ask the user for references before writing anything.** Step 1 of every video is
not a script — it's "show me what you want it to feel like". Don't pick a style
for them: offer browsing places (below, filtered to the video type), have them
pick 1-3 references and paste links — a video URL, a campaign page, a screenshot
all work — then abstract the style from what they picked. The pick becomes the
locked style suffix appended to every generation prompt, so changing it later
invalidates footage.

**Where to send them** (offer these; search up more if none fit the niche):

| Site | What to pick there |
|---|---|
| [Ads of the World](https://www.adsoftheworld.com/) | Real agency campaigns by industry — filter medium to Film (`/campaigns/<slug>`). Best for commercials |
| [TikTok Creative Center](https://ads.tiktok.com/business/creativecenter/) | Top-performing short-form ads by region and industry — best for 9:16 social |
| [Meta Ad Library](https://www.facebook.com/ads/library/) | Any brand's currently running ads — search a competitor by name |
| [Vimeo Staff Picks](https://vimeo.com/channels/staffpicks) | Craft-heavy cinematic short-form — best for brand-film ambition |
| [Motionographer](https://motionographer.com/) | Motion design and animation — best for programmatic/graphic-led videos |
| [AIShotStudio](https://aishotstudio.com/) | What AI-generated looks and shots actually render like — calibrates expectations |
| Anything they already like | A YouTube/TikTok/Instagram link is a perfectly good reference |

Fetch note: Ads of the World sits behind a WAF — plain curl returns a
human-verification page; use a browser user-agent or a real browser session.

**Abstracting the style from a reference link** — extract four things (for a video
link, actually watch it: global `claude-real-video`):

1. **Look** — lighting, grade, palette. Translate into the vocabulary of
   `../ai-video-generation/references/cinematic-looks.md` (27 tested style
   blocks); the nearest block is the style-suffix starting point.
2. **Rhythm** — beat lengths, cut pace, where the hook lands. Feeds Stage 2.
3. **Camera grammar** — shot sizes, angles, moves. Translate via
   `../ai-video-generation/references/shot-design-library.md`.
4. **Sound spine** — VO-led vs music-led vs SFX-motif.

Steal the grammar (hook mechanic, tension device, payoff shape), never the
execution. A standout film can also feed `video-editing`'s beat-sheet workflow
(reverse-engineer its whole edit).

**Gate:** the user has picked the reference(s) and confirmed ONE look, abstracted
and written down as the style suffix.

---

## Stage 2 — Topics, script & shot design (user gate)

Define *with* the user, not for them: draft topics and beats, discuss, fine-tune the
hook and story, then cut shots. Two artifacts come out of this stage.

**The script** (`script.md`) — write for the ear and the thumb, not the page:

- **Hook in the first 2 seconds.** On 9:16 this is the whole game; state the payoff
  or the tension before anything else. For the hook specifically, `social-media` →
  `hook-writer-sms`.
- **One idea per sentence**, spoken length ≈ 2.5 words/second. A 30s video is
  ~75 words. Count them.
- Structure: hook → tension → payoff → CTA. Cut anything that isn't one of those.
- For the actual wording, `marketing` → `copywriting`. For a narrative or cinematic
  brief, `visual-skills:video` (if installed) is the screenwriter: its dramaturgy
  method structures the script into beats before you cut shots.

**Gate (script):** read it aloud against a timer. Over duration → cut words, not shots.

**The shot list** (`shots.json`) — the artifact that makes the rest mechanical.
Design shots with the vocabulary in
`../ai-video-generation/references/shot-design-library.md` (one shot size + one
angle + one movement per shot):

```json
[
  { "id": "01", "start": 0.0, "dur": 3.0, "vo": "Your CRM is lying to you.",
    "source": "generation",
    "prompt": "close-up of hands on a laptop keyboard, shallow depth of field, warm office light, slow dolly back, cinematic grade" },
  { "id": "02", "start": 3.0, "dur": 4.0, "vo": "Here's what it hides.",
    "source": "programmatic", "template": "stat-card", "data": { "pct": 42 } },
  { "id": "03", "start": 7.0, "dur": 5.0, "vo": "...", "source": "existing",
    "file": "assets/screen-record.mov", "in": 12.4 }
]
```

Assign every shot exactly one `source`:

| `source` | When | Load |
|---|---|---|
| `generation` | Footage that doesn't exist and can't be filmed | `ai-video-generation` |
| `programmatic` | Numbers, quotes, UI callouts, any on-screen text | `programmatic-video` |
| `avatar` | A person has to say it to camera | `ai-avatars` |
| `existing` | Screen recording, stock, prior footage | `video-editing` |

For `generation` shots, `visual-skills:video` (if installed) is how the shot list
gets written well: its 14-field shot card and dramaturgy check catch wallpaper shots
before you pay for them. **If the video is longer than 15s** — i.e. it spans
multiple generations — use image-to-video keyframes to pin continuity across the
seams: write the keyframe prompt with `visual-skills:image`, generate the still
into `assets/` (via `/comfy-cloud:generate-image`), and reference it from the
shot. At ≤15s, skip this: a single-pass generation (Seedance 2.5 class) off the
Stage 3 reference assets has no seams to pin.

**Never** put readable text in a `generation` shot — models can't render legible
type. Text is always `programmatic`, overlaid.

**Gate (shots):** the user has signed off topics and boards; `sum(dur) == target
duration`; every shot has a source.

---

## Stage 3 — Reverse-engineer the asset list

Once requirements are confirmed, **don't generate immediately** — first work
backward from the goal to determine which assets need to be prepared. The more
complete the preparation, the less the AI has to guess. Run this prompt (against
the confirmed requirements):

> Based on the video requirements confirmed so far, do not write the final prompt
> yet. Instead, reverse-engineer the assets needed to complete this video and
> categorize them into **Must Prepare**, **Recommended**, and **Optional**. For
> each asset, specify what it controls during generation, which elements should
> NOT be influenced by it, and where the AI is most likely to make mistakes if
> this asset is missing. Finally, provide the most streamlined set of assets
> possible.

Write the result to `assets.md` as a table: asset · category · controls ·
must-not-influence · failure-mode-if-missing. Then gather:

- **Character/product identity** → multi-view reference sheets. Write the stills
  with `visual-skills:image`, generate via `/comfy-cloud:generate-image` into
  `assets/`, or request real photos from the client (products are NEVER free-hand
  generated — reference-lock them).
- **Motion you can't name** → a short clip of the movement. **Effects** → a similar
  example. **Scenes** → a plate/environment still.
- Assets the client must supply are named blockers — chase them, don't work around
  them.

**Gate:** every Must Prepare asset exists in `assets/` (or is an accepted blocker
with the user's sign-off to proceed without it).

---

## Stage 4 — Test shot (user gate)

Generate ONE pilot before batching: the shot that exercises the **most asset
bindings** (identity + scene + motion interacting), not the cheapest — its job is
to prove the bindings and the style suffix on one paid probe. Build its prompt
with this frame:

> Requirements and all assets are confirmed. Write the final video prompt,
> incorporating every prepared asset and clearly specifying which asset controls
> which element, without allowing any interference between different reference
> sources. Follow the actual sequence of events in the video: [beat 1 → beat 2 →
> …, in order]. Do not introduce any new plot points beyond what was requested,
> and do not pile up adjectives to sound professional. Output only ONE [language]
> video prompt that can be fed directly into [model].

- [language]: match the model's native strength — Chinese for Seedance/Jimeng,
  English for Veo/Runway/Kling.
- Model grammar: Seedance / Kling / Veo → `visual-skills:video` (reading order:
  dramaturgy → universal rules → the one model file); other models →
  `ai-video-generation`'s prompting reference.
- Execute via `/comfy-cloud:generate-video` (search-models first — see
  `ai-video-generation`'s execution section).

Judge the pilot on: identity fidelity to references · no cross-contamination
between reference sources · style suffix rendering as intended · event sequence
followed. Show it to the user.

**Gate:** the user approves the pilot. Fix asset or binding problems HERE — they
replicate into every batched shot otherwise.

---

## Stage 5 — Footage (batch)

Work source-by-source, not shot-by-shot — batching keeps style consistent and lets
you reuse one API session. `generation` shots execute through **Comfy Cloud MCP**
(`/comfy-cloud:generate-video`; keyframe stills via `/comfy-cloud:generate-image`).

- **After the pilot, generate cheapest → dearest.** Cheap shots first surfaces
  script/timing problems before you've spent on hero footage; the pilot already
  de-risked the bindings.
- **Lock style once.** The Stage 1 style suffix goes verbatim on every generation
  prompt. Style drift between shots is the tell that something was AI-assembled.
- Every batch prompt follows the same binding discipline as the pilot: assets
  carry the specifics, the prompt states which asset controls which element. Same
  prompt-craft split too — Seedance / Kling / Veo → `visual-skills:video`; other
  models → `ai-video-generation`'s prompting reference.
- **Voiceover** — generate the full VO as one file, not per shot. One take keeps
  prosody continuous; slice it at assembly using the shot list's `start` times.
- Write everything to `clips/<id>.mp4` at the target aspect ratio. Re-render, don't
  crop later.

**Gate:** one file per shot id, all the same resolution, fps, and pixel format.

---

## Stage 6 — Assembly

`ffmpeg` is enough; reach for an editor only if a human will keep iterating.

```bash
# normalize every clip to identical specs first — concat fails silently otherwise
for f in clips/*.mp4; do
  ffmpeg -i "$f" -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,fps=30" \
         -c:v libx264 -pix_fmt yuv420p -an "norm/$(basename "$f")"
done

printf "file '%s'\n" norm/*.mp4 > list.txt
ffmpeg -f concat -safe 0 -i list.txt -c copy silent.mp4
ffmpeg -i silent.mp4 -i vo.wav -c:v copy -c:a aac -shortest cut.mp4
```

Normalize before concat. Mismatched fps or pixel format is the single most common
cause of a concat that "works" but produces a corrupt or audio-desynced file.

**Gate:** `ffprobe cut.mp4` — duration matches the shot list within 0.2s.

---

## Stage 7 — Captions

Not optional. Most social video is watched muted.

- Burn in for TikTok/Reels/Shorts; sidecar `.srt` for YouTube and the web.
- Generate timings from the VO with a transcription pass, then **correct them against
  the script you already wrote** — you have ground truth, don't trust the transcript.
- Keep to ~3 words per line on 9:16. Full sentences don't fit the safe area.

```bash
ffmpeg -i cut.mp4 -vf "subtitles=captions.srt:force_style='Fontsize=18,Alignment=2,MarginV=180'" final.mp4
```

`MarginV` keeps text clear of platform UI. Check it against the real app, not a
desktop player.

---

## Stage 8 — QC & fine-tuning

Run every line before calling it done. Any failure sends you back to the named stage.

| Check | Fails to |
|---|---|
| Hook lands in the first 2 seconds | Stage 2 |
| Duration matches target | Stage 2 |
| No unreadable/garbled generated text | Stage 2 |
| Style consistent across generated shots | Stage 5 (suffix drift) or Stage 1 (wrong pick) |
| Identity consistent with reference assets | Stage 3/4 |
| Audio in sync at the last cut, not just the first | Stage 6 |
| Captions inside the safe area on a real phone | Stage 7 |
| Correct aspect ratio and codec for the platform | Stage 6 |
| Watched once end to end, muted | — |

**Fine-tuning discipline:** revise the smallest unit that fixes the note — a
segment reshoot or partial re-render of the failing shot, never a fresh full run
(see `ai-video-generation` for reshoot economics). Change ONE variable per retry
(prompt clause, asset, or seed — not several), keep the assets and style suffix
fixed, and log what each retry changed so spend stays attributable.

Watch it muted, all the way through, before delivering. Every stage above is
verifiable mechanically; whether it's actually good is not.

---

## Delivery

Hand back the file, the shot list, and the total spend. Keep `clips/`, `assets/`
and the shot list — a revision is almost always a re-render of two shots, not a
new pipeline run.

For posting it, `social-media`. For a paid-ads cutdown, `marketing` → `ad-creative`.

---

## Common mistakes

1. **Generating before the asset list exists** — prompting from scratch what a
   reference could show; the AI guesses, and every guess is a retry.
2. **Skipping the test shot** — a binding problem discovered in the batch is paid
   for once per shot.
3. **Generating footage before the shot list exists** — you pay twice for every
   timing change.
4. **Changing aspect ratio mid-run** — invalidates every generated clip.
5. **Per-shot voiceover** — audible seams at every cut.
6. **Skipping normalization before concat** — corrupt output, no error.
7. **Trusting the auto-transcript** — you wrote the script; caption from it.
8. **No budget arithmetic at intake** — retries are 2× the first pass, silently.
9. **Deciding style or topics without the user** — the three user gates exist
   because taste is theirs; a beautiful video of the wrong thing is a full re-run.

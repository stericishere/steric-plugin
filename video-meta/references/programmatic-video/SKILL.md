---
name: programmatic-video
description: "Render video from code — templated, data-driven, and batch output, HTML/CSS via Hyperframes or React via Remotion. Use for anything with readable on-screen text: title cards, stat callouts, changelogs, personalized videos, and one template rendered many times. Deterministic and free of per-second API cost."
---

# Programmatic Video

Build video with code. This is the right tool for **anything with readable text on
screen** — generation models can't render legible type — and for one template rendered
many times.

Deterministic: the same input always produces an identical file. No API spend, no
retries, no style drift.

## Hyperframes (HTML/CSS — recommended for agents)

Open-source (Apache 2.0, from HeyGen). Plain HTML/CSS/JS, no framework DSL.

```bash
npm install hyperframes
```

Each frame is an HTML document; frames compose into a timeline and render to MP4.

```typescript
import { render } from "hyperframes";

await render({
  frames: [
    { html: "<h1>Welcome to Acme</h1>", duration: 3 },
    { html: "<h2>Here's what we built</h2>", duration: 3 },
    { html: "<p>Try it free →</p>", duration: 2 },
  ],
  output: "intro.mp4",
  width: 1080,
  height: 1920, // 9:16 vertical
});
```

**Best for:** product announcements, changelogs, data-driven reports, personalized
outreach video.

**Why it suits agents:** any coding agent writes good HTML without learning a
framework, and rendering is reproducible.

## Remotion (React)

More powerful, needs React.

```bash
npx create-video@latest
```

Components are frames; props drive content. Render locally or on Remotion Lambda
(AWS) for scale.

```tsx
export const ProductDemo: React.FC<{ title: string; features: string[] }> = ({
  title, features
}) => {
  const frame = useCurrentFrame();
  return (
    <AbsoluteFill style={{ background: "#000", color: "#fff" }}>
      <h1>{title}</h1>
      {features.map((f, i) => (
        <Sequence from={i * 30} key={i}>
          <p>{f}</p>
        </Sequence>
      ))}
    </AbsoluteFill>
  );
};
```

**Best for:** complex animation, interactive previews, large batch renders via Lambda.

**License:** Remotion requires a company license for commercial use — check it before
committing a client project. Hyperframes is Apache 2.0.

## Which one

| Factor | Hyperframes | Remotion |
|---|---|---|
| Agent compatibility | Better (plain HTML) | Good (React) |
| Animation complexity | Basic (CSS transitions) | Advanced (spring, interpolate) |
| Batch rendering | Local | Lambda (AWS) for scale |
| Learning curve | Minimal | Moderate |
| License | Apache 2.0 | Company license for commercial |

Default to Hyperframes. Move to Remotion when you need real motion design or
Lambda-scale batches.

## Batch pattern

One template, many renders — the reason to be here at all.

1. Build the master template with content as props/data, not hard-coded.
2. Feed a list — features, testimonials, stats, customer names.
3. Render the batch; keep the input data file, it's the source of truth.
4. Re-render on data change rather than editing output.

## Rules

- **Render at final aspect ratio.** Cropping a 16:9 render to 9:16 loses the
  composition; set `width`/`height` correctly and re-render.
- **Keep text inside the safe area** — platform UI covers roughly the bottom 15% and
  top 10% on vertical.
- Overlays for a generated or recorded shot belong here: render the text layer with
  transparency and composite it in assembly.

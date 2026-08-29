---
name: ai-avatars
description: "Put a presenter on screen without filming — talking-head video generated from a script, with lip-sync and multilingual output. Covers HeyGen (has an MCP server, agent-callable) and Synthesia, custom digital twins, and when an avatar is the wrong choice."
---

# AI Avatars

Generate a talking head from a script. Use when someone has to say something to
camera and filming isn't practical — recurring content, multilingual versions,
personalized outreach at scale.

## HeyGen (recommended)

Best lip-sync and micro-expressions. 230+ avatars, 140+ languages.

**Agent integration:** HeyGen ships an official MCP server, so an agent can generate
avatar video directly rather than driving a UI. Register it before the first call and
verify with `claude mcp list`.

| Plan | Videos | Duration |
|---|---|---|
| Free | 3/mo | 3 min max |
| Creator | Unlimited | 5 min |
| Business | Unlimited | 20 min |

Verify current pricing at [heygen.com/pricing](https://www.heygen.com/pricing).

**Custom avatars:** upload a 2–5 minute video of yourself to create a digital twin
that generates from text scripts in your own face and voice. This is the version
worth doing for founder-led content — a stock avatar reads as stock.

**Best for:** product explainers, feature announcements, personalized sales outreach,
multilingual content.

## Synthesia

Full-body avatars with more expressive body language, plus built-in script
generation from URLs and documents.

**Best for:** corporate training, compliance, enterprise presentation — contexts
where professional tone matters more than realism.

## When an avatar is wrong

| Scenario | Avatar? | Instead |
|---|:---:|---|
| Recurring content (weekly updates) | Yes | — |
| Multilingual versions of one script | Yes | — |
| Personalized outreach at scale | Yes | — |
| Authentic founder content | No | Film yourself |
| Product UI walkthrough | No | Screen recording + `programmatic-video` |
| Creative or artistic footage | No | `ai-video-generation` |

The failure mode is uncanny valley: a mediocre avatar is worse than a plain
voiceover over screen capture. If avatar quality is load-bearing, pay for the tier
that delivers it or pick a different approach.

## Rules

- **Write the script for speech.** Avatars expose written-register text badly —
  contractions, short sentences, one idea per line.
- **Check the first 5 seconds before rendering the rest.** Lip-sync and pacing
  problems show up immediately and cost a full render to discover late.
- Avatar output is a shot, not a video. Composite it with title cards from
  `programmatic-video` and caption it in the pipeline's caption stage.

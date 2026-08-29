# Shot design library — shot types, camera moves, lens vocab, transitions

Source: [AIShotStudio](https://aishotstudio.com/) — Shot Design + Prompt Library
sections (captured 2026-08-29). Prompt phrases are the site's verbatim, tested
against AI video models; annotations are ours. Companion to
`cinematic-looks.md` (the 27 look/lighting styles from the same site).

**How to use:** these fill the Camera/Shot/Lens slots of a prompt skeleton —
pick ONE shot size + ONE angle + ONE movement per shot (stacking moves is the
classic mush cause). Bracketed `[subject]` slots are yours to fill.

## Shot sizes (9)

| Shot | Prompt phrase |
|---|---|
| Extreme Wide (EWS) | Extreme wide shot, establishing shot, vast landscape, tiny subject |
| Wide (WS) | Wide shot, full body, long shot |
| Full (FS) | Full shot, full body visible, head to toe |
| Medium Long (MLS) | Medium long shot, framed from knees up, american shot, three-quarter length |
| Medium (MS) | Medium shot, waist up, mid-shot |
| Medium Close-Up (MCU) | Medium close-up, chest up, head and shoulders |
| Close-Up (CU) | Close-up, face shot, tight framing |
| Extreme Close-Up (ECU) | Extreme close-up, macro eye, ECU, detail shot |
| Macro | Macro photography, microscopic view, highly detailed texture, 100mm macro lens |

## Camera angles (7)

| Angle | Prompt phrase | Reads as |
|---|---|---|
| Eye Level | Eye level shot, neutral angle, straight on, camera at eye height | neutral, honest |
| Low Angle | Low angle, looking up, imposing view, hero angle | power, heroism |
| High Angle | High angle, looking down, inferior angle, subject looking up | vulnerability |
| Worm's Eye | Worm's eye view, ground level, looking straight up, ant's view | awe, scale |
| Bird's Eye / Overhead | Bird's eye view, overhead shot, top-down view, 90 degree angle | pattern, detachment |
| God's Eye | God's eye view, satellite view, high altitude, vertical angle | fate, systems |
| Dutch / Canted | Dutch angle, canted angle, tilted horizon, diagonal shot, disorienting | unease |

## Perspectives (10)

| Perspective | Prompt phrase |
|---|---|
| POV | POV, first-person perspective, seeing through eyes, hands visible |
| Over-the-Shoulder | Over-the-shoulder shot, looking past shoulder, blurry foreground shoulder, OTS |
| Two-Shot | Two-shot, 2 subjects in frame, medium shot, side-by-side |
| Fisheye | Fisheye lens, barrel distortion, ultra-wide 180 degree, vignette |
| Isometric | Isometric view, orthographic projection, 3d render, diorama |
| Telephoto | Telephoto lens, long focal length, compressed background, flattened perspective |
| Selfie | Selfie angle, arm's length, front facing camera, phone camera distortion |
| Drone | Drone view, aerial photography, hovering, high altitude |
| CCTV | CCTV footage, security camera, surveillance view, grainy, high angle corner |
| Action Cam | GoPro footage, action camera, body cam, wide angle, barrel distortion |

## Camera movements (42+)

### Dolly / tracking

| Move | Prompt phrase |
|---|---|
| Slow Dolly In | Slow dolly in, camera moves slowly forward toward the subject |
| Slow Dolly Out | Slow dolly out, camera moves slowly backwards away from the subject |
| Fast Dolly In | Fast dolly in, camera moves rapidly forward toward the subject, urgent motion |
| Truck Left | Truck left, camera moves sideways on a track to the left |
| Truck Right | Truck right, camera moves sideways on a track to the right |
| Leading Shot | Leading shot, camera moves backward matching the subject's speed |
| Following Shot | Following shot, camera follows behind the subject matching speed |
| Side Tracking | Side tracking, camera trucks alongside the subject |
| POV Walk | POV walk, first person camera moving forward with bobbing motion |
| Worm's Eye Tracking | Worm's eye view, low angle tracking, camera moves along the ground looking up |
| Hyperlapse | Hyperlapse, camera moves forward rapidly, time accelerated, fast motion, light trails |
| Pedestal Up / Down | Pedestal up, camera rises vertically straight up from waist to eye level / Pedestal down, camera lowers vertically straight down |
| Reveal from Behind | Wipe movement, camera slides laterally from behind foreground object to reveal the scene |

### Pan / tilt / orbit

| Move | Prompt phrase |
|---|---|
| Tilt Up / Down | Tilt up, camera pans vertically up from bottom to top / Tilt down, camera pans vertically down from top to bottom |
| Whip Pan | Whip pan, camera whips violently to the side with extreme directional motion blur |
| Dutch Roll | Dutch angle, camera roll, tilted sideways on Z-axis |
| Orbit 180 | 180 orbit, camera orbits 180 degrees around the [subject] |
| Orbit 360 | Fast 360 orbit, camera orbits 360 degrees around the [subject] |
| Slow Arc | Slow cinematic arc, camera moves in a wide curve to reveal side profile |
| Barrel Roll | Barrel roll, camera spins 360 degrees clockwise while moving forward, disorienting |
| Bullet Time | Bullet time, frozen moment, ultra slow motion, camera orbit right |
| Handheld | Handheld camera, shaky motion, natural movement, documentary style |

### Zoom / focus

| Move | Prompt phrase |
|---|---|
| Optical Zoom In / Out | Smooth optical zoom in, lens magnifies subject, camera stays stationary / Smooth optical zoom out, lens widens, background becomes blurry |
| Snap Zoom | Snap zoom, crash zoom, rapid zoom directly into the eyes |
| Vertigo (Zolly) | Vertigo effect, dolly zoom, camera moves backward while zooming in, background expands |
| Extreme Macro Zoom | Extreme macro zoom, zoom transition from subject to micro details of surface |
| Cosmic Hyper Zoom | Cosmic hyper zoom, fast zoom transition from extreme wide view down to macro level |
| Rack Focus | Rack focus, focus shifts from the foreground object to the background subject |
| Reveal from Blur | Rack focus, start completely out of focus, slowly pull focus until sharp |

### Drone / crane

| Move | Prompt phrase |
|---|---|
| Crane Up / Down | Crane up, camera lifts high into the air / Crane down, camera descends slowly to the subject |
| Drone Fly Over | Drone fly over, high altitude flight moving forward over the landscape |
| Epic Drone Reveal | Epic drone reveal, rising and tilting down to reveal the scene |
| Drone Orbit | Large scale drone orbit, massive sweeping circle around the landscape |
| Top Down | Top down shot, camera pointing straight down, slow twist |
| FPV Dive | FPV drone dive, aggressive diving motion down a vertical structure |
| Through Shot | Fly through, camera moves through an opening into the scene |

### Locking the camera (still-camera fix)

Models drift into unwanted moves; the site's tested fix is stacking static
synonyms at the head of the prompt:

> Static shot. Fixed camera. Still view. [scene…] Fixed camera, still view.

(On Seedance 1.x/2.0, `--camerafixed true` does the same job natively.)

## Lens vocabulary (focal length & aperture)

State the number AND the visible result — the visible result is what steers:

| Setting | Look |
|---|---|
| 8mm | fisheye — extreme distortion, circular feel |
| 14mm | action-wide — immersive, stretched space |
| 35mm | standard — natural documentary perspective |
| 50mm | compressed — intimate, flattered features |
| f/1.4 | "cinematic" isolation — razor-thin focus, creamy bokeh |
| f/4 | standard — subject sharp, background readable |
| f/11 | deep focus — everything sharp, staged compositions |

## Two-character pan-reveal transitions (10 variants)

Viral pattern for character/couple content: a **continuous rightward pan at
fixed height, no cuts** reveals a second character mid-interaction. The pan is
the transition; the physical gesture is the payload. Base skeleton:

> Two characters stand very close together, as if having a conversation. The
> first character looks forward for one second, then smiles warmly at the
> second character as the camera pans right to reveal them. [GESTURE]. The
> camera remains at a fixed height with a continuous rightward pan and no cuts.

Gesture variants (site-tested): subtle smile back · petting the first
character's hair, adoring face · grabbing the second character's arm warmly ·
a kiss on the cheek (second character reacts in slight bewilderment) · playful
tap on the arm · arm around the shoulders, smiling brightly · second character
revealed mid-action (e.g. proudly raising a medal) · fist bump performed
together · pat on the back, proud · shoulder touch, warm mutual smiles.

End beat that makes them loop well: "…then turns their head to face the camera
in the final second."

## Prompt anatomy the site teaches (text + JSON)

Their canonical structure maps 1:1 onto our skeletons — slots in order:
**[Visuals]** style reference → scene/action prose → composition → motion →
angle → lighting → technical lens · **[Dialogue/Audio]** line + delivery +
room tone + explicit `NO MUSIC`. The JSON variant adds `global_parameters`,
a `global_negative_prompt` array, and per-scene `camera{composition, motion,
angle}` + `dialogue{text, emotion, voice_style, timing_trigger}` — same shape
as Veo's JSON mode (see visual-skills `veo.md`).

## More on the site (not ingested — trend-of-the-month recipes)

Prompt Library one-off trend prompts, fetch on demand:
`the-last-hold-video-trend-prompt`, `mechanical-toys-{car,zodiac,dinosaur,emperor-scarab}-prompts`,
`why-you-so-obsessed-with-me-meta-prompt`, `lacoste-crocodile-seedance-2-prompt`,
`morning-rush-seedance-2-prompt`, `volleyball-freeze-frame-seedance-2-prompt`,
`phone-catch-seedance-2-0-prompt`, `gender-swap-image-and-video-prompts`,
`technical-portrait-poses-prompts`, `character-actor-catwalk`,
`border-break-video-master-prompt`, `song-genres-and-subgenres-prompts`,
`elevenlabs-audio-tags-list` — all under `https://aishotstudio.com/<slug>/`.

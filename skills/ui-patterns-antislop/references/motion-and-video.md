# Motion Graphics and Programmatic Video Antislop

Load this reference when authoring, modifying, or critiquing motion graphics, programmatic video (Remotion, HTML5/Canvas, SVG animation), interactive showreels, or multi-scene animation choreography. Apply these rules alongside the core catalog in `../SKILL.md`.

## Governing Rule: Motivated, Connected Motion

Every motion choice must connect to an element already on screen, communicate a state change, or advance the story from one beat to the next. If an effect or transition does not come from something and lead somewhere, cut it.

## VFX and Ornament

| Avoid | What to do instead | Narrow exception |
| --- | --- | --- |
| **Unmotivated VFX filler** (particle bursts, shockwave rings, lens flares, neon glows, RGB chromatic-aberration splits, gratuitous camera shake, 3D grid floors, flashing backgrounds) | Drive visual interest through crisp typography, deliberate staging, scale contrast, and clean shape or UI transformations tied to the subject. | Briefs whose explicit subject is retro VHS/CRT glitch, gaming VFX, or audio-reactive visuals. |
| **Persistent corner HUD chrome** (brand watermarks, fake timecodes, frame counters like `02 / SPEAK`, BPM/FPS readouts, or tactical corner brackets pinned to frame edges) | Keep edges clean so the viewer looks at the subject. Show labels or counters only when they carry information the viewer actually needs for that beat. | Technical diagnostic overlays, telemetry recordings, or real debug exports. |
| **Disconnected motion** (floating ambient orbs, drifting shapes, or random background flares unrelated to foreground action) | Anchor every secondary movement to a foreground trigger (a click, a value change, a shape transforming into the next scene). | Subtle atmospheric motion explicitly directed by a brand film brief. |
| **Stock footage and generic UI-kit filler** (generic smiling office B-roll or untouched template cards masquerading as product proof) | Show real product screens, focused UI crops demonstrating one concrete interaction, or deliberate abstract geometry that explains the mechanism. | Explicitly supplied brand footage or real user recordings. |

## Transitions, Pacing, and Structure

| Avoid | What to do instead | Narrow exception |
| --- | --- | --- |
| **Lazy crossfades and blur-ins** (dissolving every shot into the next because no transition was designed) | Connect scenes through continuity: morph an existing shape, carry a shared anchor element across cuts, or use clean hard cuts timed to a clear beat. | Slow documentary or cinematic pacing where a deliberate dissolve signals passage of time. |
| **Dead time and unexplained holds** (static frozen frames lasting longer than ~1 second when nothing is changing and no dense text needs reading) | Keep visual momentum on every beat. Hold a frame only long enough for a viewer to read the headline or register the focal change. | Deliberate dramatic pauses sized to spoken narration or reading time for a dense diagram. |
| **Slide-deck video syndrome** (structuring video as static slides: corner counter, left-anchored headline over a flat card, stat slide, then logo + tagline + unclickable CTA button end card) | Direct the video as a continuous sequence where each beat visually causes the next. End cleanly on the product, mark, or URL rather than a fake clickable button. | Explicit animated slide exports requested by the user. |
| **Simultaneous everything** (firing every text block, card, and graphic at the exact same timestamp) | Sequence each beat with clear hierarchy: hook or visual trigger first, primary message second, supporting detail last, with outgoing text clearing before incoming text collides. | Tightly choreographed ensemble cuts where simultaneous arrival is the intended punch. |

## Curves, Physics, and Deterministic Builds

| Avoid | What to do instead | Narrow exception |
| --- | --- | --- |
| **Cartoonish bouncy or elastic easing** (exaggerated spring overshoot on UI panels, cards, or headlines) | Use sharp, controlled ease-out curves (quart/quint/expo) for UI elements. When using springs for physical motion, damp them tightly to a subtle overshoot at most. | Playful consumer/game brand briefs that explicitly call for elastic character motion. |
| **Mechanical constant speed and locked-phase loops** (`linear` easing on entrances/exits, or multiple ambient elements oscillating on the exact same period so everything moves in robotic unison) | Use acceleration and deceleration (`ease-out` / `ease-in-out` / damped springs) for transitions. When multiple organic elements loop, use non-divisible durations (e.g., `2.3s`, `3.1s`, `4.7s`) so phases do not visibly sync up. | Truly constant-speed physical motion (rotating gears, continuous scroll tracks, progress sweepers). |
| **Non-deterministic `Math.random()` in rendered animations** (random particle paths, jitter, or layouts that change on every render pass) | Compute every frame deterministically from time `t` (closed-form curves, pure `seek(t)` functions, or a seeded PRNG) so any frame reproduces identically on export. | Live generative art installations explicitly designed to vary per run. |
| **AI-generated video physics defects** (object impermanence across cuts, breathing/shimmering static walls or textures, boiling background crowds/foliage, weightless dream physics, sliding-foot gait errors, missing room tone, or lip-sync drift) | Reject or re-generate shots with broken persistence, shimmer, or physics; shorten cuts away from failure boundaries, or replace synthetic footage with clean 2D vector/UI capture. | None. |

## Motion and Video Audit

Before exporting or shipping an animation or programmatic video:

1. **Inspect key beat stills:** Render or step to one still per major beat (opening frame, mid-transition, peak state, end card) to verify composition, contrast, margins, and zero overlapping incoming/outgoing text.
2. **Check continuity and pacing:** Watch at real playback speed (and verify clean start-to-end continuity if looping). Cut any dead holds, lazy crossfades, corner HUD clutter, or VFX disconnected from on-screen elements.
3. **Verify determinism and smoothness:** Confirm programmatic renders compute purely from frame/time with no unseeded `Math.random()`, animate GPU-composited properties (`transform`, `opacity`, `clip-path`) instead of layout geometry, and honor `prefers-reduced-motion` on web surfaces.

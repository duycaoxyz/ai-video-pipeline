# Beat-Synced Editing and Kinetic Typography

Patterns for building crisp, deterministic launch films in code using HyperFrames.

## Style catalogue

Pick one clear visual format per film instead of mixing styles mid-cut:

| Style | Best for | Visual structure |
|---|---|---|
| `cinematic-drop` | Product launches and hype cuts | Atmospheric 4K stills and Wan motion building into a beat-synced drop |
| `kinetic-type` | Announcements and manifestos | Full-screen bold typography timed tightly to percussion hits |
| `anthem-line` | Brand stories | Minimalist single-line statements alternating with wide establishing shots |
| `then-and-now` | Transformation case studies | Paired before/after visual contrasts with crisp data overlays |
| `product-board` | Technical explainers | Pure HTML/CSS animated diagrams and real product UI captures (zero diffusion needed) |

## Seek-safe determinism rules

Because HyperFrames renders video by seeking frame-by-frame in headless Chrome:
- Drive all motion from a **single paused GSAP timeline** scrubbed to exact frame timestamps.
- Never rely on `requestAnimationFrame` wall-clock timers, CSS `transition`, or unseeded `Math.random()`.
- Preload self-hosted fonts and verify frame-accurate captures at key bar boundaries before launching a full 4K render.
- Run a final audio-mix pass (voiceover carve, music ducking, loudness normalization) before muxing the master MP4.

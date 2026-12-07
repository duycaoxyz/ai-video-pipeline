# AI Video Pipeline

Local 4K launch-film and media pipeline: HyperFrames HTML-to-video rendering, audio beat-grid alignment, local GPU Qwen-Image stills, FaceID likeness verification, photo restoration, and SeedVR2 4K upscaling.

## Sanitized Production CLIs (`bin/`)

- [`bin/video-beatmap`](bin/video-beatmap) — Audio beat-grid and bar-start extractor for frame-accurate cuts.
- [`bin/qwen-image`](bin/qwen-image) — Local ComfyUI Qwen-Image generator CLI.
- [`bin/face-check`](bin/face-check) — FaceID likeness verification gate for multi-scene consistency.
- [`bin/photo-restore`](bin/photo-restore) — Local GPU archival photo restoration and colorisation pipeline.
- [`bin/image-upscale`](bin/image-upscale) — Local SeedVR2 4K GPU upscaler CLI.

## Architecture Docs

- [Pipeline Architecture](docs/pipeline-architecture.md)
- [Beat-Synced Editing](docs/beat-synced-editing.md)
- [Image Composition Rules](docs/image-composition-rules.md)

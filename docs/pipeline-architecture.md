# Pipeline Architecture and GPU Discipline

How to run diffusion stills, video generation, 4K upscaling, and deterministic HTML compositing on 24 GB consumer GPUs without OOM crashes or slow cold starts.

## Six-stage production flow

1. **Brief and bar-by-bar storyboard:** Map every scene to exact musical bar boundaries before generating a single image.
2. **Beat grid extraction (`video-beatmap`):** Extract BPM, downbeats, and bar timestamps from the licensed music track into JSON so cuts land exactly on musical accents.
3. **Local stills (`Qwen-Image 2.1` / `MOSS-Image`):** Generate candidate frames on Card B ComfyUI, selecting clean compositions that obey strict diffusion guardrails.
4. **4K diffusion upscale (`SeedVR2 3B`):** Upscale every chosen still to native 4K before compositing so final masters never rely on blurry bicubic upscaling.
5. **Image-to-video motion (`Wan 2.2 I2V A14B`):** Animate hero stills on a single 24 GB card with 4-step fp8 acceleration.
6. **Deterministic HyperFrames cut:** Composite video clips, 4K stills, kinetic typography, and mixed audio in HTML/CSS using a single paused, seek-safe GSAP timeline, then render frame-by-frame at `3840x2160`.

## Bare-metal GPU rules

- **Never overlap stills and video on one card:** Queue every ComfyUI job through a serialized GPU job runner (`gpu job`) so VRAM never contends.
- **Stage venvs and weights on local SSD:** Moving ComfyUI's Python venv and hot weights from NAS (107 MB/s) to a local USB4 SSD (944 MB/s) cut cold startup from 13+ minutes to ~2 minutes.
- **Keep `brand.json` separate from templates:** Never hard-code company colors, fonts, or logos into scene HTML. Inject them from a single `brand.json` file so one motion template serves any product cleanly.

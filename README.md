# AI Video Pipeline

End-to-end architecture for producing music-driven 4K launch films, explainers, and kinetic-type reels using local GPUs and deterministic HTML-to-video rendering (HyperFrames + ComfyUI).

## Pipeline overview

```text
Brief + Brand JSON -> Beat Grid -> Local GPU Stills -> 4K Upscale -> Motion Clips -> HyperFrames Cut -> 4K Master
```

Every stage is brand-agnostic (brand colors, fonts, and marks inject through `brand.json`) and runs on owned AMD RX 7900 XTX GPUs with zero cloud video API lock-in.

## Guides

| Guide | What it covers |
|---|---|
| [Pipeline Architecture](docs/pipeline-architecture.md) | 6-stage build contract, single-card VRAM scheduling, T7 venv acceleration, deterministic 4K rendering |
| [Image Composition Rules](docs/image-composition-rules.md) | Prompt guardrails for local diffusion (`Qwen-Image 2.1`, `MOSS-Image`), ArcFace face-consistency gating, private 4K photo restoration |
| [Beat-Synced Editing and Kinetic Type](docs/beat-synced-editing.md) | Bar-aligned timelines, style catalogue, brand-agnostic typography kits, and frame review loops |

## Local GPU model stack

- **Stills:** `Qwen-Image 2.1` (Q6_K + Viggle 6-step turbo LoRA) and `MOSS-Image` (5B DiT int8, 32 s at 1024x1024).
- **4K upscaling:** `SeedVR2 3B` (fp16, 14 to 22.5 GB VRAM) for native 4K stills and motion frames.
- **Image-to-video motion:** `Wan 2.2 I2V A14B` (fp8 + lightx2v 4-step, single 24 GB card).
- **Audio and voice:** `ACE-Step` (MIT songs/stems), `Kokoro-82M` (54-voice TTS), `Qwen3-TTS` / `Chatterbox` (voice cloning), and `Whisper large-v3-turbo` (local captions).
- **Compositing:** HyperFrames (HTML/CSS + seek-safe GSAP timelines rendered frame-by-frame to 4K MP4).

## Related repos

- [sovereign-ai-stack](https://github.com/duycaoxyz/sovereign-ai-stack): Bare-metal GPU serving and Proxmox container architecture.
- [ai-deployment-playbook](https://github.com/duycaoxyz/ai-deployment-playbook): Design, writing, and QA standards.
- [ai-growth-ops](https://github.com/duycaoxyz/ai-growth-ops): Multi-channel AI sales and CRM automation.

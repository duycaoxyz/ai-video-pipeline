# Diffusion Image Composition and Likeness Rules

Practical prompt and QA guardrails that prevent the most common failure modes in local diffusion models (`Qwen-Image 2.1`, `MOSS-Image`, `Wan 2.2`).

## Composition bans (every prompt)

Local diffusion models break down predictably on six visual patterns. Keep all six out of prompts:

1. **No mirrors or reflections:** Reflected geometry and faces diverge from the primary subject.
2. **No readable text or logos:** Overlay real typography and vector logos later in HyperFrames HTML where text renders pixel-sharp at 4K.
3. **No screens or phone UI previews:** Never ask a diffusion model to draw software UI; capture real product screenshots with headless Chrome instead.
4. **No photos-within-photos:** Framed pictures in the background produce distorted mini-faces.
5. **No tangled hands or multi-person hand contact:** Keep hand poses simple and uncluttered.
6. **Never two copies of the same person:** Avoid split-screen or reflection prompts featuring the same subject twice.

## Face-consistent photo series

When generating multi-scene galleries of one subject (only with explicit written consent):
- Run edit/reference mode (`Qwen-Image 2.1` edit + head-swap LoRA where needed).
- Gate every rendered frame automatically against **ArcFace (`insightface`)** face embeddings on local GPU; reject and regenerate any frame below the similarity threshold before review.

## Private 4K photo restoration chain

For restoring old, scratched, blurry, or monochrome scans completely offline (zero cloud uploads, <= 12.7 GB peak VRAM):
- Inpainting scratches and tears: `LaMa`
- Denoising and deblurring: `SCUNet` + `NAFNet`
- Face restoration: `CodeFormer` + `GFPGAN`
- Optional monochrome colorization: `DDColor`
- Final 4K upscale: `SeedVR2 3B`

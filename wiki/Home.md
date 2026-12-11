# MooshieUI Wiki

MooshieUI is a beginner-friendly interface for image, video, music and 3D generation through [ComfyUI](https://github.com/comfyanonymous/ComfyUI), with optional image generation through the NovelAI API using your own key. It hides node-graph complexity behind a guided UI. It runs two ways:

- **Desktop app** via Tauri (Windows, Linux and Apple Silicon macOS releases)
- **Browser/server mode** via a built-in web server (LAN/Docker friendly, mobile UI included)

## Start here

- [[Installation]] - one-click setup, Docker, remote ComfyUI, macOS
- [[Generation Basics]] - image modes, pause/continue, queue, dimensions and sampling controls
- [[Prompting Guide]] - Prompt Chunks, random syntax, Style Creator, Artist Styles, scheduling and autocomplete
- [[Anima Prompting]] - tag order, quality and score tags, @artists and the Turbo, Aesthetic and Base versions, from the official model card
- [[NovelAI Prompting]] - special tags, emphasis, multi-character and text prompts for V5 and V4.5, from NovelAI's official docs
- [[Prompt Assistant]] - write, edit or polish prompts with a local or external LLM

## Features by area

- [[NovelAI Backend]] - personal API keys, characters/references, face detailing, Director Tools, Enhance and Anlas estimates
- [[Video Generation]] - MiniMax H3, LTX-2.5, Wan 2.2, PAN 2 and Comfy Cloud video, shot timeline, player and export
- [[Music Generation]] - YuE2, ACE-Step 1.5, MiniMax Music 3 and Comfy Cloud songs, lyric writing, playlists and playback
- [[Anime Scenes]] - voiced, lip-synced character clips through ElevenLabs and fal.ai with your own keys
- [[Comic Pages]] - multi-page comic and doujin builder with Grid/Freeform layouts, continuity checks and CBZ/PDF export
- [[Image to 3D]] (experimental) - turn one image into a textured mesh (Pixal3D) or a Gaussian splat (Idol)
- [[Image Edit Mode]] - Qwen Image Edit/Edit Plus, Flux.1 Kontext, FLUX 3 Klein, HiDream-O1, Ming-Image 0.2 and Anima ReStyler
- [[Upscaling and Face Fix]] - tiled diffusion upscaling, guidance nodes, face detailer
- [[ControlNet and Style Transfer]] - structural guidance, style reference and txt2img guide image
- [[Inpainting and the Canvas Editor]] - multi-layer canvas, SAM3 Magic Select, mask painting, staging strip
- [[Compare Grid]] - XYZ-style parameter sweeps with stitched output
- [[Image Comparison]] - A/B viewer with slider, fade, difference and side-by-side modes
- [[Models and the Model Hub]] - smart model detection, custom categories, CivitAI/Hugging Face browser, model manager
- [[Gallery and Metadata]] - image/video saving, CLIP semantic search, 2D image map, PNG/JXL/WebP and NovelAI metadata, drag-drop remix
- [[Image Tagger]] - dedicated Tagger tab with WD v3, PixAI v0.9/v1.0, Animetimm, Camie v2, OppaiOracle, Kaloscope 3.0 and batch export
- [[Server, LAN and Multi-User]] - hosting MooshieUI for phones and other machines, roles and auth
- [[Settings and Accessibility]] - categorized Settings, themes, notifications, retention, 12 languages and accessibility
- [[AI Assistants and MCP]] - let Claude, Cursor and other assistants generate through the opt-in MCP server
- [[FAQ]]
- [[Contributing]] and [[Project Scope]]

## Notes on this wiki

Each page says which version a feature arrived in where that matters. Controls and supported workflows depend on the selected backend and model. NovelAI provides txt2img, img2img and inpainting; Image Edit, video, music, Image to 3D and pause/continue use ComfyUI; Anime Scenes uses cloud providers only. Apple Silicon DMGs ship with every release since v2.3.9 and are user-tested rather than fully qualified on hardware.

For technical references see the [documentation index](https://github.com/Mooshieblob1/MooshieUI/blob/main/docs/README.md). Contributor/build instructions live in [CONTRIBUTING.md](https://github.com/Mooshieblob1/MooshieUI/blob/main/.github/CONTRIBUTING.md) and [push-instructions.md](https://github.com/Mooshieblob1/MooshieUI/blob/main/docs/push-instructions.md); version history lives in [CHANGELOG.md](https://github.com/Mooshieblob1/MooshieUI/blob/main/CHANGELOG.md).

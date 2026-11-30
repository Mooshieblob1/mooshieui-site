# Image Tagger

MooshieUI includes a dedicated **Tagger** tab (**Image Tagger**) in primary navigation on desktop, mobile and browser mode for extracting Danbooru-style tags and artist matches locally. You can also send any gallery or preview image straight to it with **Open in Tagger**.

> Note: Added in `v2.4.17`.

## Built-in models

Open the **Model** selector to choose from 15 built-in taggers across four groups, plus any **Custom** WD v3 ONNX models configured in Settings. Recommended entries are marked with **Rec** / **Recommended**.

| Group | Models | Runtime | Notes |
|---|---|---|---|
| **WD / PixAI** | **WD EVA02 Large v3** (`wd-eva02-large-tagger-v3`, default), **WD ViT Large v3**, **WD SwinV2 v3**, **WD ConvNeXt v3**, **WD ViT v3**, **PixAI v0.9**, **PixAI v1.0** | **ONNX** | Zero-setup native ONNX Runtime; **PixAI v1.0** covers 30,877 tags across six categories |
| **WD / PixAI** | **EVA02 Canary (2026)** | **PyTorch** | Uses safetensors + `timm` in the managed ComfyUI **PyTorch venv** |
| **Animetimm** | **Animetimm MobileNetV4**, **Animetimm SwinV2 Base**, **Animetimm CAFormer B36**, **Animetimm EVA02 Large** | **ONNX** | dbv4 ONNX taggers ranging from fast MobileNetV4 to high-accuracy EVA02 Large |
| **Animetimm** | **Animetimm ConvNeXtV2 Huge** | **PyTorch** | Flagship dbv4 tagger via the managed ComfyUI **PyTorch venv** |
| **Camie v2** | **Camie v2** | **ONNX** | 70,527 Danbooru tags with multi-head predictions |
| **OppaiOracle** | **OppaiOracle X1.1** | **ONNX** | Aspect-preserving experimental ViT (~15k tags); tagged **Edu Only** (Educational Use Only, non-commercial, attribution required) |
| **Custom** | User-supplied WD v3 ONNX models | **ONNX** | Configure local folders in Settings |

Models download automatically on first use (or manually via **Download model**). Use **Unload Models** at any time to free RAM and VRAM across both ONNX sessions and the PyTorch worker; the PyTorch worker also unloads GPU weights automatically after 180 seconds idle.

For **PyTorch** (`safetensors`) models, MooshieUI shows **PyTorch venv** status (`GPU active` or `CPU mode`). If `timm` is missing from the ComfyUI venv, click **Install timm** directly in the picker.

## Input and batch queue

Add one or many images via:

- Drag and drop onto the drop zone
- **Add Images** file picker
- Clipboard paste
- **From Gallery** modal (multi-select from your gallery, or **Open in Tagger** from gallery tile context menus and the lightbox)

Click **Tag Image** to process the selected item, or **Tag All (N)** to run through the entire batch queue. Use **Clear** to reset the queue.

## Thresholds and Output Format

- **Simple** / **Advanced** thresholds: adjust a single **All** threshold in **Simple** mode, or fine-tune per-category sliders (**General**, **Character**, **Copyright**, **Artist**, **Meta**, **Rating**) in **Advanced** mode without re-running inference.
- **Keep my thresholds**: keeps your current slider values when switching models instead of loading that model's defaults.
- **Output Format**:
  - **Booru format**: space-separated tags with underscores, omitting ratings and confidence weights.
  - **Remove underscores**: replaces underscores with spaces.
  - **Escape parentheses ()**: escapes `(` and `)` for prompt syntax.
  - **Include confidence scores**: appends `(tag:score)` weights.
  - **Randomize order**: shuffles tag order in the output box.
  - **Max tags**: caps total output tags (`0` for unlimited).
  - **Whitelist** / **Blacklist**: comma-separated tags always prepended or excluded. Click any tag pill in the results to toggle or blacklist it interactively.

## Artist similarity and export

- **Artist Similarity (Kaloscope 3.0)**: enable **Auto-detect artists (Kaloscope)** to run Kaloscope 3.0 automatically on every tagger pass, or click **Find Artists** on any queued image. Displays top matching artists with Safebooru/Danbooru post counts, hover previews, external links and one-click whitelist controls.
- **Send to prompts**: send or append tags directly to the Generate page with **Send to Positive**, **Append Positive**, or **Send to Negative**, or generate a natural-language caption alongside tags.
- **Save PNG** / **Export .zip**: save the active image as a PNG with embedded NovelAI-compatible tag chunks, or export a `.zip` of `.txt` caption files for every tagged item in the batch queue.

# Models and the Model Hub

## Smart model detection and architecture presets

MooshieUI recognizes a broad set of model architectures and auto-applies an optimal sampler, scheduler, steps, CFG, and resolution for each. Families include (among others): SD 1.5, SD 2.x, SDXL, Illustrious/NoobAI, Pony Diffusion, SD3/SD3.5, the Flux family (Flux.1 Dev/Schnell/Krea, Flux 2 Klein variants and FLUX 3 Image Klein), MOSS-Image, Chroma, Z-Image, Wan, Qwen, Krea 2, Ideogram 4 (Flux2 VAE path), AuraFlow, PixArt, HunyuanDiT, Stable Cascade, Kolors, Ming-Image 0.1 / 0.2, HiDream-O1 (Base & Dev), Anima (COSMOS), Mugen (SDXL + Flux2 VAE), Nanosaur (1.2B DiT), and SenseNova U1.6 (8B MoT).

The instruction-editing families (Qwen Image Edit, Qwen Image Edit Plus, Flux.1 Kontext, Flux.2 Klein, FLUX 3 Klein, MiniMax-H3-Image, MOSS-Image, Ming-Image Design (0.1 & 0.2), HiDream-O1, and SenseNova U1.6) are detected too, and unlock [[Image Edit Mode]] when loaded.

Behavior worth knowing:

- **Accelerated models** (turbo, lightning, lcm, hyper in the name) get reduced steps and lower CFG automatically.
- **Rectified flow** models inject the correct ModelSampling node with architecture-specific shift values.
- **FluxGuidance** is injected for Flux Dev; Flux Schnell is detected and skipped.
- **Hash-based identification** - models are recognized by SHA256 hash (CivitAI AutoV2), so renamed files still resolve.
- **Transparent backgrounds** - images with a real alpha channel (for example from NovelAI V5 Transparent BG) are saved with their transparency instead of being made opaque.
- **Structural identification** - MooshieUI inspects the safetensors tensor keys and identifies the architecture from the weights themselves, and when those weights clearly disagree with the filename the weights win (so an SDXL model misnamed like a Flux one is still classified as SDXL). Anima (COSMOS), Cosmos Predict2, Wan 2.1, Flux, Qwen-Image, SD3, SDXL, and SD 1.5 are all recognized this way, whatever the file is named, so an Anima fine-tune renamed without an `anima`/`yume` token (for example PerfectDeliberate) or a quantized FP8 build is still classified as the Anima family. An Anima fine-tune that ships its own text encoder named after the model (for example `name_txt.safetensors` beside `name.safetensors`) gets that encoder picked automatically. This matters twice over: it selects the matching text encoder for split models, and it routes ControlNet through the Anima LLLite path where that is required. See [[ControlNet and Style Transfer]].

## Availability on the connected server

Generation pickers use filenames advertised by the connected ComfyUI server. Recommended entries distinguish **Available in ComfyUI**, **Downloaded locally, unavailable to ComfyUI**, and **Unavailable in ComfyUI**. A file on the desktop is not automatically available to a remote worker. Refresh after installing the required files on that server; selecting a missing remote model does not start a local download.

When the connection changes, previous server inventory and stale refresh results are discarded. Renamed or nested files resolve to an advertised server filename; ambiguous basenames remain separate choices.

## Misfiled models still load

ComfyUI's own loaders only accept files from their own folder, so a diffusion model (unet or DiT only) dropped into the checkpoints folder, or a full checkpoint sitting in diffusion models, used to fail at generation time. MooshieUI now reads the weights to tell which kind a file really is, switches to the matching loader without asking, and loads the file by its full path. For split-only models placed in `checkpoints`, MooshieUI also shows a warning banner with a one-click **Move to Diffusion Models** button to move the file into `diffusion_models` cleanly.

Quantized GGUF files are the exception, since their loader comes from a third-party node that takes no path. Keep those in the folder their category expects.

A component in the wrong picker is different, because it cannot be loaded as something else. Text encoders and VAEs on their own cannot generate images, so when one is picked as the model, MooshieUI shows a red error under the picker that names the file, says what it is, and says where it goes (for example under **Text Encoder** or **VAE**). The same check covers a text encoder or model picked under **VAE**, and a VAE or model picked under **Text Encoder**, and **Generate** stops with the same message instead of failing inside ComfyUI. Detection reads the file's tensor layout, GGUF text encoders included, so renaming a file does not change the result.

## Model information

Selecting a model shows what the file itself declares: the preview thumbnail stored inside it, plus **Date**, **Implementation**, **SHA256**, **Merged from**, **Preprocessor**, **Encoder layer** and **ModelSpec version** where the author filled them in. An architecture worked out from the weights rather than declared in the file is marked **inferred**. Anything else the file declares is listed under **Other ModelSpec fields**, so nothing a model author wrote is hidden.

## GGUF quantized models

`.gguf` diffusion models and text encoders generate like any other model, so you can run large architectures (Krea 2 and similar) on cards that cannot hold the full-precision weights.

- Turn on **Use Split Model Components**, then pick the `.gguf` file under **Diffusion Model**. Quantized encoders work the same way under **Text Encoder**, which lists files from both the `text_encoders/` and `clip/` folders.
- Routing is automatic. ComfyUI's core loaders cannot read `.gguf`, so MooshieUI sends those files to the ComfyUI-GGUF loaders instead. There is nothing to configure.
- The ComfyUI-GGUF nodes install during ComfyUI setup and are re-checked on every start, with a bundled compatibility patch for MiniMax H3 (video and image), newer 2026 architectures, and untagged native-keyed text-encoder GGUFs. If the install fails, ComfyUI still starts normally and only GGUF models are unavailable until it succeeds.
- Detection works on GGUF files too. The family now resolves from the GGUF header itself (its architecture field and tensor names) as well as the filename, sidecar metadata, and hash, so a renamed GGUF still lands on the right family; the accelerated variant and recommended encoder round out the preset. A file like `Krea-2-Turbo-Q5_K_S.gguf` gets the correct settings instead of falling back to unknown. Wulver (a Krea 2 fine-tune whose filenames carry no Krea marker) is also detected: files without `non_turbo` in the name are classified as Krea 2 Turbo, and `non_turbo` files get the standard Krea 2 defaults.

Put `.gguf` diffusion models in your diffusion models folder and quantized encoders in `text_encoders/`. The model manager (below) handles both categories.

## INT8-Fast quantized models

INT8 W8A8 and ConvRot builds (Flux 2, Flux 2 Klein, Z-Image, Chroma, Krea 2, Qwen-Image, Anima and Ideogram 4) need the ComfyUI-INT8-Fast loader rather than ComfyUI's core loader. It is NVIDIA-only.

- Turn on **Use Split Model Components**, pick the INT8 file under **Diffusion Model**, then turn on the **INT8-Fast loader** toggle. **Enable ConvRot** underneath is on by default and should stay on for ConvRot files.
- The node pack is not installed by default. The toggle shows **Install ComfyUI-INT8-Fast** the first time; installing restarts ComfyUI.
- If a filename looks like an INT8 or ConvRot build while the toggle is off, MooshieUI points this out under the model picker. A generation that fails with `unknown quantization format for layer` is the same problem.
- The toggle is disabled (greyed out) when the selected diffusion model is a `.gguf` file. The tooltip reads "Not available for .gguf models (already optimized)" to explain why. Use the GGUF loaders for those files instead.

## FLUX 3 Image Klein

FLUX 3 Image Klein comes as a distilled model and a Base model. Both are detected from BFL and community file names, CivitAI base model names and the file's own tensors, so a renamed file still gets the right preset: 16 steps at CFG 1 for distilled, 50 steps at CFG 3.5 for Base, Euler on simple. Klein needs the Qwen3-VL 4B text encoder (the same one Krea 2 uses) and the Flux 2 VAE. If either is missing it downloads on its own, and generating with a different encoder or VAE stops with a message naming the right one. Klein also works in [[Image Edit Mode]] with up to 10 references. It needs ComfyUI v0.41.0 or newer.

The Model Hub quick links include **FLUX 3 Klein INT8 (HF access)** and **FLUX 3 Klein Base INT8 (HF access)**. These come from BFL's gated Hugging Face repo, so they need a Hugging Face token from an account that has accepted the FLUX license. ComfyUI loads these INT8 ConvRot files itself, so leave the INT8-Fast loader off for FLUX 3.

## MiniMax-H3-Image

MiniMax-H3-Image is the 33B MiniMax H3 image model. Txt2img and Image Edit (up to 16 references) share one checkpoint. It uses the same Qwen3-VL-32B text encoder as the H3 video model, so a copy already downloaded for video is reused automatically.

- **Default preset**: 6 steps at CFG 1, using the model's own sigma grid.
- **pDMD 2-step mode**: a separate LoRA (`minimax_h3_pdmd_2nfe_comfyui.safetensors`, available via a Model Hub quick-install entry) or a checkpoint with it merged in reduces generation to 2 steps. The model is detected as the pDMD family and the preset is applied automatically.
- **Resolution**: works best from 4 to 20 MP (native around 16 MP, 4096x4096). Batch size is always 1 (the model's own limit); larger batches run as sequential samplers.
- **Model Hub**: INT8 and W4A8 downloads are available.
- **License**: the MiniMax-H3-Image Community License. Written permission from MiniMax is needed above US$1M annual revenue or to offer it as a hosted service. A notice appears under the model picker when this model is selected.

## Qwen-Image 2.1 and Qwen-Image 2.1 Turbo

Qwen-Image 2.1 and Qwen-Image 2.1 Turbo are detected as a distinct architecture from Qwen-Image 1 (earlier releases misidentified them and they could not generate). Both use the right encoder and VAE automatically.

- **Qwen-Image 2.1** is detected from its tensor layout and the 2.1 marker in the filename.
- **Qwen-Image 2.1 Turbo** runs on its own 8-step schedule, which the preset applies automatically when the Turbo variant is detected.
- Both are available in [[Image Edit Mode]] with up to 10 references.
- Downloads are available from the Model Hub quick links.

## Architecture registry

From v2.4.0, model families are declared once in a registry that sets detection, the text encoder and VAE, extra model files, supported modes, sampling defaults and Model Hub downloads. A family on the registry downloads its missing encoder and VAE on its own and refuses a mode it cannot run with a message, instead of producing a broken image. The families below moved onto it in v2.4.0.

## Flux.2 Klein

Flux.2 Klein 4B and 9B, distilled and Base, run txt2img and [[Image Edit Mode]] with up to 10 reference images. Defaults follow ComfyUI's bundled Klein templates: 4 steps at CFG 1 for distilled, 20 steps at CFG 5 for Base. A Klein 9B KV file (`klein`, `9b` and `kv` in the name) also gets the KV cache. Klein is told apart from Flux.1 by its tensors, so a renamed file is no longer read as Flux.1. The Model Hub links BFL's FP8 files; the 9B repos are gated and need a Hugging Face token.

## Flux.1 and SD3 from split files

Split Flux.1 files (dev, schnell, Krea, Kontext) load T5-XXL and CLIP-L together, as ComfyUI does. Earlier releases loaded T5 alone, which degraded every image without an error. CLIP-L and the Flux VAE download when missing.

SD3 and SD3.5 split files load CLIP-L, CLIP-G and T5-XXL together, and Stability's own release files (`sd3_medium`, `sd3.5_large`, `sd3.5_medium`, `sd3.5_large_turbo`) work as they are. SD3.5 Large Turbo runs at 4 steps, CFG 1. The encoders download from Comfy-Org's ungated repo; the SD3 VAE is only in Stability's gated repos, so a GGUF model without one stops with a message pointing at its Model Hub entry.

## Stable Cascade

Stable Cascade generates with the official two-stage workflow: stage C at your settings, then stage B (10 steps, CFG 1.1) and stage A to decode. Txt2img, img2img, hires fix and face fix are supported. Stage B is the official all-in-one ComfyUI checkpoint, or a stage B UNet plus stage A; the model panel uses one you have or downloads the checkpoint (about 4.6 GB). ControlNet and pause/resume are not available for Cascade.

## Wan as an image model

Wan 2.1 (1.3B and 14B), Wan 2.2 A14B and Wan 2.2 TI2V 5B generate stills with the umT5 text encoder. Each gets its own VAE (TI2V 5B uses the 48-channel Wan 2.2 VAE), and Wan 2.2 A14B runs its high-noise and low-noise experts in turn.

## Kolors

Kolors runs through a loader node bundled with MooshieUI, so no third-party node pack is needed. It needs the Kolors UNet, the Kolors VAE and all shards of the ChatGLM3 text encoder; the Model Hub entry downloads the full set (about 17.8 GB). The tokenizer downloads once on first use. ControlNet is not available for Kolors.

## Ming-Image 0.1 and 0.2

inclusionAI's Ming-Image comes as 0.1 and 0.2 releases, each with two models:

- **Ming-Image Design**: txt2img, img2img, inpainting and [[Image Edit Mode]] with up to 8 references. Defaults are 12 steps at CFG 1 and 2048x2048, so the negative prompt box is hidden. A **Transparent background** checkbox under Dimensions asks for a cut-out, and the PNG keeps its transparency. Upscaling, face fix and segment detail drop the alpha channel. Ming-Image 0.2 Design pairs with the 0.2 Ling-mini 2.0 text encoder.
- **Ming-Image Layer**: a separate checkpoint that decomposes an image into transparent RGBA layers using its matching 0.1 or 0.2 Ling-mini 2.0 text encoder.

## MOSS-Image

OpenMOSS's MOSS-Image comes as MOSS-Image (SFT) and MOSS-Image Base, for txt2img, img2img and [[Image Edit Mode]]. Both are detected from Comfy-Org and community file names, CivitAI base model names and the file's own tensors; only a `base` marker in the name selects Base, since both share the same tensors. The preset follows Comfy-Org's templates: 25 steps at CFG 2.5, er_sde on simple, 1024x1024, with the negative prompt kept on. MOSS-Image needs the Qwen3.5 9B text encoder and the Flux 2 VAE. If either is missing it downloads on its own, and generating with a different encoder or VAE stops with a message naming the right one. It needs ComfyUI v0.43.0 or newer, which the managed ComfyUI uses from v2.3.34.

The Model Hub quick links include **MOSS-Image INT8**, **MOSS-Image Base INT8** and **Qwen3.5 9B W4A8 (MOSS-Image)**, from Comfy-Org's ungated repo. ComfyUI loads these INT8 files itself, so leave the INT8-Fast loader off for MOSS-Image.

## SenseNova U1.6

SenseNova U1.6 (8B MoT) runs txt2img and [[Image Edit Mode]] (up to 16 reference images) through ComfyUI v0.46.0+ core nodes without external encoders or extra node packs. All-in-one INT8 (~17.6 GB) and BF16 (~35.1 GB) checkpoints are available in the Model Hub (defaults: 50 steps, CFG 4, euler/simple, 2048x2048). Turn on **Self-correction** under Dimension controls to review the generated output and refine text or layout mistakes across up to five passes.

## HiDream-O1

HiDream-O1 (8B Pixel-level Unified Transformer) runs txt2img and [[Image Edit Mode]] (up to 10 reference images) natively through ComfyUI v0.45.0+ checkpoints (`EmptyHiDreamO1LatentImage` and `HiDreamO1ReferenceImages`) with no separate text encoder or VAE download:

- **HiDream-O1 Dev**: defaults to 20 steps, CFG 1, `euler` / `simple`, 2048x2048.
- **HiDream-O1 Base**: defaults to 30 steps, CFG 4, `euler` / `simple`, 2048x2048.
- Recommended FP8 (~8.1 GB) and BF16 (~16.4 GB) downloads appear in the Model Hub.

## PixArt Sigma and PixArt Alpha

Both models now generate (earlier releases detected them but could not generate). They always load split: the DiT through the diffusion model loader and the T5-XXL text encoder through the text encoder picker. No custom nodes are needed; ComfyUI's core loaders handle both the original `.pth` keys and diffusers safetensors format.

- **Text encoder**: T5 v1.1 XXL (`t5xxl_fp16` or `t5xxl_fp8_e4m3fn`). MooshieUI downloads the FP8 version automatically when it is missing.
- **VAE**: PixArt Sigma uses the SDXL VAE (`sdxl_vae.safetensors`); PixArt Alpha uses the SD 1.5 VAE. Both download automatically when missing.
- **Preset**: 20 steps, CFG 4.5, DPM++ 2M sampler, normal scheduler, 1024x1024.
- **Detection**: Sigma and Alpha are told apart by their tensor structure (Sigma has no micro-conditioning weights; Alpha does), so renaming a file does not confuse them.
- **Prompt style**: natural language (full sentences, not tags).

## Krea 2 uncensored mode

Krea 2 reads your prompt through Qwen3-VL-4B, a chat model trained to refuse some requests, and its TextFusion layers (which turn that encoder output into conditioning for the image model) learned to tone those concepts down. Things can come out weakened or missing, and not only NSFW ones. When a Krea 2 model is selected, an **Uncensored mode** panel appears under the **Text Encoder** picker.

- Uncensored mode combines two fixes for the two stages: an abliterated (Heretic) copy of the same encoder at the same fp8 precision (DreamFast/Qwen3-VL-4b-Heretic-ComfyUI), and Capitan01R's TextFusion refusal-reduction LoRA (v2.0 full rank) at strength 1.0.
- **Download and turn on** fetches whatever is missing (about 7.4 GB for both) and switches the mode on when the downloads finish. If you set up the uncensored encoder in v2.3.16, the panel shows **Finish setup** to add the LoRA (2.6 GB). You also get a one-time notification with a **Download and turn on** button that does the same; download progress shows in the download banner.
- **Turn on** and **Turn off** switch between uncensored mode and the standard encoder. The panel shows **Active** while it is on. The choice is remembered across models and restarts, and picking an encoder by hand in the **Text Encoder** picker updates it too.
- The LoRA is applied automatically to Krea 2 generations only and does not appear in your LoRA list, so it never carries over to another model family. It is skipped if you already have a version of it enabled yourself, and it is recorded in the image metadata.
- It cannot add concepts the image model itself never learned. If something still does not appear in uncensored mode, the limit is in Krea 2's own training.

## Recommended models (auto-download)

In managed local mode, a few curated checkpoints can auto-download on selection with a live progress bar and file size, including a NoobAI/Illustrious checkpoint Anima Base v1.0 (~5.6 GB), and Anima Turbo and Aesthetic v1.1. The exact recommended list evolves between releases, so treat the in-app list as the source of truth.

## Model Hub (CivitAI / HuggingFace browser)

Browse and download models from inside the app:

- Filter by type (Checkpoint, LoRA, ControlNet, Upscaler, VAE, Textual Inversion, Text Encoder, Model Patches), sort (Highest Rated, Most Downloaded, Newest), time period, architecture, and file format (SafeTensor, PickleTensor, GGUF, Diffusers, CoreML, ONNX, Other).
- Add a CivitAI API key for gated content.
- **Open on CivitAI** opens the model's page. Mature models open on civitai.red, where CivitAI serves them; pasted civitai.red model links work too.
- One-click download routes the file to the correct folder with a real-time progress bar. When a remote or Colab worker is configured, use the **Target GPU** selector (**Local (this PC)** by default) to download directly onto that worker instead of local disk.

Switch the source from **CivitAI** to **Hugging Face** to browse repositories live inside the app:

- Use **Browse Popular**, **Search** (by query or pasted `owner/repo` / URL), or **Inspect Repo**, with sorting by **Downloads**, **Likes**, **Recent**, or **Trending**.
- Open any repository to switch **Revision**, toggle between **List** and **Folder Tree** views, filter **Model files only**, and pick files with **Select missing** and **Download Selected**.
- Pre-download SHA-256 deduplication marks already-present files as **Installed (hash match)** and skips re-downloading identical files across categories.
- Add an **HF Token** in the Hugging Face modal (or in **Settings > Hugging Face**) for gated repositories, after accepting the model license via **Accept on Hugging Face**.

Switch the source to **Direct URL** to install from any legal direct model link (Hugging Face, a mirror, a private host). Paste the **Model URL**, confirm the **Filename**, and choose where it lands under **Category**: Checkpoint, Diffusion Model, LoRA, Upscaler, VAE, ControlNet, Textual Inversion, or Text Encoder. Diffusion Model is the right home for a bare DiT checkpoint that carries no built-in text encoder. Hugging Face links must be `/resolve/main/` file URLs, not model page URLs; the field tells you if you paste the wrong one. Quick links cover common downloads, including SDXL Base 1.0, the OmniSR upscalers, the Qwen3-VL 4B FP8 encoder that Krea 2 uses, and Krea 2 - Wulver v0.5 FP8 (Turbo).

## CivitAI-enriched galleries

The bottom-panel LoRA and Checkpoint galleries auto-fetch CivitAI metadata (name, preview images, model ID) for your local files and cache it for 24 hours. Their CivitAI links open mature models on civitai.red. The LoRA gallery lets you set a thumbnail from a CivitAI image URL. Both support search and sort by name, date, or family, plus right-click actions. The sort dropdown also has **Folder** and **Tree** modes that group your LoRAs by their on-disk folders (Tree mirrors the Model Manager's collapsible folder view), handy when your LoRAs are organised into subfolders.

## Bulk CivitAI scan

Above the search bar in the LoRA gallery, a **Scan all models on CivitAI** button hashes every LoRA, checkpoint, diffusion model, and embedding in your library, queries CivitAI by hash, and writes a `.civitai.info` sidecar file next to each match. This populates the gallery thumbnails, names, and model IDs in one pass rather than waiting for them to be fetched on demand.

While the scan runs, a progress bar shows the current file being hashed ("Hashing filename...") and a "{current} / {total}" counter. A **Cancel** button stops the scan at any point (it drains to "Cancelling..." before halting). When complete, a summary line reports how many files were found on CivitAI, how many were not found, and how many were skipped.

Files that already have a cached `.civitai.info` sidecar are skipped by default. Once a scan has finished, the button label changes to **Re-scan all models**, which forces a fresh hash and lookup even for already-cached files. Use **Re-scan all models** if a model's CivitAI page was updated after your original scan. A **Dismiss** button closes the progress panel after the scan completes.

## Music checkpoints and bundles

Music has its own engine and model selectors on the **Music** page, supporting **YuE2** checkpoints (`ComfyUI/models/checkpoints`), **ACE-Step 1.5** all-in-one checkpoints or split diffusion models + text encoders + audio VAE, and local **MiniMax Music 3** diffusion + text encoder + audio VAE weights. Native covers also use **SheetSage2** (`models/audio_encoders`, 1.39 GB). See [[Music Generation]] for downloads and requirements.

## Custom model categories

Use **Categories** / **Manage Categories...** in the model picker, LoRA drawer, or Model Manager to create colored categories (10-color palette) and assign them to checkpoints, diffusion models, and LoRAs via **Set Categories**.

- Filter with **All**, **Uncategorized**, or any category pill, or type `@category` in model picker search and `<lora:` prompt autocomplete.
- In Model Manager, multi-select models with checkboxes (**Select all**, **Clear**) to bulk-assign categories. Categories are stored in user preferences and included in account backups.

## Model manager

In Settings you can manage local model files across categories (checkpoints, loras, vae, upscale, controlnet, embeddings, ultralytics, text encoders, diffusion models): search by filename, assign custom categories, delete files, move files between configured directories or to a different category (for example a checkpoint into your diffusion models folder), and see total disk usage per category.

Switch between **List** and **Tree** view: List is a flat, sorted list, while Tree groups files by the folders they're stored in so large collections mirror your actual on-disk folder structure. You can create folders (**New Folder**) and move models into them.

## Model requests (multi-user)

In hosted/multi-user deployments, non-admin users can request a model download by CivitAI URL. Admins and moderators see a pending/approved/denied queue and can approve (which starts the download) or deny with a reason. See [[Server, LAN and Multi-User]].

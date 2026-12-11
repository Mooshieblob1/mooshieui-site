# NovelAI Backend

MooshieUI can generate through NovelAI's image API as a second backend alongside ComfyUI. Paste an API key in Settings and four NovelAI models appear in the normal model dropdown. Selecting one switches the whole generation page over: the controls NovelAI does not have are hidden, and NovelAI's own controls take their place.

Generations run on NovelAI's servers and may spend Anlas depending on the request and your allowance. Gallery and comparison tools remain available; local upscaling and face detection need a running ComfyUI. Image Edit, video and sampling pause/continue are ComfyUI features.

## Setup

1. In NovelAI, open **User Settings, Account** and create a persistent API token.
2. In MooshieUI, open **Settings, NovelAI** and paste it into **API Key**, then **Save**.
3. The saved-key field stays blank and shows its configured status. **Clear** removes it. Personal account keys are encrypted; desktop/admin keys remain in the owner's app config and are accessible to trusted admins.

The same section shows your **Anlas** balance, whether an **Opus subscription** is active, and your remaining **Opus Generation Allowance** with the daily refill rate. V5 is not covered by Opus unlimited: its free generations come out of that allowance, so once it is empty a V5 generation costs real Anlas until it refills, and the cost badges say so. V4.5 and V4 keep the unconditional Opus discount inside the 1MP, 28-step window. **Refresh** re-checks with NovelAI. Turn on **Show Anlas above the generate button** to pin a compact version of that readout to the generation page.

**Saved keys:** under **Saved keys**, name a key and save it to keep several NovelAI accounts at hand. **Use** switches to a saved key and **x** forgets it; saving a key does not switch to it. With two or more saved, a small account picker appears on the Anlas line above Generate. Saved keys are kept in their own file, out of the app config, and the app only ever shows a name and the last four characters. Saved keys are for the owner; hosted accounts keep their single key.

**Paid-through date:** the account panel shows "Paid through" with the date and days left, from NovelAI's subscription data. For a renewing plan that is the next renewal; for a cancelled one it is the end date. The Anlas line shows the days left too, in amber for the last three days.

## Hosted accounts

On a shared server, regular users and moderators each add their own key in **Settings, NovelAI**. **Save** changes only that account's key, and **Clear** removes only that account's key. Without one, the NovelAI models are hidden and NovelAI requests fail without using the host's subscription.

Account keys are encrypted on the server and survive a restart. Deleting an account removes its key even when its gallery is kept. Moderators can manage shared settings but cannot read or replace the host's NovelAI key through those settings.

The desktop app, localhost connections, and admin-role accounts use the instance owner's key in the existing app config. Promoting an account to admin switches it to that owner key; demoting it restores use of its own saved key.

Server operators can supply `MOOSHIEUI_SECRET_KEY` as base64-encoded 32 bytes. Otherwise, MooshieUI creates `secrets.key` in its data directory. Keep that master key with a recoverable backup, or users must enter their NovelAI keys again. For hosted deployments, supply it through a secret store separate from the account-data volume.

## Models

Four entries join the model dropdown:

- **NovelAI V5 Full**
- **NovelAI V5 Curated**
- **NovelAI V4.5 Full**
- **NovelAI V4 Full**

The three Full models show an **18+** pill in the model picker. V5 Curated has none.

| Model | Character slots | Vibe Transfer | Precise Reference | Transparent BG |
|-------|-----------------|---------------|-------------------|----------------|
| V5 Full / Curated | 22 | Disabled in this release | Yes | Yes |
| V4.5 Full | 6 | Yes | Yes | No |
| V4 Full | 6 | Yes | No | No |

Per-character prompts, Vibe Transfer and Precise Reference are per-model capabilities. Where a model does not support one, the panel says so instead of letting you build a request that would be rejected.

Picking a NovelAI model applies NovelAI's recommended sampling defaults: 23 steps, guidance 7.0, Euler Ancestral, Karras, guidance rescale 0.

**Text in the image (V5).** On a V5 model, anything you put in quotes in the prompt is automatically formatted the way NovelAI's own site formats text to render, so `a sign saying "open"` works without extra syntax. Straight quotes, curly quotes and Japanese corner brackets are all recognised. If you write your own `Text:` line in the prompt, the automatic formatting stays out of the way. Prompts sent to NovelAI keep their line breaks, so a `Text:` line followed by the words to render on the next line reaches NovelAI as you typed it, and a blank line separates one rendered string from the next. Tags the app adds on its own, from a style preset, an active Artist Style, a Prompt Chunk or **Transparent BG**, are spliced in ahead of the `Text:` block, so nothing lands in the lettering.

**The `artist:` prefix is dropped on the way out.** Danbooru tags its posts with the bare artist name, so `artist:` is a search box filter the model was never trained on and it only spends tokens. MooshieUI strips it from the base prompt, the undesired content, and every character prompt and undesired content box before the request goes to NovelAI. It is only removed at the start of a tag, so `artist name`, `artist_name` and `subartist:` are left alone, and anything inside a `Text:` block is handed over byte for byte. Your prompt boxes and the metadata saved with the image keep exactly what you typed.

**V5 Curated inpainting** currently runs on V4.5 Curated's inpainting model, because V5 Curated's own is still training upstream. NovelAI's own client does the same.

## Characters

NovelAI keeps characters apart rather than blending them into one description. The **Characters** panel gives each one its own positive and negative box, so "one in a red coat, one in a blue coat" stays that way. When you have saved characters in the **Characters** tab, each box header also offers **Swap** to replace that slot directly from the searchable character picker (updating base gender count tags and syncing Precise References automatically).

**Position** decides who stands where. **Let NAI decide** leaves the placement to NovelAI. **Custom** turns on explicit positions and adds an **Edit positions** button, which opens a canvas drawn at the aspect ratio you have selected, with one numbered circle per enabled character. Drag a circle anywhere on it, or tab to one and nudge it with the arrow keys. Characters dropped on top of each other are flagged, because overlapping placements tend to come back as low quality results. The panel itself can be dragged wider, and a double-click resets its width.

V5 seats up to 22 characters; V4.5 and V4 stop at 6. The **Add** button disables at the cap and the panel states the number when you reach it.

Positioning is only honoured with two or more characters. With a single character, V5 centres the subject regardless of where the circle sits, and NovelAI's own site behaves the same way.

## Image references

Two reference types, and they cannot be combined. Adding to one clears the other.

- **Vibe Transfer** carries the mood, palette and style of a reference image into the result (V4 and V4.5 only). Add images via drag-and-drop, clipboard paste, file picker or **Gallery**. Each new image costs Anlas to encode, and the panel shows the amount before you commit. **Normalize strengths** scales multiple vibes so they add up to 1, matching the option in NovelAI's own client.
- **Precise Reference** (V4.5 and V5) copies a character, a style, both, or (on V5) an outfit with more control than Vibe Transfer. Attach up to 8 images via drag-and-drop, clipboard paste, file picker or **Gallery**, or send images directly using **Add to Precise Reference** from gallery cards, the lightbox toolbar, session images, live previews, Model Hub style previews (added as **Style**), or **Use as Precise Reference** in a character card's menu. Saved characters also support opt-in auto-attaching (`PR` pill on a card or **Use Precise Reference** in the card editor's **References** tab): clicking a character card's **PR** pill immediately activates that character's image(s) in **Precise Reference** and scrolls the panel into view on desktop so you can adjust mode, outfit, or strength right away (amber when active in the panel; click again to remove). When **PR** / **Use Precise Reference** is enabled, **Replace**, **Use**, **Insert as is**, **Swap**, and **Enhance** attach per-character dedicated reference images (or the card picture), keep panel mode/strength tweaks preserved, and stay synced when edited, toggled off, or removed. Non-**Style** references added manually, from gallery/imports, or persisted from earlier versions also match saved characters automatically (by exact image, visual similarity, or unambiguous character metadata), and each non-**Style** card includes a character selector (**No character linked** or pick a saved character) so PR badges name the linked character. Whenever Precise References are active, a bar above **Generate**, the **NovelAI** section header badge, prompt pills, matching NovelAI character boxes, Enhance headers/notices, and the bottom **Characters** tab badge show which character (or reference mode) is active and its `+Anlas` cost with one-click jump or removal; hovering over any **PR** pill opens a card listing each active target (and expands the **Characters** tab pill inline to name who PR is active on). Pick what to take from each (**Character**, **Style**, **Character and style**, or **Outfit** on V5), toggle individual entries on or off without removing them (disabled entries are neither sent nor billed and do not force High effort on V5 Full Medium), click a thumbnail to zoom (checkerboard backdrop shows transparency), export any reference as a PNG via **Export**, or press **Clear all**. Set **Strength** (`0` to `5` on V5, `0` to `1` on V4.5, with custom editable numbers). On V5, **Character** and **Character and style** add a **Prefer same outfit** checkbox, while **Fidelity** is V4.5 only. Reference images are fitted to NovelAI's encoder sizes before sending (three letterboxed canvas sizes on V4.5; aspect-ratio buckets cropped cleanly without black bars and keeping transparency on V5), so your output aspect ratio is unaffected. V5 inpainting and outpainting ignore Precise Reference for now without billing them. Each active Precise Reference costs 5 Anlas per image, even on Opus, and the cost estimate includes it.

### Isolating multiple character references (experimental)

Enable **Experimental: Multi-character Precise Reference isolation** under **Settings > Appearance** to show **Isolate character references (Experimental)** in the **Precise Reference** panel when targeting two or more characters (via **Character prompts** slots or linked characters). Choose an **Isolation strategy**:

- **Combined sheet (1-pass)**: stitches targeted character references onto one spatial layout reference so NovelAI reads each character by position. Costs a single 5 Anlas reference and works with batch generation and **Transparent BG**. Includes an interactive **Sheet layout** preview where you can drag characters to reposition them, drag the corner handle to adjust **Sheet size**, **Reset** to sync with **Character prompts** positions, and enable **Auto-cutout opaque references** (or click **Cut out BG**) to strip backgrounds with the local YOLO person segmentation model (`yolov8m-seg` / `yolov8s-seg` / `yolov8n-seg`).
- **Separate passes (img2img)**: generates the base composition without targeted character references, then repaints each character in an isolated NovelAI img2img pass to eliminate cross-character bleeding (single-image opaque `txt2img` only). **Character locator** chooses between **Auto detect (YOLO)** (local YOLO person segmentation with Hungarian matching) and **Coordinates (Voronoi)** (when non-default custom positions are enabled on at least two character slots). Configure **Repaint strength**, **Mask feather (px)**, **Crop padding**, and **Anlas Policy**.
- **Hybrid (sheet + img2img)**: combines the spatial combined sheet for the base pass with isolated per-character img2img passes afterwards.

## NovelAI options

The **NovelAI options** panel carries the settings that only exist on this backend:

- **Quality tags**: Standard, Light, or None. Appends NovelAI's own quality tags to the prompt the same way the official client does. Light is offered on V5 models only.
- **Undesired content preset**: Heavy, Light, Human focus, Furry focus, or None. The preset's tags are put ahead of your undesired content before sending. Both dropdowns list only what the selected model supports.
- **Effort**: **Medium** or **High**, shown for V5 Full only. Medium runs NovelAI's distilled V5 Full checkpoint, which NovelAI says costs about 40% fewer Anlas at comparable quality. It fixes 14 steps, Euler Ancestral and the Heavy undesired content preset; your own undesired content is not sent on Medium, so steer unwanted content with negative emphasis in the prompt instead (for example, `-3::hat::`). CFG rescale is also disabled on Medium. High is the default. Precise Reference requires **High** effort (the **Medium** button disables while references are active outside V5 inpainting/outpainting), and face-detail crops always run at High.
- **Variety+** (V4 and V4.5, including V5 Curated inpainting while it uses V4.5 Curated) adds variation to the first steps for livelier compositions.
- **Dynamic thresholding** reins in oversaturated color at high guidance.
- **Guidance rescale** and **Undesired content strength** (each with an info tooltip next to its label; ComfyUI-only **Smart Guidance** is hidden in **Sampler** while a NovelAI model is selected). Setting **Undesired content strength** to 0 mutes UC, higher values push harder against your prompt, and anything other than 1.00 costs 30 percent more Anlas, as noted in the panel.
- **Legacy undesired content** for matching older images.
- **Transparent BG** on V5 asks for a real alpha channel. Local post-processing and face detailing are skipped when it is enabled to avoid flattening transparency.

A token counter sits under each prompt box, showing the estimate against NovelAI's limit.

## Cost

The generate button shows an **estimated** Anlas cost before submission. Estimates are calculated by the app, not a billing quote from NovelAI. Check your refreshed balance/allowance for actual usage; face crops, vibe encoding and enhancement operations can add their own costs.

**Repeat warning:** if a request is identical to the last one sent (fixed seed, same settings), the first Generate click shows a warning and a second click sends it, so a duplicate never spends Anlas by accident.

## Queueing

NovelAI runs one image request per account at a time. In v2.3.36 and later MooshieUI sends queued NovelAI generations one after another per account, in queue order, so a batch no longer times out. A busy answer (429) is retried on its own after a short wait. Two different API keys still run side by side.

## Local post-processing

Upscaling runs on your own machine after NovelAI returns the image, so it costs no Anlas. Turn on **Local post-processing** in the NovelAI panel and pick a local **Checkpoint** when refining with nonzero denoise or running local face fixing. **SeedVR2** restoration and pure pixel upscales (`denoise = 0.00`) with no local face pass are checkpoint-free and run with no local model selected. Split-file models are handled: the panel names the text encoder and VAE it paired, or tells you which companion file is missing. Real PNG alpha channels (**Transparent BG** on V5) are preserved across both checkpoint-free upscales and ComfyUI refiner passes. See [[Upscaling and Face Fix]].

When using a local checkpoint, additional options appear under **Local post-processing**:

- **Custom refiner sampling**: overrides the model-derived Sampler, Scheduler, and CFG used by the refiner.
- **Refiner prompt**: sends the translated **Scene prompt (translated)**, **Quality tags only** (recommended for cross-style Anima/SDXL refiners), or **Custom** positive and negative prompts in ComfyUI syntax.
- **Refiner LoRAs**: attaches LoRAs exclusively to the local ComfyUI refiner pass.
- **Pass order**: chooses between **Local refine -> NovelAI faces** and **NovelAI faces -> Local refine** when both are active, plus **Save pre-face-detail image** to keep a pre-face copy in the gallery.
- **Batch support**: when `batch_size > 1`, each generated image in the batch runs through the local refine and face stages in order.

If the upscaler set in the Refiner is a recommended model that is not installed, it is downloaded automatically before generation starts. A non-recommended upscaler that is missing stops generation with a message naming the file. If the local pass is skipped or fails, a **Local refine skipped** or **Local refine failed** notification in the notification bell says why, and the original NovelAI image is kept. When a Krea 2 model is selected as the local refine checkpoint, the pass uses Krea 2 sampling: CFG 1, euler / simple for Turbo; CFG 4, er_sde / sgm_uniform for Raw.

On the live preview hover bar, clicking **Enhance** (or **Local Refine** when no API key is configured) opens the image action modal. Switching to the **Local Refine** tab runs a local upscale/refine pass on demand without spending Anlas.

## Face detailer

In NovelAI mode the Face Fix panel is replaced by **NovelAI Face Detailer**, its own panel with its own settings. Faces are found locally with a YOLO detector, which needs ComfyUI running with `ultralytics` installed; only the repaint goes out to NovelAI.

**Detailer Engine** picks who repaints each face:

- **NovelAI (matches style)** sends each face crop back to the same NovelAI model that drew the image, then blends it back smoothly into the original canvas.
- **Local checkpoint** uses the checkpoint from the Local post-processing panel (always free, painting faces in the local checkpoint's style).

On the NovelAI engine each face is a separate request. **Anlas Policy** controls its step limit: **Fit Opus size/step limits** keeps crops within 1 MP and caps steps at 28; **Allow paid crops** keeps the requested face steps. Crops use **Guide Size**, capped within 1024x1024 under either policy. Fitting the window is only covered when your account/model has an available free allowance. A plan without that allowance, or an exhausted V5 allowance, still incurs Anlas charges, and the panel warns you.

Key controls in **NovelAI Face Detailer**:

- **Use segmentation mask**: composites repainted faces using the YOLO segmentation mask (with a soft ellipse fallback on bbox detectors) instead of a square feather box.
- **Match crop color**: aligns the repainted face crop's RGB mean and standard deviation to the original border ring before blending.
- **Skip large faces**: skips faces whose unpadded box covers at least the selected fraction of the image's short side (`Off` to `60%`) so sharp close-up portraits are left untouched.
- **Face Prompt**: **Auto** merges identity tags from the matching character prompt (or scene prompt) with tags read off the crop by any installed local tagger model (with a compact status and one-click **Download** button right in the panel; when no tagger is installed, it shows **No tagger installed (using prompt tags only)** and runs from prompt tags alone), **Generic** uses quality tags only, and **Custom** uses your own text. Multi-character scenes without **Custom** positions assign characters to detected faces via Hungarian matching and merge that character's undesired content into the crop negative prompt.
- **Repaint mode**: **img2img (crop)** repaints the padded face crop normally; **Masked inpaint** sends an 8x8 latent-quantized binary face mask to NovelAI's inpainting endpoint (automatically falling back to `img2img` on V5 Curated while it uses V4.5 Curated for inpainting).
- **Face effort** and **Disable Variety+ on crops**: toggle **High** vs **Medium** effort on supported models and keep Variety+ off on face crops (V4 and V4.5) for stable eyes and mouths.
- **Keep character reference**: keeps active Character Precise References on face crops (costume/style-only refs and vibes are always stripped).

**Steps** in the face detailer follows the main Steps setting. Changing the detailer slider gives it a separate value until you next change the main Steps setting. New settings start with **Confidence** at 0.4 and **Strength** at 0.5. Results stream crop previews and step progress, splice original NovelAI PNG text chunks plus post-processing metadata back in, and keep completed faces in partial results if a later crop fails.

### Refiner order and oversized faces

With the local refiner enabled, the default order is **Local refine -> NovelAI faces** (switchable via **Pass order** to **NovelAI faces -> Local refine**). The refiner releases its GPU worker before YOLO detection and NovelAI face requests run, and saves a pre-face copy if **Save pre-face-detail image** is enabled.

Each detected face uses **one crop request**. Crops wider or taller than 1024 px are downscaled to fit within **1024x1024**, repainted, then resized back and blended into the original face area. The final image keeps its original dimensions. Aspect ratio is maintained subject to NovelAI's 64 px request grid. **Guide Size** controls the working resolution up to 1024x1024.

## Director Tools

Director Tools run one of NovelAI's image passes over a picture you already have. Cost follows the size of the source image, not the tool you pick. Opus covers one image of 1MP or under; a larger or upscaled source costs Anlas on every plan (around 30 at 2MP, 60 at 3MP). **Background Removal is never covered and costs about three times as much.**

| Tool | What it does |
|------|--------------|
| **Background Removal** | Cuts the subject out onto transparency |
| **Line Art** | Reduces the image to clean line work |
| **Sketch** | Redraws it as a rough sketch |
| **Colorize** | Adds color to line art or a sketch |
| **Change Emotion** | Changes the expression on a face |
| **Declutter** | Removes text, panels and other clutter |

Open the modal from any image you already have: right-click a session output, right-click the live preview once a generation has finished, right-click a gallery image, or use the **Director Tools** button in the gallery (a labelled button in details view, a **DT** button on hover in grid view). Opening a gallery image full size gives you a **Director Tools** button in the lightbox toolbar as well. Every entry only appears while a NovelAI model is selected and a key is saved, and never on a video.

Colorize and Change Emotion take two extra fields. **Guidance (optional)** is free-text direction, for example "blonde hair, blue eyes". **Defry** (0 to 5) sets how far the tool may stray from the source, with 0 staying closest. Change Emotion also requires an **Emotion**, one word in English, and will not run without it. The other four tools ignore all three fields and hide them.

Results arrive in the session grid and the gallery like any other generation. Ctrl+Enter submits from a text field, Escape closes.

## Enhance, Upscale and Variations

Five post-process passes over an image you already have share one modal in NovelAI mode: three paid NovelAI passes (**Enhance**, **Upscale 2x**, and **Variations**) plus two on-demand local/face passes (**Local Refine** and **Detail Faces**). None of these is the prompt **Enhance for V5** below.

Open the modal from the preview hover buttons, the lightbox toolbar, batch variation tiles, gallery card hover buttons, or the right-click context menu. **Local Refine** and **Detail Faces** remain available in NovelAI mode even without a saved API key (when running checkpoint-free local passes or with a local checkpoint).

Results arrive in the session grid and the gallery like any other generation. Started from the lightbox, the result takes over the lightbox rather than landing silently behind it. Escape closes the modal, and Ctrl+Enter submits from whichever tab is open.

### Enhance

Redraws the image at a larger size. This is NovelAI's own upscale-and-redraw pass.

**Upscale Amount** is **1x**, which redraws at the original size, **1.5x**, or **Max**, the largest whole multiple that still fits NovelAI's 3MP ceiling for this particular image. A button hides itself when the source is already close enough to the ceiling that there is nothing to gain. Each one shows the size it will produce and an estimated Anlas cost, and says **Free on Opus** when the Opus allowance covers it.

**Magnitude** is how much the redraw may change the image, from 1 to 5, with 3 as the default. The slider moves in whole steps, but you can type a value with two decimals (1.25 and so on) into the box next to it. **Show Advanced** replaces it with the raw **Strength** and **Noise** the magnitude was standing in for, seeded from wherever the slider was.

There is no prompt box. Enhance uses the prompt, undesired content and characters that are in the generation panel right now, so change them there to change what the enhance draws. Leaving them as they are keeps the image close to what it was. Active Precise References stay attached on **Enhance** and **Variations** (with the extra Anlas shown before you submit).

### Upscale 2x

Enlarges the image 2x with NovelAI's own upscaler, a V5 model. No prompt is sent, so the prompt and characters in the generation panel are ignored. The factor is fixed, so there is no amount to choose, only a **Result** size to read.

The price follows the size of the image going in, not the size coming out, which makes it far cheaper than a redraw. The upscaler takes images up to 3MP; past that the tab says so and points you at Enhance instead.

### Variations

Redraws the image several times at the same size, using the prompt in the generation panel.

**Variations** is how many to make, 1 to 8, with 4 as the default. Every one is charged in full. **Variety** is how far each may stray from the source, from 0.10 to 0.90, with 0.40 as the default.

A finished set opens in the lightbox as a grid rather than as one image. The toolbar toggles between **Show all variations** and **Show one image**, and any tile can be opened on its own or fed straight back into one of the modal passes. The grouping is session state and is never written to disk, so a batch reopened after a restart is a plain set of gallery images again.

### Local Refine

Runs your local ComfyUI upscaler / refiner settings over the selected image on demand with no NovelAI Anlas cost. Adjust method (**Model**, **Algorithmic**, or **SeedVR2**), scale, and denoise directly in the tab; **SeedVR2** and `0.00` denoise passes run without a local checkpoint.

### Detail Faces

Runs your configured face detailer pass over an existing image on demand (using either the **NovelAI** engine or your **Local checkpoint**, switching **Repaint mode** and **Strength** directly in the tab) and preserves the image's own saved prompt metadata when available.

## Enhance for V5

With a V5 model selected, the prompt box offers **Enhance for V5** in place of the normal **Enhance**. V5 wants a natural language scene body and structured character boxes, which is the opposite of what the danbooru-style enhance produces, so this is a separate path. V4.5 and V4 keep the existing one.

It opens the Enhance chat window with the configured [[Prompt Assistant]] (local or external LLM). It spends no NovelAI Anlas, though an external LLM may have its own charges. Describe a scene, paste a prompt to rewrite, give an instruction like "make my prompt more cinematic", or ask a question about the prompt. **Copy existing prompt** (under **Options**) fills the message box from what you already have. **Rewrite language**, also under **Options**, picks the language the scene description is written in, and Auto detects it from your prompt.

**Include current prompt** attaches your current prompt, undesired content and character boxes to your next message as an explicit edit target, then resets automatically once sent. It turns back on automatically if you hand-edit the prompt boxes after applying an answer.

**Genericise** (beside **Options** and on individual answer cards) strips character names, hair, eyes, body traits and clothing across the base prompt, undesired content and any character boxes while keeping scene composition, pose, expression, lighting, interactions, placement, artists and `Text:` blocks intact. It lets you swap **Precise Reference** characters without rewriting the prompt for each one, and leaves your currently active **Precise Reference** entries attached when you apply.

The chat is the session: earlier messages and answers go along with each new one, so "now make it night" applies to the last answer even without **Include current prompt**. When unticked, the chat still sees your live prompt boxes as loose context (so questions or requests that clearly tweak your current prompt use them, while unrelated new ideas start fresh). With **Include current prompt** ticked, your live boxes are sent as the authoritative edit target. **New chat** in the header starts over; see [[Prompt Assistant]].

**Saved characters**: the rewrite knows the NovelAI characters saved in the [[Generation Basics#characters-tab|Characters tab]], and the chat lists their names under the message box. A full name, a first name or surname alone, or a close approximation resolves to the saved character, who gets a character box from the saved appearance with their avoid list in UC. Text that plainly means someone else is left alone, and characters you do not mention are never added. A variant is picked when the text asks for what it describes. For a saved canon character (for example Brock from Pokemon), the rewrite uses the canon tags and look plus your saved details; where they disagree, the answer lists the differences and asks **Keep saved details** (the default) or **Use canon**, which redoes the answer. Matched characters that have **Use Precise Reference** enabled also show **Attach PR:** toggle chips on the answer card and V5 review (this works in both V5 Enhance and General Enhance on NovelAI V4.5), automatically attaching their reference images when you apply unless Vibe Transfer is active or you untick a character.

**Reference images** attaches up to four pictures you can point at in the message, for example "put the outfit from image 1 on her". Add them with **Upload**, **Paste** or **Gallery**, or paste one straight into the box, and give each an optional **Label** if you would rather name one than number it. The assistant describes what it sees in words before it rewrites, so this needs a model that can see images: a vision-capable model on an external provider, or a local Qwen3-VL model (4B or 8B Instruct), Qwen3.6 35B-A3B or Qwen3.8 27B. Other local models cannot see them and write from your text alone; see [[Prompt Assistant]].

**Curate it** is a checkbox under **Options**, next to **Rewrite language**. Off by default; it resets each time the window opens. When ticked, the rewrite targets V5 Full against the Heavy UC preset. Applying the rewrite also switches to V5 Full and applies a fixed set of settings: Standard quality tags, Heavy UC, guidance 5, 25 steps, Euler Ancestral with Karras, guidance rescale 0, Variety+ off, batch 1 and High effort, and appends a set of extra avoids to the undesired content box, skipping any already there. **Undo** after applying reverses both the prompt fields and the settings change while keeping active Precise References and Vibes attached; when active Precise References are enabled, Enhance Chat and Review display a notice with the active modes and extra Anlas cost. Your width and height are kept, only rounded to NovelAI's 64 px grid.

**Keep artists** keeps the artist tags from your current prompt in the rewrite, weights and emphasis included (weighted spans, `{}` and `[]`, and `artist:` prefixes). Any the rewrite drops are added back at the end of the base tag line. The choice is remembered.

**Minors rule** (v2.3.40 and later) sits under **Options** and is on by default. When the request mentions a child or a school-age character, it adds a rule telling the model to keep them non-sexual. Some hosted providers refuse ordinary SFW school or family prompts because of that rule's wording; turning it off sends the normal SFW guidance instead. A minor together with explicit content is still never sent, and a request that mixes a minor with suggestive words always gets the rule.

The rewrite follows NovelAI's V5 Full and V5 Curated prompting rules. The base prompt is a tag line that locks identity plus a few natural language sentences for camera, layout and mood, with `high complexity` by default. Emphasis is used to lock or kill a motif, not sprinkled on every tag. Every tag has to change the image: a named character's canon look is not restated (momo velia deviluke already has pink hair), and undesired content holds only what would otherwise show up, so `chibi` or `mitten hands` stay out of an ordinary character's list. It can be empty when the **Undesired content preset** is on; quality filler such as `masterpiece` or `best quality` is never added, since **Quality tags** covers that. Artist names ending in digits are put first inside a `1.2::...::` span, and a character box is made to start with `girl`, `boy` or `other` rather than a count or a `Character 1` label.

Nothing is applied until you choose. Each answer shows its base prompt, undesired content and character boxes in the chat. **Apply** writes all of them and closes the window. **Review** opens the wider side-by-side review (`Now` and `Proposed`) with a checkbox on each field and a running token count against the budget. **Apply selected** takes only what you ticked, and **Undo V5 rewrite** reverses either afterwards.

A rewrite that drops a character removes the box rather than leaving it behind. Asking for a one character scene with two boxes open used to rewrite the first and leave the second standing, so the extra character still went into the image. Each box the rewrite no longer wants now appears in the review as a ticked row reading `(empty)` under **Proposed** with a **removed** chip, and untick it if you would rather keep that box. A box the rewrite adds is marked **new** the same way.

**Comic dialogue:** for comic pages and speech bubbles, the `Text:` block holds only the spoken words, one bubble per paragraph in reading order. Speaker names, page or panel headings and quote marks stay out of it, because NovelAI draws everything after `Text:` into the image. The speaker is named in the prose instead, with the line quoted in the sentence that describes that panel. See also [[Comic Pages]].

### Keeping outfits apart

With two or more characters, clothes tend to leak between them: a garment restated in the base prompt, or the same piece in two boxes. Since v2.3.41 the rewrite keeps every garment in exactly one character box. The base prompt holds only the count, framing, setting, the shared action and one short sentence placing each character, and it is retried once if its tag line repeats a box's clothing or hair tag. Each character's side is named in both the base and the box, and an interaction the prompt describes (a hug, a headpat, holding hands) gets its `source#`, `target#` or `mutual#` tags. With **Include current prompt** or a follow-up, existing box outfits are kept word for word unless the instruction changes them.

After every rewrite, each box's own undesired content also gets the other characters' distinctive garments, skipping anything that character wears or already avoids, so a girl in a black hoodie never gets `hoodie` in hers. The review shows each box's undesired content as **Now** and **Proposed**, and **Apply selected** writes it.

The review flags leak risk before you generate:

- **Possible overlap:** chips appear under a row when a clothing or hair tag in the base tag line is also in a box, or a garment is in two boxes. Click a chip to keep the tag in that box only, take it out of the base and the other boxes, and add it to their undesired content (unless they wear it). Hair two boxes share is not flagged, since twins or sisters can look alike on purpose.
- **Isolate outfits** does the same cleanup with no LLM call: it takes restated outfit and hair tags out of the base tag line (prose is left alone), gives each box without placement words its side from the position grid when **Custom** positions are on, and adds the opposite-outfit undesired content. Garments two boxes share stay and keep their chip, since matching clothes can be intended. It is in the review toolbar, under **Options** in the Enhance chat and in the **Characters** panel header (V5 models with two or more filled boxes). From the chat or the panel it opens the review on your current prompt, so nothing changes until you apply, and **Undo V5 rewrite** works as usual.
- When two characters share a hair colour or two or more body tags but wear different clothes, a line reads **Similar bodies, different outfits: opposite-outfit UC recommended**, with an **Add** button (or **Added** once it is there).

### Scene objects and layout

Since v2.3.42, objects and where things sit relative to them (`table in foreground`, `behind table`, `sitting in chair`) go in the base prompt as short tags plus one short sentence. Character boxes keep pose and side of frame only, with no object words, and clothing the object hides is left out. The rewrite never adds tags such as `opaque` or `not on table`, never puts an object the scene contains in undesired content, and moves layout tags it finds in a box to the base tag line. If a layout keeps failing, untick **Use memory notes** (see [[Prompt Assistant]]) so earlier notes do not pull the old composition back in.

## Aspect ratios and resolution

NovelAI mode accepts any aspect ratio: the same eight presets as a local model, plus anything you type. Width and height always land on multiples of 64, rounded down so the area never exceeds what the side length allows (2:3 at a 1024 side is 832x1216, 16:9 is 1344x768). Switching backends only snaps the current width and height to that grid; it never recalculates them from the ratio.

## Copying NovelAI images

**Copy to clipboard** on the preview and **Copy to Clipboard** in the gallery preserve the original NovelAI PNG text metadata. On desktop, copying waits for a pending gallery save so an image copied immediately after generation can use the saved file. You can paste the PNG back into NovelAI and recover its recorded settings.

## Importing NovelAI images

Drop a NovelAI image onto the app and it asks what you want to do with it: **Image2Image**, **Vibe Transfer**, or **Precise Reference**. If the file carries NovelAI metadata, it offers to import that instead.

The import screen lets you choose which parts to take: prompt, undesired content, characters, settings, seed. Characters can **Append** to the ones already in the panel or replace them, and **Remove Existing Characters** clears the panel first so an image with no characters of its own does not leave the old ones behind. **Clean Imports** strips the quality tags this app adds on its own along with inline syntax no backend here supports. On a NovelAI image it also strips NovelAI's own quality tags, since **Quality tags** puts them back at send time. Importing the settings restores the **Quality tags** and **Undesired content preset** the image was generated with. With **Clean Imports** off, the prompt and undesired content keep the tags and preset text exactly as the image carries them, so the import turns **Quality tags** off and sets the preset to **None** so nothing is sent twice.

An image made with img2img has no source image in its metadata, so importing its settings starts a fresh image2image rather than reproducing the original. The dialog says so at the time.

Importing the settings applies the model and sampler but leaves width and height as they are.

## Inpainting and img2img

While a NovelAI model is selected, NovelAI's own inpainting and img2img replace the ComfyUI ones. The canvas and mask painting work as they do elsewhere, see [[Inpainting and the Canvas Editor]]. Directly under the image upload, **Image settings** takes the place of the local **Denoise** slider: img2img exposes **Strength** (default 0.70, max 0.99) and **Noise**, while inpainting uses its own **Strength** (default 1.00, full infill without the noise slider), **Focused inpainting** (automatically crops with padding around your painted mask, upscales to ~1 MP for crisp small edits, then blends back), and **Keep the area outside the mask** (feathered composite over the untouched original; also shown in outpainting). Masks are snapped to NovelAI's 8x8 latent grid to avoid grey border halos.

Loading a source image adopts its shape as the aspect ratio at your current side length, so a 1024x1536 source at a 1024 side becomes 832x1216. It never copies the raw pixel size, and a locked resolution ignores it. The image (and the mask, in inpainting) is fitted to those dimensions right before it is sent. Inpainting is the exception: the canvas takes the image's exact size so the mask lines up (up to 4 MP for uploaded/sent images), and when **Keep the area outside the mask** is enabled, non-64-multiple dimensions are preserved on the final composite even in full-canvas mode. Outpainting and non-focused inpainting fit oversized canvases within NovelAI's 3 MP area ceiling (`3,145,728` px, max side 4096, multiples of 64) using uniform source scaling so aspect proportions are never distorted, and preserve full-resolution output when **Keep the area outside the mask** is enabled. Outpainting also offers **Target ratio / size**, **Max resolution (~3 MP)** to target the largest allowed generation under 3 MP for any aspect ratio (such as `2688x1152` for `3440x1440`), and **Outpaint + 2x Upscale** to chain NovelAI's 2x upscaler in one step (showing the generation + upscale Anlas breakdown, with an **Are you sure?** confirmation modal above 70 Anlas). Uploading source images and masks for NovelAI inpainting, img2img, or outpainting also works when ComfyUI is not running. While **NovelAI V5 Curated** routes inpainting and outpainting through V4.5 Curated upstream, the panel and payload automatically apply V4.5 Curated presets, the 6-character limit, and V4.5 capability rules.

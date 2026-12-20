# Settings and Accessibility

## Persistence

Settings are saved to disk automatically and restored on next launch: generation mode, prompts, model selections, sampler/scheduler/steps/CFG/seed/dimensions, and all upscale settings. Collapsed/expanded state of the left, right, and bottom panels persists too, so your layout is restored the way you left it. In browser mode, settings also sync per user. In v2.3.22 and later, the desktop app and browser mode on the same machine share one copy of your saved data: settings, saved characters, prompt presets, artist styles and favourites, LoRA presets, prompt history, notes, and gallery boards, favourites and ratings. Something saved in one mode shows up in the other, even with both open. Data you already had in both modes was merged once on first start after updating. Window layout, caches and generation tabs stay separate.

While the app starts, an "Initializing..." overlay covers the content area until your saved settings have loaded and ComfyUI is reachable. This keeps a half-loaded session from saving over your settings. The overlay clears as soon as ComfyUI connects, and right away if auto-start is off or startup fails, so the status banner and its start button stay usable.

## Finding a setting

Settings is split into categories, each on its own page, picked from a sidebar on the left: App Mode, Connection, Appearance, Performance, Quality Tags, GPU Workers, Models, Model Requests, Paths, Notifications, Gallery, Autocomplete, Interrogator, Prompt Assistant, AI assistants (MCP), Browser extension, CivitAI, Hugging Face, NovelAI, Cloud voice and video, Queue, Account, Shortcuts, Help & Updates, and Developer. Available categories depend on your role and deployment.

- **Search settings** - the search box above the sidebar narrows it to the categories whose name or contents match. If nothing matches, the page says "No settings match your search."
- The category you were on is remembered, so reopening Settings returns you to it.
- On narrow screens the sidebar becomes a row of chips across the top.

## Appearance and i18n

- **Languages** - 12 languages (English, German, Spanish, French, Italian, Japanese, Korean, Polish, Portuguese, Russian, Chinese Simplified, Chinese Traditional). Switch instantly in Settings -> Appearance with no restart. All keys exist in every locale; missing keys fall back to English.
- **Theme** - **Dark** or **Light**, with a **Palette** of built-in colour schemes (Mooshie, Nord and others).
- **Custom themes** - **Create theme** opens an editor for your own colours in dark and light mode, with an optional **Background image**, **Background fade** and **Logo image**. While a custom theme is active the built-in palette is ignored. **Export themes** and **Import themes** move them between installs.
- **Hide MooshieUI branding** - a custom theme option that hides the MooshieUI branding, including the support card in Help & Updates.
- **Font Scale** - scales the interface text from 0.75x to 1.5x.
- **Layout** - **Switch to mobile layout** or **Switch to desktop layout** picks between the touch layout and the full desktop interface on this device.
- **Style presets** - optional Fooocus-style presets can be enabled to show in the prompt panel (off by default).
- **Experimental: Image to 3D** - shows the [[Image to 3D]] page and the gallery's **3D** button. Off by default, saved per device.
- **Experimental: Multi-character Precise Reference isolation** - shows the **Isolate character references (Experimental)** toggle under NovelAI **Precise Reference** (off by default, saved per device). See [[NovelAI Backend#isolating-multiple-character-references-experimental|NovelAI Backend]].

## Autocomplete settings

- Choose tag sources (Danbooru, Anima, and custom).
- Add a custom tag source by URL or file (JSON or CSV).
- Set maximum suggestions (1 to 50).
- Enable the clickable overlay to edit tag weights inline. See [[Prompting Guide]].
- **Tag spell check** - underline tags that aren't known Danbooru tags and offer "did you mean" corrections on right-click. Toggle on or off.
- **LoRA keywords first** - suggest the trigger words of switched-on LoRAs at the top of the list. On by default.

## Accessibility

- **Vision simulator** - apply a color-vision filter over the whole UI (none, protanopia, deuteranopia, tritanopia).
- **Dyslexic-Friendly Font** - uses the OpenDyslexic font throughout the interface.
- **Help bubbles** - toggle info-tip help bubbles on or off.

Both settings persist and sync to the server.

## Connection

- Auto-connect to ComfyUI on startup.
- Status indicator (green/red dot) with the ComfyUI version number.
- Switch between local and remote ComfyUI in Settings -> Connection. See [[Installation]] for remote setup.
- A GPU status panel shows VRAM used/total and the ComfyUI process state, polled live.
- Managed local ComfyUI prefers port 18288 for new installs, retains saved settings, and selects another free port when needed. Restart and shutdown target only MooshieUI-owned processes. Choose Remote to use another running ComfyUI installation.
- **Free VRAM when idle** - off by default. When on, pick **Unload after** (5, 10, 15, 30 or 60 min). After that long with no generations, the managed ComfyUI unloads its models and gives back VRAM and RAM. ComfyUI keeps running, and the next generation reloads the model (a few seconds, longer for large models). A remote ComfyUI is never unloaded.

- **Eagle export** - sends images to Eagle on this computer. See [[Gallery and Metadata#eagle-export]].

While you are not using the app, it also rests on its own: after 2 minutes with no mouse or keyboard input, or while the window is hidden, UI animations pause until your next input. On Windows the WebView is also hidden while the window is minimised and set to use less memory while the app rests.

## Performance

Settings -> Performance controls how ComfyUI uses your GPU.

- **VRAM Mode** - High / Normal / Low / None. Auto-detected during setup; lower it if you run out of VRAM, raise it if generation is slow and you have headroom. High is meant for 24 GB and up, and is dropped when the largest installed model would leave less than 6 GB free.
- **Keep ComfyUI running after app closes** - leaves the ComfyUI process alive in the background. Off by default, since it keeps using VRAM while the app is closed. With it off, a ComfyUI left running by a crashed or killed MooshieUI is stopped on the next launch instead of reused, and on Windows the managed ComfyUI closes with the app however it exits.
- **ComfyUI version** and **Rollback snapshots** (admin, desktop) - compares the installed ComfyUI tag or commit against the target release tested with this build. Before updating, **Update ComfyUI** saves a snapshot of the previous commit, installed Python packages and custom-node commits (keeping up to three); **Roll back** restores a saved snapshot after confirmation. If a previous update stopped before finishing its Python dependencies, **Finish update** completes it with live progress inline.
- **Attention Backend** - swaps ComfyUI's attention implementation for a faster one: **Default (PyTorch SDPA)**, **Comfy Kitchen (INT8, Built-in)**, **SageAttention v1/v2**, or **FlashAttention v1/v2**. Each option is greyed out when your hardware cannot use it, with the reason shown inline:
  - "Requires an NVIDIA GPU" for SageAttention/FlashAttention when no NVIDIA GPU is detected (or a notice when no GPU attention backend is supported on the machine).
  - "Requires Comfy Kitchen INT8 support (NVIDIA SM 7.5+ with CUDA 13.0+, or AMD ROCm RDNA3+)" when Comfy Kitchen INT8 attention is unavailable in the active venv.
  - "Requires compute capability N+ (detected M)" when the GPU is too old for that backend.
  - "Requires the CUDA toolkit (nvcc) to build from source" for the backends that compile on install when the toolkit is missing: FlashAttention v1/v2 on every platform, plus SageAttention v2 on Linux. On Windows, SageAttention v2 installs a prebuilt wheel matched to the venv's PyTorch, CUDA, and Python versions, so it does not need the toolkit.

  **Comfy Kitchen (INT8, Built-in)** uses ComfyUI's bundled `comfy-kitchen` package with no extra install (`--use-ck-attention`), and falls back to default SDPA on startup if `comfy_kitchen.int8_attention_is_available()` returns false. Picking **SageAttention** or **FlashAttention** installs the needed packages (on Windows the SageAttention options also pull in `triton-windows`), verifies they import, and asks you to restart ComfyUI for the change to take effect. If an install fails it is rolled back and your previous backend is kept, so a bad install never leaves ComfyUI unable to start. A status panel below the selector shows what is currently installed in the active venv (including `comfy-kitchen`) and your detected compute capability.
- **Comfy Kitchen Triton backend** - passes `--enable-triton-backend` to ComfyUI to allow Triton JIT kernels in `comfy-kitchen` (off by default in ComfyUI). Requires Triton in the venv and a ComfyUI restart.
- **Live Preview Method** - chooses how ComfyUI decodes intermediate previews while sampling: **Auto**, **Latent2RGB (Fast)**, **TAESD (Sharp)** (sharper with slight VRAM/compute cost), or **None**.
- **Reserve VRAM (GB)** - passes `--reserve-vram` (0 = off, up to 64 GB) so ComfyUI leaves that much GPU memory free for the OS and other apps.
- **Auto-restart on CUDA OOM** - automatically restarts a managed ComfyUI process when an out-of-memory error occurs (60-second cooldown).

## Gallery and account settings

- **Manual save mode** holds completed images and videos in the preview until you choose **Save to Gallery** or **Discard**.
- **Never auto-delete gallery images** disables the default seven-day cleanup of user/moderator galleries, including videos. Admin/root-gallery files are exempt from that cleanup already.
- **Flag NSFW images by prompt keywords** sets the keywords that mark images as NSFW for the gallery's NSFW filter and blur. **Reset to defaults** restores the list. See [[Gallery and Metadata]].
- **Linked folders** (desktop) shows images from other folders in the gallery without copying them. See [[Gallery and Metadata]].
- **Import Images from Directory** copies images from a SwarmUI output, ComfyUI output or any other image folder into your gallery, keeping their metadata.
- **Interrogator** selects a built-in WD v3 tagger or registers a custom folder containing `model.onnx` and `selected_tags.csv`. **Detect artists (Kaloscope 3.0)** and **Detect saved characters** are both on by default for new installs (existing settings are kept); see [[Prompting Guide]].
- **AI assistants (MCP)** turns on the local MCP server that lets AI assistants generate and search your gallery; see [[AI Assistants and MCP]].
- **Browser extension** (admin) configures the local loopback **Browser extension bridge** (`127.0.0.1`, default port `3220`) for the MooshieUI Chromium and Firefox MV3 companion extension. Turn on **Enable extension bridge**, keep the **Token** private (**Show** / **Hide**, **New token** to rotate), and copy **Pairing JSON** into the extension's **Quick Pairing** box (**Apply Pairing & Test**). Sending an image from the browser opens **Import image from browser** in MooshieUI with destinations for **Load Recipe**, **Image to Image**, **Image Edit**, **Inpaint**, **Outpaint**, **ControlNet**, **Reference**, **Style Ref**, **Extract Character**, **Video Start Frame**, **Video End Frame**, **Video Ref**, **Interrogator**, **Image Editor**, **Comic Cast**, and **Image to 3D** (when 3D is enabled in Appearance), alongside saving to the gallery and sending prompts, presets, wildcards, and media clips.
- **CivitAI** stores your optional API key and **CivitAI Proxy URL** (`http://`, `https://`, `socks5://`, or `socks5h://`, applied only to CivitAI API requests and CivitAI model downloads).
- **Hugging Face** stores an optional read **Access Token** (**Save**, **Clear**) for gated Hugging Face repositories and authenticated downloads (stored write-only and never shown again).
- **NovelAI** manages your saved API key and Anlas/Opus readout. Users and moderators use their own encrypted key; admins use the owner's key. See [[NovelAI Backend]].
- **Cloud voice and video** stores ElevenLabs, fal.ai, and **Comfy Credits** (`comfyui-...`, shared per-user key at `api.comfy.org` for Prompt Assistant LLMs plus Partner image, video, and music models; unlocked once the account holds paid credit top-ups or Comfy Cloud subscriptions/invoices, with a **Refresh** button and live balance checks across Settings, Generate, and Music) API keys, one write-only field per provider. Builds up to v2.3.41 also show a Segmind field; nothing uses that key, and later builds only show it so a saved key can be cleared. A saved key is never shown again, and **Clear** removes it. On a server each account has its own encrypted keys; the owner's keys are never sent to any client.

### API keys from environment variables

The instance owner can keep API keys out of MooshieUI's config. Under each API key field (cloud voice and video, NovelAI, CivitAI and the prompt assistant's external LLM), **Use an environment variable instead** switches the field to take a variable name such as `FAL_KEY`. The key is then read from MooshieUI's environment every time it is used and never written to disk (on Windows, MooshieUI also checks the live User and System Registry environment variables so newly saved keys resolve immediately without restarting the shell). A status line reads "Reading the key from FAL_KEY." or warns that the variable is not set. Only the owner can name a variable; other accounts keep their own saved keys.

### Help & Updates

The update check retries a couple of times before giving up. If GitHub still cannot be reached, Help & Updates says so and offers **Open releases page** next to **Try again**, so you can download the latest version by hand. When MooshieUI on Linux was installed from the apt, dnf or zypper repo (or the AUR package), the update banner and Help & Updates show the package manager's update command instead of a download button.

On standalone desktop installs (not managed by a Linux package manager), **Automatic updates** can be set to **Off** (notify only), **Download in background** (downloads the update silently and asks to install and restart), or **Download and restart when idle** (installs and relaunches after a 5-second cancellable countdown when nothing is generating).

When launching a new version for the first time, the **What's New!** popup displays release notes from the changelog (including any skipped intermediate releases); click **What's new** in Help & Updates to reopen it anytime.

**Backup & Restore** (**Open Backup & Restore** in Help & Updates) exports and restores characters, prompts, styles, LoRA presets, comics, shortcuts, and settings as a single `.zip` archive (models, gallery images, and API keys are never included). Restore supports **Merge** and **Replace** per category; admins can also check **Include app config & wildcards** (with optional **Include machine-local paths**).

A small **Support MooshieUI** card at the bottom of Help & Updates links to **Support on Ko-fi** and **Sponsor on GitHub**. It follows the active theme, and **Hide MooshieUI branding** in Appearance hides it. The About dialog has the same two buttons.

## Keyboard shortcuts

Press `Shift+?` (or click **Keyboard shortcuts** in the left navigation bar) to open the shortcut cheat sheet across Global, Generate, Lightbox, Gallery, Inpaint Canvas, Prompt Editor, and Comic Builder actions.

In Settings -> Shortcuts, click any shortcut to bind a new key combination (press `Escape` to cancel), or click **Reset all** to restore the defaults. Bindings are saved per account and sync between desktop and browser modes.

## Quality Tags

- **Auto-apply quality tags** - prepends the recommended quality tags for supported models (Anima, Illustrious/NoobAI, Nanosaur). If results look blurry or low quality, check that this is still on.
- **Customize quality tags** - overrides the default tags. The defaults work well for most models; reset them if results get worse.
- **Advanced Mode** - stops MooshieUI from applying the recommended steps, CFG, sampler, scheduler and dimensions when you switch checkpoints, so your current settings carry over to every model. Model family detection still works. Off by default, and it asks for confirmation before turning on.

## GPU Workers

Shows each detected GPU (and any enabled remote worker via its `/system_stats` endpoint) with its VRAM, utilization, temperature, power draw and assigned worker, refreshed every 5 seconds. Under **GPU worker config**, **Auto-detect** proposes one worker per local GPU, and each local worker has a GPU, port, label, VRAM mode and an **On** switch. With no workers configured, MooshieUI runs in single-worker mode.

Click **Add Remote** to register an external ComfyUI instance or lazy-wake proxy alongside local GPUs, setting a **Label**, validated **Remote URL**, optional **Bearer token**, **On-demand** toggle (checked by default for remote workers so automatic local jobs never route to or wake it), and **On** toggle. Click **Test** to probe `/system_stats` and check the reported device name and VRAM without waking on-demand backends on `POST /prompt` or uploads. When at least one remote or on-demand worker is enabled, the Generate panel shows a **Target GPU** selector defaulting to **Auto (Local)** so you choose per generation when to route prompts, uploads, history, outputs and model/node listings to that remote worker (failing with an error instead of falling back locally if the targeted worker is offline), and Model Hub shows a **Target GPU** selector to download checkpoints and LoRAs straight onto the selected remote worker.

Click **Connect Colab GPU** to pair a paid Google Colab runtime (Colab Pro, Pro+, or Pay-as-you-go Compute Units; Colab's free tier prohibits ComfyUI and tunnel endpoints). Confirm the Compute Units notice, click **Open in Google Colab** (or **Copy notebook URL**) to launch `colab/mooshieui_colab_worker.ipynb`, paste the printed `mooshie-colab:...` **Pairing code** (or enter the tunnel URL and **Bearer token** manually), and click **Test & Connect**. Colab runtimes stay **On-demand** (allowing up to 15 minutes for cold starts when targeted, while **Auto (Local)** waits for starting local workers instead of falling back to an on-demand worker), show a **Drive** badge when Google Drive persistence is mounted, support configurable **Idle shutdown** timers (`5 min` to `120 min`, or `Off`) that call `google.colab.runtime.unassign()`, and can be terminated anytime from Settings or the GPU status panel via **Stop Runtime** -> **Confirm Stop**.

## Paths (admin)

- **Data Location** and **Move Installation to New Location** - moves the runtime and its data (about 5 to 10 GB) to another folder. ComfyUI is stopped while it copies, and the app needs a restart afterwards.
- **Rerun Setup Wizard** - reopens first-run setup to pick a different GPU or reinstall ComfyUI and PyTorch. If the local ComfyUI folder is missing, MooshieUI clears any stale setup marker and reopens setup automatically at launch.
- **ComfyUI Installation** and **Python Virtual Environment** - the folders the managed ComfyUI runs from.
- **Shared Model Directories** - point MooshieUI at a models folder from another tool (ComfyUI, A1111, Forge). Subfolders such as `checkpoints/`, `loras/` and `vae/` are picked up automatically, and **Auto-Detect** scans for folders from other AI tools.
- **Extra CLI Arguments** - extra arguments passed to ComfyUI when it launches, for example `--force-channels-last`. ComfyUI removed `--directml` in v0.46.0, so MooshieUI blocks launching with `--directml` and prompts you to use CUDA, ROCm, XPU, MPS or `--cpu` instead.

## Queue

Lists the running and pending generations and refreshes every 3 seconds. Admins also get **Clear Queue**, which interrupts every active and queued generation for everyone after a confirmation. To reorder or cancel your own jobs, use the queue panel described in [[Generation Basics#queue-panel|Generation Basics]].

## Notifications

Settings -> Notifications controls OS-level completion alerts.

- **Desktop notifications** - when enabled, MooshieUI sends a system notification when an image batch finishes, a video finishes, or a generation error occurs. On desktop (Tauri) the native OS notification API is used; in browser mode the Web Notifications API is used and the browser asks for permission the first time you enable this. If permission is denied, a message reads "Permission denied. Enable notifications for MooshieUI in your system settings."
- **Only when window is unfocused** - when checked, notifications are suppressed while the app window is in the foreground and only fire when you have switched to another app.
- **Play a sound when an image is ready** - plays a short chime when an image finishes. A batch rings once.

## Diagnostics

- **Logs** (`Ctrl+Shift+L`) - a collapsible, resizable log drawer available from the **Logs** button in the left sidebar, **Open Live Logs** under Settings -> About, the mobile **More** menu, or **View logs** on generation failure banners, toasts, and notifications (desktop and admin/moderator browser sessions). Streams live output across **ComfyUI** (both stdout and stderr), **App** (Rust backend logs), and **Console** (browser logs) tabs, with an **Errors** filter toggle that keeps full Python tracebacks intact, text filtering, `copy`, `export`, and `clear`. An unread red dot appears on the sidebar **Logs** icon when an error occurs while the drawer is closed.
- **Notification bell** - keeps a history of success/warning/error/info messages with timestamps, including generation failures (**Generation failed**, **Generation lost**, and **Out of VRAM - restarting ComfyUI**) with a **View logs** button when opened.
- **Export Diagnostic Logs** - available in Settings -> About (or `export` in the live log drawer) to save ComfyUI logs, system/GPU info, per-worker status with redacted URLs, and Rust/frontend logs for bug reports.
- **Report a problem** - a bug icon in the left sidebar (below the connection indicator) opens a one-click report flow any time. Your note, app version, OS, and recent logs are bundled and filed as a GitHub issue for you, no GitHub account needed. Nothing is sent unless you choose to submit.

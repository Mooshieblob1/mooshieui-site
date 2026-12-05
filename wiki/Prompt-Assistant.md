# Prompt Assistant

MooshieUI's Prompt Assistant writes, edits and polishes prompts using a local llama.cpp GGUF server, a configured external LLM endpoint, or an official account sign-in companion. With the local backend, inference runs on the machine hosting MooshieUI. With an external endpoint, prompts and any attached reference images are sent to that endpoint.

## What it does

The **Enhance** button above the prompt box opens a chat window. Applying an answer closes it, and pressing **Enhance** again reopens the same conversation. Long chats show the newest 12 exchanges, with **Show earlier messages** to load the rest. With a NovelAI V5 model the button reads **Enhance for V5** (see [[NovelAI Backend]]), and in Video it reads **Enhance for H3** (see [[Video Generation]]). All three work the same way:

- **Include current prompt** ticked, box empty (image/H3): rewrites and polishes your current prompt. It resets after sending and turns back on automatically if you hand-edit the prompt boxes after applying an answer.
- **Include current prompt** ticked, with text: attaches your live prompt boxes to the next message as an authoritative edit target, for example "make it a rainy night". Anything the change does not mention stays as it was, and a tag you ask to remove stays removed.
- **Include current prompt** unticked: revises the newest chat answer on follow-up feedback, uses your live prompt boxes as loose context if you ask about or clearly tweak them, and writes a fresh prompt when you ask for an unrelated new scene.

**Genericise** sits beside **Options** on image modes (and on individual Enhance answer cards) to strip character names, traits and outfits while keeping the scene, pose, expression, lighting, camera framing, art style, artists and `Text:` lettering intact, so you can swap **Precise Reference** characters without rewriting the prompt each time. Type an optional note in the message box before clicking **Genericise** if you want to keep a specific detail (such as glasses). Applying a genericised prompt preserves your active **Precise Reference** images.

**Options** under the message box holds **Copy existing prompt** (which pastes your current prompt into the box), and for image models a **Length** (Short, Medium or Detailed) and **Include artists**.

**Use memory notes** (Enhance and Enhance for V5, under **Options** when saved characters have memory) is ticked each time the chat opens. Untick it when a composition keeps failing: that rewrite sends no memory notes and learns nothing, so it works from your text and the saved looks alone. Character memory works with both external providers and natural-language bundled local models (using tighter context budgets and review-before-save for learned facts on bundled models). On external providers, facts a rewrite learns are saved to memory when you apply it.

**Reference images** attaches up to four pictures to point at, for example "use the outfit from image 1". Add them with **Upload**, **Paste** or **Gallery**, with an optional **Label** each. They need a model that can see images: a vision-capable model on an external provider, or a local Qwen3-VL model (4B or 8B Instruct), Qwen3.6 35B-A3B or Qwen3.8 27B. Other local models cannot see them and write from your text alone. When using **Describe in words** in Interrogate while an active external model is text-only, MooshieUI automatically routes the description request to your installed bundled JoyCaption model when available.

Nothing changes until you choose. Each answer arrives in the chat and you can ask follow-up questions or give feedback before applying it. When an answer is ready, the action buttons appear:

- **Replace** swaps your prompt for the new one (and clears unrelated saved-character **Precise References** on NovelAI).
- **Append** adds it after your current prompt (not offered for H3).
- **Apply** applies the answer directly.
- **Review** opens the side-by-side review for V5 rewrites, where you can pick individual fields before applying (and swap/remove unrelated saved-character **Precise References** unless running **Genericise** or **Isolate outfits**).

**Undo** next to the Enhance button reverses the last apply (including restored or newly attached **Precise References**). Pressing **Stop** while an answer is generating cancels it. You can also click **Edit character** in the Enhance chat window to switch to **Edit Character with AI** (modifying a saved character card with **Attach card picture**, Undo-backed **Update character**, or **Save as variant** without touching your scene prompts), and click **Scene Enhance** to switch back.

For models that accept natural-language prompts (Krea 2, Flux, Z-Image, Chroma, Qwen-Image, and similar), Enhance writes full sentences instead of danbooru-style tags. Names, counts and positional descriptions (left/right) are preserved in prose form. Tag upsamplers such as DanTagGen still write tags regardless of the loaded model.

## Sessions

The assistant remembers the conversation. **Enhance**, **Enhance for H3** and **Enhance for V5** each keep their own session per generation tab, so a follow-up such as "make it night" builds on the previous answer instead of starting over, and switching tabs restores each tab's chat, draft and pending replies. Opening a new tab starts a fresh chat. Sessions survive closing the chat window and restarting the app; in LAN mode each account has its own.

Once a session has history, the header shows a **New chat** button to start over immediately.

Every answer joins the conversation when it arrives, so feedback on an answer you have not applied revises that answer. When a session grows too long for the model, the oldest exchanges are left out of the request (the window says **older ones not sent**) but stay saved. A tag-only local model such as DanTagGen never receives the session and cannot chat: it only ever writes a prompt.

## Concept recipes

**Concept recipes** are reusable visual instructions (for specific anatomy contours, shading styles, materials, or recurring traits) that adapt to each scene without cluttering your prompt boxes. Open them from **Recipes** in the image prompt toolbar or the Enhance chat header, and toggle active recipes from the recipe list or via the active recipe chips above the prompt box (or in the Enhance chat input bar).

- **Authoring and sharing:** Create a recipe with **New recipe**, draft one from a plain-English description or reference images using **Generate with AI**, or distill a conversation turn with **Save recipe** (you can also ask Enhance chat directly, such as "make this into a recipe" or "update the ... recipe"). Use **Refine with AI** to tune an existing recipe, and **Import** / **Export** to share JSON bundles. Recipes also sync with preferences and single-ZIP backups.
- **Fields:** **Name**, **Trigger `#slug`** (type `#slug` in a prompt or Enhance message to apply a recipe without keeping it toggled on), **Scope** (**Any**, **Character**, or **Scene**), **Visual goal**, **Cues to include**, **Avoid / UC**, **Never negate in UC** (strips listed parent tags from Undesired Content and character negatives while active), **Adaptation rules** (when to soften, adjust lighting, or skip based on crop or clothing), **Extra triggers** (phrases matched during Enhance chat), and **Apply at Generate** (**AI adapt** or **Tags only**).
- **Silent Generate-time application:** For image modes, active recipes and inline `#slug` mentions apply behind the scenes when you click Generate without rewriting your visible prompt text:
  - **AI adapt** adapts outgoing prompts via the Prompt Assistant and caches the result for up to 32 `(prompt, active recipes)` combinations so rerolls and batches reuse it right away. If no LLM is configured or the request fails, it falls back automatically to deterministic tag and UC injection.
  - **Tags only** merges **Cues to include**, adds **Avoid / UC** tags, strips `#slug` tokens, and removes **Never negate in UC** terms immediately with no LLM call.
  - Prompts just applied from Enhance chat with the same active recipes skip a duplicate AI pass at Generate time.

## Minors and explicit content

Enhance, Remember, Update, Use and Write with AI refuse to send a request that pairs a clear minor (child, kid, schoolgirl, an age under 18, or a saved character marked as a minor) with explicit words in what you typed. In all three Enhance flows (since v2.3.42) the check also covers the prompt being edited and your earlier requests in the session, since those are sent too. Since v2.3.40 the check never reads saved memory notes, so a note mentioning a character's age cannot block an unrelated request. Suggestive words alone, ambiguous words, and phrases such as "minor changes" or "remove all sexual content" do not trip it. The refusal names the words that tripped it.

Since v2.3.41, anything that writes memory notes (Remember, Write with AI, Update suggestions and the V5 memory field) states a character's age as what it is ("an adult", "24 years old"), never as what it is not, and rewrites an old line that does. Notes already worded like "not a child or a teenager" or "no longer a child" are read as negations and do not count as a minor.

## Music writing

In Music, **Enhance style** and **Generate lyrics** use the configured assistant with YuE2 writing guidance. Generate lyrics opens a topic popup and uses the current style and **Max length**. **Use existing lyrics as context** is unchecked by default; check it to revise a draft. Fresh lyric requests exclude the existing lyrics and earlier songs. Style enhancement can use the current lyrics as context. Undo restores the previous field.

**Edit composition** also uses this assistant with guidance adapted from the upstream yue2-music skill. It proposes complete score, style and lyric edits, then checks the preservation constraints you selected before offering Apply to draft. The lyric budget leaves room for breathing, instruments and an ending, but sung timing is approximate. See [[Music Generation]] for the full workflow, library and manual lyric timing.

## How it runs

- With a local model selected, the assistant starts a llama.cpp server on demand.
- It is hardware-aware: it offloads layers to the GPU when there is room and falls back to CPU if ComfyUI is already using your VRAM.
- The local server runs with a 16k context so sessions fit. That takes roughly 0.7 to 1.7 GB more VRAM than before, which the GPU check accounts for; on a 4 GB card the recommended model now runs on the CPU.
- The bundled model list includes bigger opt-in models for cards that can run them: Qwen3-VL 8B Instruct (sees images), Qwen3 30B-A3B, Qwen3.6 35B-A3B and Qwen3.8 27B. They are never the automatic pick, and variants that won't fit are greyed out. Mixture-of-experts models (30B-A3B, 35B-A3B) too big for your GPU can run with their experts in system RAM, marked **experts in RAM**: slower than fully on the GPU, much faster than CPU only.
- The bundled llama.cpp is b12500, which the newest Qwen models need. Thinking is turned off per request, so replies stay quick and in the format asked for.
- **Prompt detail tier** (**Settings > Prompt Assistant**) tunes instruction size and output format for your model: **Auto** selects **Compact (4B-14B / local)** for small or local models, **Standard (27B-35B / mini)** for mid-sized open weights, mini cloud models, or local OpenAI-compatible servers, and **Full (frontier models)** for frontier APIs. Compact and Standard slice NovelAI V5 and MiniMax H3 rules down to only what the current request triggers, rank long character memory notes by relevance to your request, and enable structured JSON output (falling back automatically if a server rejects `response_format`).
- **Danbooru grounding & Online Danbooru character & tag lookup**: Enhance and character chat match canonical character tags, copyrights/series, artists, and general tags offline from MooshieUI's baked-in Danbooru corpus. Turning on **Online Danbooru character & tag lookup** under **Settings > Prompt Assistant** lets MooshieUI query Danbooru's read-only tag, wiki, and related-tag endpoints for unknown proper names on demand (never sending your prompts) and caches results in a local SQLite database for 30 days.
- An idle watchdog stops the server automatically when it has not been used for a while, freeing memory.

## Easy AI Setup

Click **Easy AI Setup** (under **Settings > Prompt Assistant** or when prompted on first use) to open **Set up Prompt Assistant** with three paths:

- **Use an AI subscription you already pay for**: sign in with ChatGPT, **SuperGrok (xAI)**, or **Google AI** without per-token API billing.
- **Easy Cloud AI (OpenRouter)**: one-click **Sign in with OpenRouter** in your browser (or **Paste an API key instead**), with live status/credit balance checks and curated **Model preset** cards (**Free Starter**, **Everyday / Best Value**, and **Best Quality**), plus **Advanced / Custom model** controls when you want a specific model ID. When OpenRouter returns HTTP 402 (insufficient credits) or HTTP 429 (rate limit), AI Settings, Enhance, Describe Image, and Comic Runner offer inline **Add credits**, **Switch preset**, and **Switch to Local model** actions.
- **Run privately on my PC (Local)**: downloads a local GGUF model directly to your machine with no account required.

## External LLM endpoint

If you'd rather not use the bundled local model, turn on **External LLM endpoint** in Settings and pick a **Provider**:

- **ChatGPT (subscription)**
- **Gemini (Google sign-in)**
- **Anthropic (Claude)**
- **OpenAI**
- **xAI (Grok)**
- **xAI (Grok, SuperGrok sign-in)**
- **OpenRouter**
- **Comfy Credits (Partner LLM)** (unlocked once your saved `comfyui-...` key holds paid Comfy Credits; reads model suggestions from ComfyUI's `nodes_openrouter.py` when present with built-in fallbacks, shows live balance status, and surfaces HTTP 402/409/429 recovery links)
- **Nous Research**
- **Self-hosted (OpenAI-compatible)** for LM Studio, Ollama, vLLM, and anything else that speaks the OpenAI chat API.

The API-key providers come with their base URL and a default model already set, so all you add is a key. Only the self-hosted option shows an **API base URL** field. A bare base URL that omits the `/v1` path works (for example `http://localhost:11434`); the app retries at `/v1/chat/completions` automatically and also accepts a fully pasted `.../chat/completions` endpoint.

### Keys and sign-in

Paste a key into **API key** and it is saved on the machine running MooshieUI, never in the browser. Once saved the field shows **Key saved** and stays empty; pasting a new key replaces it, and **Clear** removes it. Keyless local servers need no key at all. The instance owner can instead choose **Use an environment variable instead** and name a variable that holds the key, so it is never written to disk; see [[Settings and Accessibility]].

Sign-in starts from the desktop app, where the provider can open its browser login flow. Browser clients cannot start that flow.

- **OpenRouter** opens your browser, completes the sign-in, and stores the key it issues. That key does not expire.
- **Nous Research** registers this install as its own OAuth client and signs you in the same way. It issues a short-lived token rather than a key, so the app refreshes it in the background and you stay signed in.
- **xAI (Grok, SuperGrok sign-in)** is a device code flow: the app shows a code to enter on the xAI sign-in page. This is what lets a SuperGrok subscription pay for inference instead of prepaid API credits. xAI hands out OAuth client ids by arrangement and has issued none to this project, so sign-in uses the public client id of xAI's own CLI, the same one other third-party Grok clients use, which means the consent screen names xAI's app rather than MooshieUI. **xAI OAuth client ID (optional)** overrides it if you have been issued one, and **Scope (optional)** goes with it. Neither is a secret. Whether an account may mint a token at all is decided per account, so some accounts are refused whichever client id is used.

**xAI (Grok)** without the sign-in is still there as the plain API-key provider.

### ChatGPT and Google account sign-in

Account sign-in is available in v2.3.6 and later.

Choose **ChatGPT (subscription)** or **Gemini (Google sign-in)**, then **Sign in**. MooshieUI downloads a pinned, checksum-verified official companion into its own data directory. Setup needs no global CLI installation or manual token copying. **Cancel** stops a pending sign-in; **Sign out** removes this app's local account storage. Your separately installed provider tools keep their own sign-ins.

ChatGPT uses the official Codex app server for text and images. Google uses the official Antigravity ACP companion for text, images and music audio-style analysis. Account eligibility and usage limits apply. ChatGPT subscription sign-in does not accept music audio analysis, and Claude retains its API-key route.

Leave **Model** empty to use the companion default, or choose **Load models**. Submitted prompts and attachments go to the selected provider. Agent tools are disabled. Temporary request workspaces and local conversation caches are cleaned after requests; login state remains until sign-out.

A browser/server deployment can use an account already configured on the same host and app-data directory. It uses the host operator's account, not a separate subscription for every browser user. Provider settings still require moderator permission.

See the [account sign-in guide](https://github.com/Mooshieblob1/MooshieUI/blob/main/docs/PROMPT-ASSISTANT-SIGN-IN.md) for supported platforms and validation limits.

### Model

**Model** is a searchable combobox with a **Show available models** toggle and **Load models** button. Clicking either opens the full loaded model list (with count badge and empty/error feedback), while typing filters the list; endpoints that do not publish a model list still work if you type the id yourself.

Each provider keeps its own saved API key or sign-in session, base URL, model, and fallback models in isolated per-provider storage when you switch providers (configured providers show a checkmark in the **Provider** list). Keys never travel from one provider to another, and **Clear** or **Sign out** removes only that provider's saved credential.

Reference images in the Enhance window need a model that can see images: a vision-capable model on an external provider, or a local vision model such as **Qwen3-VL 4B Instruct**.

### Reasoning effort

**Reasoning effort** sets how long models that think before answering spend thinking: **Low (fastest, recommended)**, **Medium**, **High (slowest)** or **Model default**. It shows for providers whose models accept an effort, including **Nous Research** (for Hermes 4 reasoning models) and **Self-hosted (OpenAI-compatible)** servers such as Ollama and LM Studio (`enable_thinking: false` / reasoning off, falling back automatically if a server rejects extra request fields). Models whose reasoning level is already encoded in the model name (for example Gemini 4 variants such as `Neon Low`) hide this picker and use that model's own level directly. Low is the default and suits prompt work. Before v2.3.34 no effort was sent, so some models (Grok 4.6 and 4.7, for example) thought at their slow default and often timed out. Thinking models also get a longer timeout and extra room in their answer budget.

On Anthropic and OpenRouter Anthropic models, NovelAI V5 Enhance also enables ephemeral prompt caching for the static **Full** V5 system prompt block to reduce repeated input costs.

### Fallback models

For API-key providers, **Fallback models** lists up to 4 more models on the same provider, separated by commas. They are tried in order when the model above times out, is rate limited or its server fails. A refusal (bad key, missing model, content policy) is not retried on another model. Each provider remembers its own fallback list across switches. Sign-in companions (ChatGPT, Gemini) do not show it.

**Fall back to the local model** goes one step further: when the provider cannot answer at all, an installed local writing model answers instead (never DanTagGen), without the reference images.

## Hosted / Docker notes

- In GPU Docker builds you can point the assistant at a specific llama.cpp binary directory with the `MOOSHIEUI_LLAMA_BIN_DIR` environment variable.
- On multi-GPU hosts you may want to pin the llama server to a specific device (for example `CUDA_VISIBLE_DEVICES`) so it does not compete with ComfyUI.
- The model used by the assistant is configured by the deployment. If no assistant model is configured, a fallback tag-generation model may load instead.

## See also

- [[Prompting Guide]] for wildcards, presets, scheduling, and the rest of the prompt system.

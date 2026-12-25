# Gallery and Metadata

## Gallery

- **Persistent** - saved images and videos are discovered from the gallery directory; SQLite caches metadata. Saved items remain available across sessions, subject to retention settings. With **Manual save mode** enabled, finished results wait in the preview until you choose **Save to Gallery**; **Discard** drops an unsaved result.
- **Thumbnail grid** - responsive, sortable by date.
- **Lightbox** - click any image for full size: scroll-wheel zoom at the cursor, double-click to reset, Escape or click-outside to close. Deleting from the lightbox moves on to the next image (the previous one at the end of the list) instead of closing, so you can review and cull at full size. The metadata panel includes how long the image or video took to generate.
- **Image management** - rename, delete, copy to clipboard, and upscale from the gallery. In Detailed View, clicking any row opens the lightbox while the row keeps quick favourite, rating, board, and `···` overflow action controls. Deleting from a tile, a Detailed View row or the selection bar removes the images at once and shows a **Deleted N** toast with **Undo** for 7 seconds. The files only go to the bin when the toast closes, and **Undo** brings them back with their board, favourite and rating. Originals in a linked folder, and deletes from a right-click menu, ask **Delete this image?** first, and deleting more than 10 selected images asks before the toast. The lightbox trash button and the bottom panel's selection bar delete in one click for quick culling. Deleted images and videos go to the OS Recycle Bin (Windows), Trash (macOS), or desktop trash (Linux) rather than being permanently removed. If no usable bin is available, the file is deleted for good.
- **Touch screens** - tapping a tile opens the preview. To reach a tile's buttons, tap the **⋯** (Actions) button in its bottom-right corner; tap it again to close the tray. Keyboard focus inside a tile also shows the tray.
- **Video actions** - hover a still image for **Make video** (send it to a new video generation as the first frame) or **Add as video reference** (add it to the reference slots). See [[Video Generation]].
- **Use as Control** - loads a still gallery image into ControlNet and switches to Generate. See [[ControlNet and Style Transfer]].
- **3D** - on a still image, opens the 3D page with that image as the source. See [[Image to 3D]].
- **Boards** - sort images into named boards. **Create Board** adds one, **Assign board** on an image moves it there, and the **Board Filter** shows one board, **All Boards** or **Unsorted**, with each board's image count. With a board picked, **Rename board** and **Delete board** appear beside the filter. Renaming to an existing board's name merges the two, and deleting a board sends its images back to Unsorted. A row of board chips above the grid sets the filter in one click; drag a tile (or a selected tile, to move the whole selection) onto a chip to move it there. Past 10 boards the row shows the 8 with the most images (plus the selected one), and **More boards** opens a searchable list of every board with its count. The gallery can also be grouped by board. **Sort by Artist** assigns images to boards automatically from the artist tags in their prompts, with **Undo** in its toast. For an earlier sort, **Remove artist boards (N)** deletes the `@name` boards and sends their images back to Unsorted, also with Undo. Boards belong to your account and sync across devices.
- **Edit** - the Edit button on a gallery tile opens the built-in editor, which keeps the image's generation metadata on every save. See [[Image Editor]].
- **Edit in Photopea** - the pencil button in the lightbox opens the image in the embedded [Photopea](https://www.photopea.com/) editor. **File > Save** (Ctrl+S) inside Photopea saves the result back to the gallery as a new image; the original is kept. Photopea loads from photopea.com, so it needs an internet connection.
- **Compare** - hold any two images against each other in a slider, fade, difference or side-by-side view. See [[Image Comparison]].
- **Mode labels** - output records its generation mode, including Outpaint, Image Edit and video.
- **Transparent images and layer sets** - transparent RGBA results (such as Ming-Image Design or Layer runs) show a subtle checkerboard backdrop in the preview, gallery, and lightbox. **Group By > Layer sets** groups multi-layer Ming-Image Layer outputs together with `Layer N/total` badges.
- **Show Generation Time** - a checkbox in the gallery toolbar that displays each item's generation time directly on the grid and details view, instead of only on hover.

- **Large galleries** - only the rows near the screen are drawn, and thumbnails are cached on disk (up to 1 GiB), so galleries with thousands of images scroll and reopen quickly.

In hosted/multi-user mode regular users and moderators have isolated galleries. Their saved images and videos expire after 7 days by default; an admin can disable this with **Never auto-delete gallery images** in Settings > Gallery. The shared root gallery used by desktop/localhost/admin accounts is not expired by this cleanup. Account storage quotas are separate from expiry.

## Selecting and bulk actions

Every tile and Detailed View row has a checkbox (shown on hover, always shown on touch screens or once anything is selected). A plain click still opens the image.

- **Shift+click** selects a range, **Ctrl/Cmd+click** picks single images, **Ctrl/Cmd+A** selects everything the current filters show. **Escape** clears and **Delete** deletes. With **Group By** on, each group header has its own checkbox.
- **Arrow keys** move a cursor through the grid. **Shift+arrow** extends the selection, **Space** selects, **Enter** opens the image.
- The bar at the bottom moves the selection to a board, sets rating, favourite or NSFW, compares two images, or deletes.
- **Eagle** sends the selected images to Eagle when Eagle export is on. See [Eagle export](#eagle-export).
- **Export** (desktop) asks for a folder and writes a copy of every selected image there with its metadata embedded. Videos are copied as they are.

Changing a filter drops selected images it hides, so a bulk action never touches an image you cannot see.

## Eagle export

MooshieUI can send images to [Eagle](https://eagle.cool) through Eagle's local API. Turn it on in **Settings > Connection > Eagle export**; Eagle must be open on the same computer.

- **Send every image as it is saved** (on by default) sends each new image in the background, so a closed Eagle never slows a save. Turn it off to send only with the **Eagle** button in the selection bar.
- **Eagle folder ID (optional)** picks the Eagle folder; leave it empty to send to Eagle's inbox.
- **Test** reports Eagle's version, or says Eagle isn't reachable.

Eagle copies the original file, nothing is re-encoded. Tags come from the prompt with weights and emphasis removed, plus a `model:<name>` tag (up to 40 tags). The annotation holds the full prompt, negative and seed. Only the owner's own gallery is sent; on a shared server, other accounts' images never reach the owner's Eagle library.

## Finding repeats

The **Repeats** filter shows only images generated more than once with the same prompt, negative, seed, model, sampler settings and size, grouped per set with the oldest first. **Select extras** selects every copy but the oldest, ready to delete. Images from one batch share a seed but are not counted as copies of each other. This compares saved settings, not pixels.

Next to Repeats, **Near duplicates** groups visually identical or near-identical images using the perceptual hash (`fingerprint`) stored in the gallery index. Adjust **Diff <= N** (0 for exact hash match, 10 default) to widen or tighten matching, and use **Select extras** to mark all but the oldest copy in each cluster.

## Characters in the gallery

Once you have saved characters, the gallery matches them to images by the tags in each image's prompt, with no model run. A card tagged `1girl` only matches images with a girl; otherwise the character's name as a tag, or most of its identity tags (hair, eyes, ears and the like), make a match. NovelAI images are checked one character box at a time. Adjust **Match strictness** (30% to 100%, 70% default) beside the Character filter to tune how strictly traits must match.

- The **Character** filter shows each character with a count, and **Group By** can group by character. Detailed View lists the characters found under the file name.
- **Sort by Character** moves Unsorted images with exactly one character into a board named after it, with **Undo** in its toast. **Remove character boards (N)** takes those boards away again later. The counts in the Character filter are worked out in the background and appear once ready, so the gallery opens without waiting for them.
- **Scan for characters** runs the built-in tagger on images with no saved prompt (imports, stripped metadata), on the selection or on everything shown. Each image is tagged once and remembered. Over 100 images it asks first; while it runs the button shows **Stop scan (done/total)**. Linked folders and videos are not scanned.

## Folding the filters

The **Filters** button next to the search box folds the filter panel down to the search row. The choice is remembered, and a dot on the button shows when a folded filter is narrowing the gallery.

**Reset filters**, at the end of the board row, appears whenever a search or any filter is narrowing the gallery and clears all of them at once. Sort, grouping and view stay as they are. It stays visible with the filters folded.

## Search, favourites and NSFW

In v2.3.21 and later the gallery toolbar has a search box and more filters.

- **Search** looks through each image's prompt, model, LoRAs and file name. Every word must appear. `"red scarf"` in quotes matches the exact phrase, and `-hat` leaves out images that contain hat. The fields `neg:`, `model:`, `lora:`, `sampler:`, `scheduler:` and `file:` search one part only, for example `neg:blurry` or `model:illustrious`. `seed:`, `steps:` and `cfg:` take a number with `=`, `>`, `>=`, `<` or `<=`, for example `steps:>=30`. The **?** button next to the box lists the syntax.
- **Semantic search and Image Map** - switch **Search mode** from **Text / Metadata** to **Semantic** to search by natural language or find visually similar images using a local quantized CLIP model (`Xenova/clip-vit-base-patch32`, ~155 MB download via **Download CLIP Model (~155 MB)**). Choose **Index N images** / **Index N new**, then type a description, upload or drop an image into **Similar to image**, or use **Find Similar** on a tile, lightbox, or context menu. Choose **Image Map** to explore indexed images on an interactive 2D **Gallery Image Map** canvas (drag to pan, scroll to zoom, filter by cluster pills, click to open, Shift+click to find similar).
- **Favourites and ratings** - mark an image as a **Favourite** or give it 1 to 5 stars. Filter with **Favourites only** and the **Rating** filter, or sort by rating. In the lightbox, `1` to `5` set the rating, `0` clears it, `F` toggles favourite and `N` toggles NSFW.
- **NSFW** - images whose prompt contains one of the keywords in Settings > Gallery are flagged NSFW automatically, unless you have marked them yourself. The **NSFW** filter offers **Show all**, **Hide NSFW** and **Only NSFW**. **Blur NSFW** (off by default) blurs them in the gallery, the bottom strip and the image picker, and the lightbox covers them until you choose **Show NSFW image**.

Favourites, ratings and NSFW marks belong to your account and sync like boards, so browser and LAN users keep them across devices.

## Linked folders (desktop)

Settings > Gallery > **Linked folders** shows the images in other folders and their subfolders in the gallery without copying them. Search, ratings and boards work on them too, and they get thumbnails, metadata, the lightbox, copy and export. The **Source** filter switches between **All sources**, the **MooshieUI gallery** and each linked folder. Deleting a linked image asks first and moves the original file to the recycle bin. **Stop showing this folder** removes a folder without touching its files. Linked folders are not available in browser or LAN mode.

## Refresh gallery

MooshieUI v2.3.6 adds **Refresh gallery** to the toolbar. Use it after adding, replacing or deleting files outside the app. It reads the gallery directory again, refreshes metadata and thumbnails, adds newly discovered files and removes missing saved files. Unsaved results and saves already in progress are preserved. Refresh does not rename files or run the legacy metadata migration.

## Save format

**Format** inside the collapsible **Output** row in the sampler settings (alongside **Bit Depth** and **Watermark**) picks how generated images are written to disk.

| Format | Notes |
|--------|-------|
| **PNG** | The standard, widest support. |
| **JXL** | JPEG XL, lossless and roughly 40% smaller than PNG, with metadata in a SwarmUI-compatible XMP box. Not every viewer opens it. |
| **WebP** | Lossless (VP8L), smaller than PNG, and openable by any browser, phone or image viewer, so it suits images headed somewhere outside the app. |

WebP has no 16-bit mode, so choosing it locks **Bit Depth** to 8-bit and the 16-bit button explains why. Exporting a WebP out of the gallery keeps the original file rather than converting it.

## Metadata embedding

Generation parameters are embedded into your saved images so they can be read back later.

- **PNG text chunks** - standard tEXt metadata, and UTF-8 iTXt when the prompt contains characters tEXt cannot hold (Japanese, Chinese, Korean, emoji). Reading also handles iTXt and compressed zTXt, so images written by other tools that use them are not treated as having no metadata. Pre-existing non-`parameters` chunks (such as ComfyUI `prompt`/`workflow` or `Author`) are preserved.
- **Stealth alpha** - parameters are always hidden in the least-significant bits of the alpha channel alongside container chunks on opaque PNG and lossless WebP saves, exports and clipboard copies (falling back to container chunks when an image has real transparency). It is readable client-side without a server round-trip.
- **IPTC AI disclosure** - every saved or exported PNG, NovelAI PNG, WebP, JXL, MP4 and AVIF includes an IPTC `DigitalSourceType` declaration (`trainedAlgorithmicMedia`) in XMP so standard inspectors and platforms can identify AI-generated media. Any pre-existing XMP properties on the file are merged and kept intact.
- **JPEG XL (JXL)** - SwarmUI-compatible JSON goes in an `xml ` box alongside the IPTC XMP box (preserving any pre-existing non-JSON XMP properties).
- **WebP** - parameters are stored as an EXIF UserComment following the A1111 convention, alongside stealth alpha, preserved ICC profiles and the IPTC `XMP ` chunk, so exiftool, CivitAI and the usual web UIs read them back.
- **NovelAI PNGs** - original provider text chunks and NovelAI's own stealth data survive saving, clipboard copying and face-detail compositing, so novelai.net still recognises the file. To show it was made with MooshieUI and mark AI provenance, the app splices a small `MooshieUI` text chunk and an `XML:com.adobe.xmp` `iTXt` chunk at the end of the file (without touching pixels, `IDAT`, NovelAI chunks or NovelAI stealth alpha). Copying or exporting the same image again never adds duplicates. The metadata panel shows **Source: MooshieUI (NovelAI)** for these and **NovelAI** for images straight from novelai.net, while the settings still come from NovelAI's own data. The import dialog understands their characters and NovelAI options. See [[NovelAI Backend]].

## Image Info

The **Image Info** panel shows the generation parameters for the selected image in the gallery lightbox or details view.

- **Stable field order** - fields appear in the same order on every image, regardless of how they were saved.
- **Choose fields** - the button in the Image Info header opens a **Fields** editor where you can hide individual fields and drag them to reorder them. The choice is remembered.
- **LoRAs one per line** - each LoRA appears on its own line, with the weight shown in a small coloured pill.

## Video metadata and export

Gallery videos retain generation parameters and timing. Export supports MP4, animated WebP, AVIF and GIF; MP4 keeps audio. Each has a metadata carrier, and MP4/AVIF also receive an XMP box. Sharing or re-encoding can remove metadata, so retain the original when you need to recover settings. See [[Video Generation]] and the [metadata-carrier reference](https://github.com/Mooshieblob1/MooshieUI/blob/main/docs/METADATA_CARRIERS.md).

## Remix and Reuse Settings

On a saved gallery image, **Remix** restores its settings with a new random seed. **Reuse Settings** also restores the saved seed. In v2.3.7 and later, both actions restore the saved LoRA list, including separate model and CLIP strengths of zero. Restoring an image made without LoRAs clears the current LoRA selection.

Only LoRAs present in the connected server's loaded model list are restored. Missing LoRA files are skipped. **Reuse Seed** changes only the seed and leaves your LoRA selection alone.

## Invisible watermark and fingerprint

Text chunks and stealth alpha are lost when a site re-encodes an image, it is resized, or someone screenshots it. Two invisible layers let a stripped copy find its gallery record, which still holds every setting.

- **Fingerprint** (always on, no setting): every gallery save stores a perceptual hash in the gallery index. Nothing in the image file changes.
- **Watermark** (off by default): the **Watermark** Off/On toggle under **Output** in the sampler settings hides an invisible ID in the pixels of every saved image, with no visible change. The first use downloads about 65 MB. NovelAI PNGs, 16-bit images, videos, images under 256 px and JXL saves are not marked.

When you drop or open an image with no metadata of its own, MooshieUI reads the watermark, then looks for the closest fingerprint among the images in your own gallery folder, and restores that image's settings. The toast says **Restored ... from the watermark** or **Restored ... from a gallery match**. A MooshieUI watermark with no record in your gallery shows **Made with MooshieUI, but not in your gallery**.

## Drag-and-drop remix (metadata import)

Drag or paste a previously generated image into MooshieUI to read its embedded settings. It understands SwarmUI JSON (`sui_image_params`, including `loras`, `loraweights`, and `loratencweights` arrays), A1111-style text and NovelAI metadata; NovelAI imports offer a choice of fields to restore. Imported checkpoint and LoRA names resolve against your installed files (matching relative paths or basenames without extensions), and quality-tag stripping only removes tags that **Auto-apply quality tags** would re-inject for the imported checkpoint's family. PNG parsing can happen client-side; other formats are read by the app. An image without metadata can still be matched to your gallery (see Invisible watermark and fingerprint above). Missing metadata cannot restore an original img2img source or guarantee identical pixels.

Imports normally adopt the image's aspect ratio at your current resolution rather than replacing the pixel dimensions. Inpainting aligns the canvas to the image, a direct drop onto Dimensions explicitly requests its size, and resolution locking changes the import behavior. See [[Generation Basics]].

This pairs well with image interrogation and the dedicated [[Image Tagger]] tab (see [[Prompting Guide]] and **Open in Tagger** in gallery/lightbox menus) when you want to recover tags from an image that has no embedded metadata.

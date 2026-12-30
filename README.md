<!-- plugin-news -->
## What’s new in Page Notes · upstream snapshot 5876d17

This fork documents installation and usage of the original plugin and sticker packs. No separate plugin build was published.

[Changelog](CHANGELOG.md) · [Release details](RELEASE_NOTES.md) · [Setup and update notes](RELEASE_NOTES.md)
<!-- /plugin-news -->

# Page Notes for KOReader

Add text notes and stickers to book pages using touch controls. This is **seshakiran’s personal fork** of [toastiez/pagenotes.koplugin](https://github.com/toastiez/pagenotes.koplugin).

**Original author: [toastiez](https://github.com/toastiez).** The original copyright, MIT license, Git history and [upstream README](UPSTREAM_README.md) are preserved.

## What this copy contains

The plugin code and sticker packs match upstream revision [`5876d17`](https://github.com/toastiez/pagenotes.koplugin/commit/5876d17ad38af09dc12c20a3b30aead1b9bf579b). This fork adds clearer installation and usage documentation.

That revision was installed on the originating **Viwoods AiPaper Mini** at `/koreader/plugins/pagenotes.koplugin`. All **100 installed files**, including **96 sticker files**, were read back and compared byte for byte. This verifies the transfer; actual rendering and editing still need a check in a book on the device.

## Features

- Place text notes and stickers beside passages.
- In EPUBs, anchor notes to words so they follow the text after a font-size change.
- In PDFs, anchor notes to a page position.
- Move, resize and rotate notes; adjust text fonts, alignment and backgrounds.
- Show or hide notes without deleting them.
- Add your own sticker packs.

## Install on Viwoods

1. Fully close KOReader and connect the reader in USB **File Transfer** mode.
2. Download this repository using **Code → Download ZIP**, then extract it.
3. Rename the extracted repository folder to **`pagenotes.koplugin`**. The folder must directly contain `main.lua`, `_meta.lua` and `packs/`.
4. Copy it into **`/koreader/plugins/`** on the Viwoods.
5. Restart KOReader and open a book.

The final path should be:

```text
koreader/
└── plugins/
    └── pagenotes.koplugin/
        ├── main.lua
        ├── _meta.lua
        └── packs/
```

On other devices, use the `plugins` folder inside their KOReader data directory. Before upgrading, back up an existing plugin folder and any custom packs stored inside it. Keep book `.sdr` folders and KOReader settings when replacing plugin code.

## Add a note or sticker

1. Select a few words in a book using a long press and drag.
2. Tap **Note / sticker** in the selection popup.
3. Choose a sticker, or choose **Text note**, type your note and tap **Place**.
4. Adjust it in edit mode, then tap **Done** to return to reading.

You can also open **Tools → More tools → Page notes**. A single-word long press may open KOReader’s dictionary, so selecting several words is the easiest first check.

For a touch shortcut, open **Settings → Taps and gestures → Gesture manager**, choose a gesture, then select one of these actions under **General**:

- **Page notes: add note or sticker**
- **Page notes: edit notes**
- **Page notes: show / hide notes**

## Edit notes

Open **Edit notes**, then tap a note to select it. Drag it or use the arrow controls for precise movement. Use **Smaller / Bigger**, rotation, font and alignment controls as needed. **Delete** asks for confirmation. Tap **Done** when finished; ordinary reading taps then pass through to the book.

The editing toolbar and note popup can be dragged if they cover the area you need.

## Storage and backups

| Data | Location |
| --- | --- |
| Placed notes and stickers | The book’s `.sdr/metadata.lua`, under the plugin’s own `pagenotes` setting |
| Text defaults and enabled packs | `koreader/settings/pagenotes.lua` |
| Recommended location for custom packs | `koreader/pagenotes/packs/<pack name>/` |
| Bundled packs | `koreader/plugins/pagenotes.koplugin/packs/` |

Back up the book’s metadata along with its highlights, and back up custom sticker images separately. Each custom pack is a folder containing PNG, JPG or SVG files. Transparent PNGs are a useful starting point. Keep custom packs outside the plugin directory so plugin updates can replace bundled packs safely.

## Compatibility and limits

The original author tested on a **Kindle Paperwhite 6**. Installation on the Viwoods was file-verified; this fork does not claim tested rendering on every Viwoods or Boox model.

Upstream notes these limitations:

- Notes on the second page of a two-page landscape layout may not appear.
- Large stickers at non-right angles can be slower to render.
- E-ink dragging can be uneven; the nudge arrows help with final placement.

See the [original README](UPSTREAM_README.md) for the author’s complete guide and examples.

## Credits and license

**Plugin design and implementation: toastiez.** Original project: [toastiez/pagenotes.koplugin](https://github.com/toastiez/pagenotes.koplugin).

The author describes the sticker collection as a mix of their own drawings and third-party imagery they edited and cleaned up. That provenance is retained in the [upstream README](UPSTREAM_README.md); this fork does not claim authorship of those images.

Plugin code is distributed under the original [MIT license](LICENSE), including **Copyright © 2026 toastiez**. This personal fork’s contribution is documentation and deployment notes. It is a community plugin, independent of KOReader’s official releases.

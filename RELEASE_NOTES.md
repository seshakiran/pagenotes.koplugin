# Page Notes: documented upstream snapshot

Current documentation for `codex/viwoods-readme` at `d127c69`. This update explains existing behavior; it does not change plugin code, release assets or version numbers.

This fork retains toastiez's plugin code and sticker packs from upstream revision **5876d17**. Its local contribution is installation and usage documentation; there is no tagged release in this fork.

Select several words, choose **Note / sticker**, then choose a sticker or **Text note → Place**. Use edit mode to move, resize or rotate it and finish with **Done**. The alternative menu is **Tools → More tools → Page notes**.

EPUB notes anchor to text; PDF notes anchor to page positions. Per-book data lives in the book's sidecar metadata. Put custom sticker packs outside the plugin folder, under `koreader/pagenotes/packs/`, so code updates do not replace them. Back up sidecars and settings before installation.

The prior installation was verified by file readback; rendering/editing on every device is not established. Two-page landscape layouts and rotated large stickers have known limits. Original MIT attribution remains with toastiez.

See [README](README.md) for setup and the existing changelog, where available, for historical changes. Original author credits and licenses remain applicable.

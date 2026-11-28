# Vortex — cloud sticker library

This repository is the sticker library for the **Vortex — Audio Sticker
Maker** Android app. The stickers are NOT bundled inside the app any
more: the app reads `stickers.json` from this repo, shows the
thumbnails, and downloads a sticker's WebP + OGG pair the first time it
is tapped (after that it is cached on the phone and works offline).

**Publishing a new sticker needs no app update** — just:

1. Add the animated WebP (512×512) and its OGG (Opus) sound to
   `stickers/`, using the next free numbers
   (`sticker_NNN.webp` / `sound_NNN.ogg`).
2. Add a poster-frame JPG (about 256 px wide, first frame of the
   sticker) to `thumbs/` with the matching name
   (`sticker_NNN.jpg`).
3. Append one entry to `stickers.json`:

```json
{
  "name": "My Sticker",
  "webp": "stickers/sticker_041.webp",
  "ogg": "stickers/sound_041.ogg",
  "thumb": "thumbs/sticker_041.jpg",
  "animated": true,
  "seconds": 5
}
```

The app picks the new sticker up automatically the next time the
Library is opened or refreshed.

## Layout

- `stickers.json` — the manifest the app fetches
  (`https://raw.githubusercontent.com/qasima1i/vortex-stickers/main/stickers.json`).
- `stickers/` — the WebP + OGG pairs (40 stickers).
- `thumbs/` — one poster-frame JPG per sticker, shown in the grid.

All paths in the manifest are relative to the repository root.

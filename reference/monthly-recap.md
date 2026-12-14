# Monthly recap video

A standalone, repeatable workflow for the monthly "tattoos I worked on this
month" post: a fast-cut, vertical montage of this month's photos, **silent** so
you add the music track in Instagram / Facebook.

This is **not** the ad pipeline — no stages, no review gates, no fal.ai, no cost.
It reuses only the local tooling (`uv`, `ffmpeg`).

## Folder layout

One folder per month under `work/monthly-recap/`:

```
work/monthly-recap/2026-11/
  photos/        <- drop this month's photos here (jpg / png / webp)
  crops.json     <- written by the crop UI (per-photo crop + order)
  recap.mp4      <- the finished video
```

## Steps

**1. Drop the photos.** Put the month's photos in `photos/`. Any mix of portrait
and landscape is fine — you crop them next.

**2. Crop each photo.**

```bash
uv run tools/crop_ui.py work/monthly-recap/2026-11
```

Opens a local web page. For each photo, drag the aspect-locked box to frame the
tattoo, use **Prev/Next** (or ← →) to move through them, reorder with the ▲▼
buttons on a thumbnail, and **Exclude** any you don't want. Click **Save
crops.json** (or Ctrl+S) when done. Nothing leaves your machine — it's a local
server on `127.0.0.1`.

- `--aspect 1:1` for a square feed post (default is `9:16` for Reels/Stories).
- `--port 8800` if 8765 is busy.

**3. Build the video.**

```bash
uv run tools/build_recap.py work/monthly-recap/2026-11
```

Writes `recap.mp4` (1080×1920, silent) **and** `description.txt` (the post
caption). Knobs:

| Flag | Default | Effect |
| --- | --- | --- |
| `--seconds 0.4` | 0.4 | seconds each photo is on screen |
| `--target 15` | — | fit all photos into a 15s clip (overrides `--seconds`) |
| `--crossfade 0.1` | 0 (hard cuts) | brief dissolve between photos |
| `--caption "…"` | auto | override the on-video overlay text |
| `--month November` | from folder | month used in the caption and description |
| `--no-caption` | off | build without the on-video overlay |
| `--no-description` | off | skip writing `description.txt` |
| `--description-seed foo` | folder name | re-roll the description wording |
| `--aspect`/`--width`/`--height` | 9:16 / 1080×1920 | frame size |
| `--fps 30` | 30 | frame rate |

**On-video overlay.** Every build burns a caption into the lower third —
**"Tattoos people are getting removed in \<Month\>"** — with the month taken from
the folder name (`2026-11` → November). It's bold **orange** text with a black
outline and drop shadow so it stays readable over any photo. Change the wording
with `--caption`, or turn it off with `--no-caption`.

**Post description.** Each build also writes `description.txt` — the ready-to-paste
Instagram/Facebook caption (hook, SEO search terms, the "individually owned, not
a chain" line, location, Book-Now CTA, and hashtags). The wording is **varied
slightly each month** (seeded by the folder name, so it's stable per month but
different month to month). Don't like a given month's phrasing? Re-roll it with
`--description-seed <anything>`, or just edit the file.

**4. Post.** Upload `recap.mp4` to Instagram/Facebook, add your music, and paste
`description.txt` as the caption.

## Notes

- If you skip the crop UI, `build_recap.py` center-crops every photo to fill the
  frame, so it still works — the UI just gives you control over the framing.
- Crops are stored as fractions of each source image, so re-running the build at
  a different size (e.g. `1:1`) reuses the same framing.
- To change the caption copy itself (hooks, hashtags, the offer), edit the
  `DESC_*` lists near the top of `tools/build_recap.py`.

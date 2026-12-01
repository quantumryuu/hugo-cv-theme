# Changelog

All notable changes to this theme. Sites following the `v1` branch receive every `v1.x` release automatically.

Format: `## vX.Y.Z — YYYY-MM-DD`, then what changed and, for breaking releases, what site owners must do.

## v1.0.1 — 2026-12-01

- Mobile (≤ 640px): much less cramped. Thinner timeline gutter and smaller icon dots, slimmer cards and bullet indent (about 25% more width for text), smaller photo and headings, tighter spacing in all three layouts.

## v1.0.0 — 2026-12-01

First release.

- Single-page CV rendered entirely from `data/cv.yaml`.
- Layouts: `centered`, `card`, `hero` (selected with `layout:` in `cv.yaml`).
- Profile: photo (auto-cropped, WebP), optional headline, location, icon links, CV download button.
- Generic timeline sections with title, organisation, date badge, bullets, text, per-item icon and `muted` style.
- Dark default palette with automatic light variant; print styles; responsive.
- Favicon / web-manifest links added only when the files exist in the site.
- Readable build errors for unknown layout or missing photo/cover.

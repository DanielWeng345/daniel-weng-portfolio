# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Daniel Weng's personal portfolio site — a single-page static Astro site aimed
at recruiters/hiring managers evaluating him for mechanical engineering
roles. Read `PRODUCT.md` (who it's for, what it must prove) and `DESIGN.md`
(the visual system) before making changes — they're the source of truth for
content and design decisions, not this file.

## Commands

```
npm install       # install deps (first time / after pulling changes)
npm run dev        # start dev server at http://localhost:4321
npm run build      # production build to dist/
npm run preview    # serve the built dist/ output locally
```

There is no test suite and no linter configured.

Node.js, Git, and FFmpeg were not preinstalled on this machine — all three
were installed via `winget` (OpenJS.NodeJS.LTS, Git.Git, Gyan.FFmpeg).
FFmpeg is only needed for one-off media prep (e.g. compressing a source
video down to a small GIF for a `card__figure` photo — see Architecture);
it's not a build dependency. If `node`/`npm`/`git`/`ffmpeg` aren't on PATH
in a fresh shell, refresh it with:
```powershell
$env:Path = [System.Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("Path","User")
```

### Design linting

`impeccable` (github.com/pbakaus/impeccable) is installed as a project skill
at `.claude/skills/impeccable/` — it's an AI-design-guidance system (not an
npm package of this app). Its deterministic anti-pattern detector requires
`htmlparser2`, `css-select`, `css-tree`, and `domutils`, which are installed
as devDependencies here specifically so the detector can run at full
fidelity (without them it silently degrades to a weaker regex fallback).
Run it against the built output after any visual change:
```
npm run build
node .claude/skills/impeccable/scripts/detect.mjs --json dist/index.html
```
A clean run returns `[]`. Findings are advisory tells for AI-generated-design
smells (overused fonts/colors, em-dash overuse in body copy, low contrast,
etc.) — fix what's real, use judgment on the rest.

## Architecture

This is currently a **single-file site**: `src/pages/index.astro` contains
the entire page — content data (frontmatter JS objects for experience,
projects, education, skills), markup, a scoped `<style>` block, and an
inline `<script>`. There are no shared components yet; if the site grows
past one page, extract repeated pieces (the title-block header, page-rail
nav, card component) into `src/components/` before duplicating markup.

The page is **paged, not a long scroll**: each top-level section is a
`min-height: 100svh` panel with CSS scroll-snap (`[data-sheet]` attributes
number them 1–6), a sticky title block stays pinned across pages with a
live `SHEET n OF 6` counter (the title block's *only* field now — DWG NO./
SCALE/REV/name were cut; see `DESIGN.md`), and the old top-of-page BOM nav
is now a persistent fixed page-rail (`.bom`, right side desktop / bottom
strip mobile) whose tabs pop a tooltip with both the section name and a
short `desc`. The `<script>` block drives all of this: sticky-header height
measurement, the IntersectionObserver that tracks the active page,
Up/Down/PageUp/PageDown paging, and — separately — the Experience section's
tab-switching logic. Read `DESIGN.md`'s Layout/Motion sections before
touching any of this; it's easy to break the snap/sticky/rail interplay by
changing one piece in isolation.

The **Experience section is a deliberately-more-prominent "feature"
section** (`.sheet--feature`/`.card--feature`) than Other Projects: wider
container, larger type, a vertical ARIA tablist (one employer at a time,
`experience[i].tabLabel` drives the tab text, plus a `desc` shown next to
the date) instead of stacked cards, and a bigger photo-evidence gallery per
entry. Other Projects intentionally stayed plain (stacked cards, no photo
gallery, narrower container) — that contrast is the point, not an oversight.

Each `experience[i].images` is an array of `{ src, alt, caption, video? }`,
rendered as one `.card__figure` panel per photo (`.card__figures` is a grid,
`repeat(auto-fill, minmax(210px, 1fr))`, filling left-to-right before
wrapping — a lone photo still spans the panel's full width via
`.card__figure:only-child`). FIG. numbers are computed once in the
frontmatter (`figCount`/`e.figs`) as a running total across the *entire*
experience array, not per card — so a card with an empty `images` array
still reserves the next number and shows a dashed "Photo pending"
placeholder, and adding a photo to an entry pushes every later FIG. number
up by one. The `.exp-layout` tab-list column and `.card--media` photo-panel
column are both `clamp()`-based, not fixed px, specifically so this
two-column layout degrades gracefully instead of overflowing past the
sheet's edge into the fixed `.bom` page-rail at in-between viewport widths
(tested empirically via an embedded same-origin iframe at a range of
widths, since the sandboxed dev browser here can't itself be resized —
see the `.sheet, .signoff` right-padding reserve too, sized to the rail's
own footprint).

Clicking any non-pending figure opens it in a centered lightbox
(`#lightbox` + friends, near the end of `<body>`, wired up in the final
block of the `<script>`) — Escape/backdrop-click/✕ close it, focus returns
to the clicked figure, and the `.bom` rail plus the sticky title block
`visibility: hidden` themselves while it's open (`html.lightbox-locked`) so
nothing competes with the close button.

Caltech's figure is a video (`fig.video: true`), not a photo: an autoplay/
muted/loop/playsinline `<video>` in the card, swapped with the lightbox's
own hidden `<video id="lightboxVideo">` (kept alongside `#lightboxImg`,
toggled by `data-lightbox-video` on the trigger) when opened. It's encoded
from the source field-test video via `ffmpeg` (see Commands) — **encode
with `-pix_fmt yuv420p` and an explicit full→limited range conversion**
(`scale=...:in_range=full:out_range=limited,format=yuv420p` + `-color_range
tv`), not just `-pix_fmt yuv420p` alone: this source is full-range
(`yuvj420p`/`color_range=pc`), and libx264 silently preserves that range
tag even when the pixel format looks right, which stalls Chrome's decoder
(`readyState` stuck at 0 forever, no error fired) while `ffprobe`/`ffmpeg`
report the file as perfectly valid. Cypress's figures are CAD/spreadsheet
screenshots (PNG).

All page content (name, dates, bullet points, skills) is sourced from
`Resume (Engineering).pdf` (latest known copy at
`C:\Users\Daniel\Downloads\Resume (Engineering) (3).pdf`, synced 2026-12-04),
transcribed verbatim into the frontmatter data arrays in `index.astro` — do
not invent or embellish facts there; update PRODUCT.md's "Evidence on Hand"
section first if the underlying facts change, then sync `index.astro`.
Resume v3 swapped AutoCAD for SOLIDWORKS under CAD skills and added a
co-authored publication (CSF: Contextual Safety Filtering for Motion
Generators, SPAIS Workshop at CoRL 2026) under the Caltech entry, rendered
via `experience[i].publication` and `.card__pub` — both are reflected on the
site. Two other resume-v3 changes were deliberately NOT applied, per
Daniel's explicit request (2026-12-04): languages stays "Mandarin Chinese,"
not "Shanghainese" (resume v3 had briefly reinstated it), and the Electric
Skateboard project stays in Other Projects even though resume v3 dropped it
from PROJECTS. Don't resync those two fields from a future resume PDF
without checking with Daniel first — the site is intentionally ahead of/
divergent from the resume there.

The visual direction (graphite ground, electric-blue accent, Archivo +
JetBrains Mono type, "engineering drawing sheet" metaphor: title block, BOM
page-rail, dimension-line dividers, parts-list-style project cards) is
recorded in full in `DESIGN.md`. Preserve that system when adding sections
rather than introducing new colors/components ad hoc — extend the existing
CSS custom properties (`--graphite-950`, `--ink`, `--accent`, etc., named
hue-agnostically on purpose in case the accent hue changes) defined in
`index.astro`'s `:root` block.

The hero is text-only (kicker, name, subtitle, location, Contact + Resume
buttons) — no headshot or hero art. Two earlier hero-art directions (a
hand-authored exploded-bolt SVG, then a procedurally-generated spinning
ASCII gear/hex-bolt built with a small isInsideX/buildXFrame generator in
the frontmatter plus a frame-cycling `<script>`) were both tried and then
removed; if hero art comes back, generate it rather than resurrecting
either of those from history. See `PRODUCT.md` / `DESIGN.md` "Open items"
for what photos are still missing (headshot, Other Projects).

The Resume button (`/Daniel-Weng-Resume.pdf`) opens a copy of
`Resume (Engineering).pdf` placed in `public/` under a cleaner name — keep
that file in sync if the source resume changes.

## Deployment

Not yet configured. The Astro `output: 'static'` build in `dist/` is
deployable as-is to Vercel, Netlify, or GitHub Pages; no target has been
chosen (see `PRODUCT.md` under Capabilities and Constraints).

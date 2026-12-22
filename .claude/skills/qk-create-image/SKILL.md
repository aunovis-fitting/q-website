---
name: qk-create-image
description: Create pictures with AI for pages of a Q!Klaros Publisher website, in the image style chosen for its design (sketch, symbol, flat illustration, line art, isometric, abstract). Use when asked to create, draw or generate a picture for a page or for all pages below a page of the sitemap in publisher.json.
---

<!-- Written by Q!Klaros Publisher; it is replaced when Q!Klaros Publisher is updated. Change the image style with "Choose Image Style…" in the side bar, not here. -->

# qk-create-image

Creates a picture for pages of the sitemap of this website, in the image style of the website, and makes it the picture of the page (shown on its tile and as its banner after "Publish").

## Arguments

`/qk-create-image <page> [--below] [--replace | --replace-ai]`

- `<page>`: the `page` path of a sitemap entry in `publisher.json` (e.g. `sales/handbook`), `@start` for the start page (its picture is the hero of designs with one), or `*` for the whole sitemap.
- `--below`: also every entry below that page, at all levels.
- `--replace`: also pages that already have a picture. Without it, only pages without a picture get one.
- `--replace-ai`: also pages whose picture was drawn by AI (`picture.author` is `Claude (AI)`), e.g. after the image style was changed; pictures of other authors stay.
- Without arguments: ask for which page.

## Steps

1. Read `publisher.json` in the root of the repository. If `themes/<design.theme>/qk-design.json` exists, the design is an own copy: use its `basedOn` as the design below. The image style is `design.imageStyle`; if it is missing, use the default of the design: `qkpublisher-basic`: `flat`, `qkpublisher-portal`: `isometric`, `aunovis-1`: `abstract`; otherwise `flat`. Take the palette of `design.theme` from the table below.
2. If the style is not drawn as SVG (column "Made by"), stop: tell the user that this style needs an image model that is not connected yet, and that "Find Picture…" in the side bar finds photos meanwhile.
3. Collect the entries: the entry whose `page` is `<page>` (for `*` the start page and all entries; for `@start` only the start page), with `--below` also all entries in its `children`, recursively. Skip entries with `link` (they show the picture of their target). Without `--replace`, skip entries that have `picture`; with `--replace-ai` keep those whose `picture.author` is `Claude (AI)`. If no entry is left, say so and stop.
4. For each entry find its subject:
   - Own page: read `_site/<page>/_index.md` – the title (leading `#` heading, else front matter `title`) and the first paragraphs.
   - Knowledge node (`node` set): read the start page of `_knowledge-nodes/<node>/` (`_index.md` or `index.md`) the same way. Never change anything in `_knowledge-nodes/`.
   - Start page: read `_site/_index.md`; with no text, use the `title` of `publisher.json`.
   Decide in one sentence what the picture shows: a concrete, positive motif for the subject, not the words of the title. Pages of the same parent should differ in motif but clearly belong together.
5. Draw the picture as SVG following the rules of the style and the SVG rules below. Write it to `_pictures/ai-<page with "/" replaced by "-">.svg` (overwrite only with `--replace` or `--replace-ai`).
6. Set the picture of the entry in `publisher.json` (for the start page in `start.picture`, creating `start` if needed; its file is `ai-start.svg`): `"picture": { "file": "ai-….svg", "author": "Claude (AI)" }`. Keep everything else of the file unchanged (2-space JSON indentation, order of keys). For an own page and the start page also set `image:` in the YAML header of its text (`_site/<page>/_index.md`, `_site/_index.md`) to the path of the picture relative to that file, e.g. `image: "../../_pictures/ai-sales-handbook.svg"`; the header shows the picture and Q!Klaros Publisher publishes what stands there. If the entry had another picture file before that no other entry and not `design.logo` uses, delete that file from `_pictures/`.
7. Report the pages that got a picture with one line on each motif, and say that "Publish" in the side bar puts them online.

## SVG rules

- `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 900" width="1600" height="900">` – landscape 16:9; keep the motif in the middle 1200 × 700, tiles may cut the edges.
- Fill the whole background (first element a `<rect width="1600" height="900">`).
- No text, letters or numbers in the picture (the website may be in any language and the title is shown beside it).
- Only shapes, paths, gradients, `<g>`, `<defs>`, `<use href="#…">`, `<clipPath>`, `<mask>`, simple `<filter>` (blur, offset). No `<script>`, no `<foreignObject>`, no event attributes (`onload` …), no links or references to other files or addresses, no embedded bitmaps, no fonts. Q!Klaros Publisher refuses SVG pictures that break this.
- At most about 60 KB; use `<use>` for repeated forms.
- Colours from the palette (and tints of them, and white); the accent colour for the focus of the picture.

## Styles

| Style | Name | Made by | How to draw |
|---|---|---|---|
| `flat` | Flat illustration | SVG by you | A small scene that shows the subject of the page with simple geometric shapes and people/objects reduced to basic forms. Flat fills only: no outlines, no gradients, no shadows except one flat ground shadow. 3–5 colours of the palette on a light background. Generous empty space. |
| `symbol` | Symbol | SVG by you | One large pictogram in the centre (about 45 % of the height) that stands for the subject of the page, built from a few bold geometric shapes with rounded joins, like a modern icon. Accent colour for the pictogram, a soft circle or rounded square in a light tint behind it, plain light background. Nothing else. |
| `sketch` | Sketch | SVG by you | A hand-drawn sketch of the subject: dark grey strokes (stroke-linecap round) that look drawn by hand – slightly wavy paths, a few doubled strokes, light hatching for shade. Accent colour only as one or two loose marker highlights. Off-white paper background (#FBFAF7). |
| `line-art` | Line art | SVG by you | Clean line art of the subject: strokes of one weight (6–8 px), no fills except small accent areas, round caps and joins, the main colour for lines, the accent colour for one or two details. White background. |
| `isometric` | Isometric | SVG by you | An isometric view (30° axes) of objects that stand for the subject – buildings, machines, screens, boxes, people as simple figures – on a light floor plate. Each solid has three flat faces in light, middle and dark tints of a palette colour. No outlines, no perspective. |
| `abstract` | Abstract | SVG by you | An abstract composition without recognisable objects: diagonal bands, circles and polygons in the palette, a few linear gradients, overlapping with transparency (opacity .6–.9), dark or light background. The mood fits the subject (calm, technical, dynamic) but shows nothing concrete. |
| `photo` | Realistic photo | not yet – stop | Photo-realistic picture. Not created by the skill yet. |
| `3d` | 3D render | not yet – stop | 3D render with soft light. Not created by the skill yet. |

## Palettes (main, accent, second accent, text, background tint)

| Design | Colours |
|---|---|
| `qkpublisher-basic` | #6F8F00, #2F5D8A, #E8A33D, #1F2328, #F3F5EE |
| `qkpublisher-portal` | #1F2A24, #6FAE1E, #A6D40A, #1F2328, #F5F7F4 |
| `aunovis-1` | #333333, #C00078, #5CBC00, #262626, #F4F4F4 |
| any other design | #2F5D8A, #E8A33D, #5CA08E, #1F2328, #F4F5F7 |

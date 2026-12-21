# PNG to SVG Logo Conversion

How to turn PNG logos into clean SVGs, and how to design logos so they need no conversion.
AOSSIE keeps its logos as SVG; PNGs are only exported fallbacks.

## Why SVG

A PNG is a fixed grid of pixels: it blurs when scaled and is typically 150–500 KB. An SVG is made
of paths: it scales without loss, is typically 1–10 KB for a logo, can be edited as text and can be
styled with CSS (e.g. dark and light modes).

## Avoid naive online converters

Many free "PNG to SVG" sites produce bad files:

- **Wrappers** embed the PNG inside an SVG (`<image href="data:image/png;base64,…">`). The file is
  as large or larger, still pixelates and cannot be edited.
- **Naive tracers** produce thousands of tiny polygons: 500 KB–2 MB, rendering gaps, slow pages and
  files that are hard to edit.

Automatic tracing is only acceptable for very simple, flat, sharp-edged graphics. Complex logos
need manual reconstruction.

## Automatic tracing (simple, flat logos)

- **Adobe Illustrator:** import the PNG, select it, open **Window → Image Trace**, choose mode
  **Colour** (or the **Logo** preset), click **Trace**, then **File → Export → Export As → SVG**.
- **Inkscape:** **File → Import**, select the image, **Path → Trace Bitmap** (`Shift+Alt+B`).
  Use **Single scan** (threshold about 0.45) for one-color logos, or **Multiple scans** with one
  scan per logo color and **Remove background** checked. Apply, ungroup (`Ctrl+Shift+G`) and run
  **Path → Simplify** (`Ctrl+L`).
- Quick alternatives: [Adobe Express](https://www.adobe.com/express/feature/image/convert/png-to-svg),
  Vectorizer.ai, SVGcode.

## Manual reconstruction (best quality)

**Simple logos, in Figma.** This needs some practice with the Pen tool.

1. Create a frame of the target size (the
   [Logos Hub](https://www.figma.com/design/cQCpSQv0M6FAc62ncunx8s/Logos?node-id=0-1&t=8pZG0veAJXDpYwI0-1)
   uses 360×360 px), paste the PNG in it, set it to 50% opacity and lock it.
2. Build the geometry from shapes (Rectangle `R`, Ellipse `O`, Polygon), not freehand, and combine
   them with Union, Subtract, Intersect and Exclude.
3. Draw the remaining curves with the Pen tool (`P`): anchors only at the extreme points of curves,
   handles kept horizontal or vertical (`Shift`-drag), as few nodes as possible.
4. Fill with the exact [brand colors](../Brand/Brand.md#colors) and export the frame as SVG.

**Complex logos** (gradients, shadows, depth): build the base shapes in Figma, paste them into
Illustrator, recreate depth with vector gradients (including Freeform), **Object → Path → Offset
Path** and stacked fills in the Appearance panel, then **Object → Expand Appearance** and export as SVG.

## Designing new logos as vectors

- Design in a vector tool (Figma, Illustrator, Inkscape, Affinity Designer), never in a raster
  tool such as Photoshop, Paint or Canva without vector export.
- Use a square canvas (e.g. 360×360 or 512×512 px) with snap to pixel grid, and check the exported
  SVG for long fractional coordinates.
- Convert text to outlines (Illustrator `Ctrl/Cmd+Shift+O`; Figma **Flatten**, `Ctrl/Cmd+E`), so it
  does not depend on installed fonts.
- Keep editable strokes where the renderer supports them (`vector-effect="non-scaling-stroke"` for
  constant width); outline them only when a pipeline needs filled geometry.
- Name groups clearly (e.g. `project_logo`, `project_logomark`). If code relies on SVG ids, enable
  id export (Figma "Include id attribute", Illustrator "Object IDs: Layer Names"), keep ids in SVGO
  (`cleanupIDs: false`) and check the output.
- Optimize the result with [SVGOMG](https://jakearchibald.github.io/svgomg/) or SVGO (strip
  metadata, precision 2, keep the `viewBox`).

## If you must start from a PNG

Make it at least 2000×2000 px, PNG-24 with a transparent background (no baked-in white, grey or
checkerboard), flat high-contrast colors and sharp edges, without shadows, glows or blurs (add
those later as vectors), and save it lossless.

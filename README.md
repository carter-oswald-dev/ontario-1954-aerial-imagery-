# Southern Ontario from the air, 1954

A web map of the 1954 southern Ontario air photo mosaic (the western part, about 61,000 km²), built for GitHub Pages.

- `index.html`: a Leaflet viewer. Open it from any static web host; it won't work from `file://` because the tiles are loaded by URL.
- `leaflet/`: Leaflet 1.9.4 (BSD-2-Clause), bundled so the page doesn't depend on a CDN.
- `draw/`: Leaflet-Geoman 2.17.0 (MIT), loaded only in drawing mode.

## Drawing mode

Add `#edit` to the end of the address to get drawing tools: points, lines, polygons and rectangles, plus edit, move and delete. Each shape has a label, category, period (1954 or modern), year and note. Click a shape to change them. Drawings are kept in that browser until cleared; **Save GeoJSON** downloads them and **Open GeoJSON** loads a saved file back in. Normal visitors without `#edit` don't see any of this.
- `tiles/{z}/{x}/{y}.avif`: standard XYZ (Web Mercator) tiles, zooms 7–15. Zoom 15 is about 3.4 m per pixel. The viewer over-zooms to 18.

## Putting it on GitHub Pages

Extract every zip into the same folder (they don't overlap), commit, and enable Pages for the branch. The whole site is about 940 MB, under the 1 GB Pages limit, and no single file is anywhere near the 100 MB file limit. Pushing about 104,000 small files takes a while; pushing in a few batches (for example one zoom level per commit) is gentler on GitHub.

## Tiles

- 8-bit greyscale AVIF (YUV 4:0:0), encoded with libaom via avifenc at speed 6.
- Quality: 70 at zoom 15, 60 at zoom 14, 56 below that.
- Tiles at the edge of the coverage carry an alpha channel. Tiles with no photo are simply missing; the viewer treats a 404 as empty.
- Needs a browser with AVIF support: current Chrome, Edge, Firefox and Safari 16.4+.

## How the mosaic was balanced

1. Each photo sheet's border was trimmed by walking in from each edge until the rows and columns look like ground rather than paper margin, scale bar or film edge.
2. Each sheet was matched to the median brightness and contrast of all sheets. The statistics skip flat areas such as open water.
3. A per-sheet offset was solved by least squares so that neighbouring sheets agree along their seams.
4. Sheets were blended over 700 m where they overlap. The remaining low-frequency differences were cross-faded over about 2 km either side of each seam.
5. All of this was done in 32-bit float on the log of the brightness, and rounded to 8 bits only once, when each tile was written.

## Source

1954 air photos flown by Hunting Survey Corporation, scanned and indexed by the University of Toronto Map & Data Library.

# Contour for Plotter: Prepare Cut Contours for Plotter Cutting

A plotter cannot cut without a contour. Whether you run a wide-format Roland, a desktop Graphtec, or a compact Silhouette, the machine needs a vector path that defines where the blade travels. StickerCut generates contours for plotter cutting from raster images, delivering SVG or PDF files that import directly into your plotter software.

## What Is a Plotter Contour?

A plotter contour is a closed vector path that instructs a plotter where to cut. In print-and-cut workflows, the contour wraps around the printed artwork at a specified offset. In direct-cut workflows (vinyl decals, stencils), the contour defines the shape to be cut from blank material.

The contour must meet specific requirements to cut well:

- **Closed path** — the start and end points must connect. An open path causes the blade to lift unexpectedly.
- **Sufficient smoothness** — too many anchor points create micro-movements that slow the plotter and produce rough edges.
- **Correct offset** — for print-and-cut, the contour must be offset outward from the artwork edge to prevent cutting into the printed image.
- **Compatible format** — SVG and PDF are the most universally supported formats across plotter software.

## Print-and-Cut vs. Direct Cut

These are the two main plotter cutting workflows, and the contour requirements differ slightly:

**Print-and-cut:**
1. Artwork is printed on a wide-format printer (or desktop printer for small runs).
2. Registration marks are printed alongside the artwork.
3. The plotter reads the registration marks with an optical sensor.
4. The blade follows the contour path to cut around the printed artwork.

For print-and-cut, the contour needs a positive offset (0.5–1.5 mm) to create bleed space.

**Direct cut (vinyl, stencil material):**
1. Blank material is loaded into the plotter.
2. The plotter cuts the contour path directly.
3. Excess material is weeded away.

For direct cut, the contour typically has zero offset — the cut follows the exact shape of the design.

StickerCut supports both workflows. Set the offset to match your needs.

## How to Create a Plotter Contour in StickerCut

1. **Visit [app.stickercut.ru](https://app.stickercut.ru).**
2. **Upload your artwork** — PNG, JPG, or PDF.
3. **Review the contour** — generated automatically around the artwork.
4. **Configure settings:**
   - **Offset:** 0 mm for direct cut, 0.5–1.5 mm for print-and-cut.
   - **Smoothness:** higher values reduce points, producing smoother cuts. Start with medium and adjust.
   - **Corners:** round for most applications; sharp for geometric designs or technical parts.
5. **Export as SVG or PDF** — choose the format your plotter software requires.

## Plotter Software Compatibility

| Plotter Brand | Software | Recommended Format |
|---|---|---|
| Roland | VersaWorks, CutStudio | SVG or PDF |
| Graphtec | Cutting Master 4/5 | SVG |
| Mimaki | RasterLink, FineCut | SVG or PDF |
| Summa | GoSign | SVG |
| Silhouette | Silhouette Studio | SVG (Designer Ed.+) |
| Cricut | Design Space | SVG |
| HP Latex (with cutter) | FlexiSign, SAi | SVG or PDF |
| Mutoh | VerteLith | SVG or PDF |

StickerCut's SVG output uses standard SVG 1.1 path elements. No proprietary features, no embedded raster data, no effects. This ensures maximum compatibility across all plotter software.

## Common Plotter Contour Problems and Solutions

**Problem: Contour has too many nodes, cutting is slow and rough.**
Solution: Increase the smoothness setting in StickerCut. Fewer anchor points mean smoother blade motion.

**Problem: Blade cuts into the printed artwork.**
Solution: Increase the contour offset. Start with 1.0 mm and adjust based on your registration accuracy.

**Problem: Contour includes background elements.**
Solution: Use an image with a transparent background (PNG). If your image has a solid background, StickerCut's [background removal](background-removal.md) helps separate the subject.

**Problem: Plotter software does not recognize the file.**
Solution: Verify your software supports SVG import. Some older software versions require PDF instead. StickerCut offers both formats.

**Problem: Small details in the contour cause the blade to snag.**
Solution: Increase smoothness or simplify the source artwork. Very fine details below 2 mm may not cut cleanly on most plotters.

## Contour Settings by Application

| Application | Offset | Smoothness | Corners |
|---|---|---|---|
| Print-and-cut stickers | 0.5–1.5 mm | Medium–High | Round |
| Vinyl decals | 0 mm | Medium | Round or Sharp |
| Vehicle wraps (contour cut) | 1.0–2.0 mm | High | Round |
| Paper labels | 0.5–1.0 mm | Medium | Sharp or Round |
| Window graphics | 0 mm | High | Round |
| Stencils | 0 mm | Low–Medium | Sharp |

## FAQ

**Can StickerCut generate contours for wide-format plotters?**
Yes. The SVG output scales to any size. Upload your artwork, generate the contour, and resize in your plotter software to match the actual print dimensions.

**Does the contour include weeding lines?**
No. StickerCut generates the cut contour around the artwork only. Weeding lines, crop marks, and sheet borders are typically added in your plotter's RIP or cutting software.

**What if my artwork has multiple objects on one image?**
StickerCut generates contours around all foreground objects in the image. If the objects are separate, you get individual contours. If they overlap or touch, you get a combined contour. For best control, upload each design separately.

## Generate Your Plotter Contour

Upload artwork and get a plotter-ready contour at [app.stickercut.ru](https://app.stickercut.ru). Free: 5 downloads per week. PRO: 1,590 per month (yearly) or 1,990 per month (monthly).

## Related Pages

- [SVG Cut Path Generator](svg-cut-path.md) — understanding SVG cut paths
- [Prepare Files for Plotter Cutting](prepare-files-for-plotter.md) — complete plotter workflow
- [Vinyl Cutter SVG](vinyl-cutter-svg.md) — SVG files for vinyl cutting machines
- [Sticker Cut Contour Online](sticker-cut-contour.md) — sticker-specific contours
- [Image to SVG Converter](image-to-svg.md) — general image conversion

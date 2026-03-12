# Laser Cutting SVG: SVG Files for Laser Cutting Machines

Laser cutters read vector paths to know where to cut, score, or engrave. If your design starts as a raster image, you need to convert it into an SVG with clean paths before the laser can process it. StickerCut generates laser cutting SVG files from raster images, providing the vector contours that laser machines require.

## Why Laser Cutters Need SVG Files

A laser cutter uses a focused beam of light to cut or engrave material. The beam follows a path defined by vector data. Without vector paths, the laser has nothing to follow — it cannot interpret a grid of pixels as a cutting instruction.

SVG is one of the most widely supported vector formats for laser cutters. It is an open standard, lightweight, and readable by virtually all laser control software. When you provide an SVG with proper cut paths, the laser software can distinguish between:

- **Cut lines** — paths where the laser cuts all the way through the material.
- **Score lines** — paths where the laser marks the surface without cutting through.
- **Engrave areas** — regions where the laser rasters the surface to create a texture or image.

StickerCut generates the cut/score contour from your raster artwork. The laser software handles the rest (power settings, speed, number of passes).

## Laser Cutter Compatibility

SVG files from StickerCut are compatible with all major laser cutter brands and their software:

| Laser Cutter | Software | SVG Support |
|---|---|---|
| Glowforge | Glowforge App | Yes (drag-and-drop) |
| Epilog | Epilog Dashboard, CorelDRAW plugin | Yes |
| Trotec | Trotec Ruby, JobControl | Yes |
| Universal Laser Systems | Universal Control Panel | Yes (via CorelDRAW/Illustrator) |
| Full Spectrum Laser | RetinaEngrave | Yes |
| Thunder Laser | RDWorks, LightBurn | Yes |
| Ortur / xTool / Atomstack | LightBurn, LaserGRBL | Yes |
| K40 (Chinese CO2 laser) | K40 Whisperer, LightBurn | Yes |
| Boss Laser | RDWorks, LightBurn | Yes |

LightBurn, the most popular third-party laser software, imports SVG natively. If your laser uses LightBurn, SVG from StickerCut is ready to use immediately.

## How to Create Laser Cutting SVGs in StickerCut

1. **Go to [app.stickercut.ru](https://app.stickercut.ru).**
2. **Upload your design** — PNG, JPG, or PDF.
3. **Review the generated contour** — the cut path appears over your artwork.
4. **Adjust settings:**
   - **Offset:** 0 mm for cutting the exact shape. Add offset if you want a margin around the design (e.g., for keychains with border).
   - **Smoothness:** medium works for most laser applications. Too many anchor points can cause the laser to hesitate at each node.
   - **Corners:** sharp corners for geometric and technical parts; round corners for organic shapes and decorative items.
5. **Download as SVG** — import into your laser software.

## Laser Cutting Applications

**Acrylic jewelry and accessories** — earrings, pendants, keychains. Upload your design as an image, generate the contour, cut from acrylic.

**Wood ornaments and signs** — convert logos, text, or decorative shapes into laser-cut wood pieces.

**Leather goods** — leather tags, coasters, wallets with custom cut shapes.

**Paper crafts** — invitation cards, paper models, decorative cutouts. Laser cutting paper requires clean, simple contours.

**Fabric cutting** — some fabrics (felt, neoprene) are laser-cut for patches, appliques, and sewable shapes.

**Architectural models** — cut building components from cardboard, balsa, or MDF using SVG contours.

**Packaging prototypes** — cut custom box shapes and inserts from cardstock or corrugated material.

**Gaskets and technical parts** — cut rubber, foam, or cork gaskets from SVG contours.

## Laser Cutting vs. Plotter Cutting: SVG Requirements

| Aspect | Laser Cutting | Plotter Cutting |
|---|---|---|
| Path type | Same (SVG paths) | Same (SVG paths) |
| Offset for print-and-cut | Not typical | Common (0.5–1.5 mm) |
| Corner precision | High (beam has no physical drag) | Moderate (blade has turning radius) |
| Detail resolution | Very high (0.1 mm beam) | Limited by blade size (0.3–0.5 mm) |
| Material thickness | Varies (0.1–25 mm) | Thin materials only (0.05–1 mm) |
| Smoothness importance | Medium (laser handles nodes well) | High (blade stutters at nodes) |

The SVG file structure is the same for both. The main difference is that laser cutters tolerate more complex paths and sharper corners than blade cutters. StickerCut's adjustable settings let you optimize the output for either machine type.

## Material-Specific Tips

- **Acrylic (3–6 mm)** — use sharp corners and moderate smoothness. Acrylic cuts cleanly with precise laser paths.
- **Plywood (3 mm)** — slight rounding on corners prevents charring at sharp angles where the beam dwells longer.
- **MDF** — similar to plywood. Clean contours reduce edge charring.
- **Paper/cardstock** — high smoothness, minimal nodes. Paper burns easily at hesitation points.
- **Leather** — medium smoothness. Natural leather behaves differently at each point, so smooth contours are forgiving.
- **Felt/fabric** — round corners prevent fraying at sharp points.

## FAQ

**Can I use the SVG for both cutting and engraving in the same job?**
StickerCut generates the cut contour. For engraving, your laser software uses the original raster image. A typical workflow: import the SVG contour for cutting and the original PNG/JPG for engraving into the same laser project. Align them, set cut and engrave parameters separately, and run the job.

**Do I need to set line color for cut vs. engrave in the SVG?**
Many laser programs use line color to differentiate operations (e.g., red = cut, blue = score). StickerCut exports paths with a default stroke. You can change the color in your laser software or in a vector editor before importing. LightBurn, for example, automatically assigns layers based on color.

**What about kerf compensation?**
Kerf (the width of material removed by the laser beam) is handled in your laser software or by adjusting your design dimensions, not in the SVG file itself. If your parts need precise dimensions, account for kerf in the design stage.

## Generate Laser Cutting SVGs

Upload your design and download a laser-ready SVG at [app.stickercut.ru](https://app.stickercut.ru). Free: 5 downloads per week. PRO: 1,590 per month (yearly) or 1,990 per month (monthly).

## Related Pages

- [SVG Cut Path Generator](svg-cut-path.md) — how SVG cut paths work
- [Contour for Plotter](contour-for-plotter.md) — plotter contour preparation
- [Stencil from Image](stencil-vectorization.md) — creating stencils with laser or plotter
- [Image to SVG Converter](image-to-svg.md) — general image-to-SVG conversion
- [Vectorize Image Online Free](vectorize-image.md) — raster-to-vector overview

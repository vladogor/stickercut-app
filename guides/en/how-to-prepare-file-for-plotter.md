# How to Prepare a File for Plotter Cutting

A cutting plotter is only as good as the file you feed it. Plotters work with vector paths --- they can't read raster images like PNG or JPG directly. If all you have is a bitmap image and you need a ready-to-cut file, you're traditionally looking at manual tracing in Adobe Illustrator or CorelDRAW, which takes skill and time.

StickerCut bridges that gap. Upload your raster image and get a clean vector file for plotter cutting in seconds --- no design experience needed.

## What You'll Need

- **A raster image** (PNG, JPG, or PDF) --- your logo, illustration, sticker design, or any graphic you want to cut.
- **Access to [app.stickercut.ru](https://app.stickercut.ru)** --- works in any modern browser, no installation required.
- **Plotter software** --- Silhouette Studio, Roland CutStudio, SignCut, CorelDRAW, or any application that imports SVG or PDF.

## Step-by-Step

### Step 1. Evaluate Your Source File

Before uploading, take a critical look at your image. Sharp, well-defined edges produce the best cut paths. Blurry images, heavy JPEG compression artifacts, or very low-resolution files (under 100 px wide) may need some cleanup first. Aim for 150 dpi or higher for optimal results.

### Step 2. Upload Your File

Navigate to [app.stickercut.ru](https://app.stickercut.ru) and add your file via drag-and-drop or the upload button. PNG, JPG, and PDF formats are all accepted.

### Step 3. Remove the Background

Most photos and downloaded images have a white or colored background. Enable background removal to isolate the subject. The system detects the main object and strips away everything else.

### Step 4. Choose Your Processing Mode

Depending on what you need:

- **Contour mode** --- creates a cut line around the object (for stickers, labels, die-cut shapes)
- **Vectorization mode** --- converts the entire image into vector paths (for stencils, decorative cuts, text, logos)

### Step 5. Configure Parameters

Fine-tune the settings for your specific plotter and material:

- **Offset**: 1--2 mm for stickers with a printed border; 0 mm for exact-shape cuts
- **Smoothing**: Medium works for most cases; increase for cleaner lines on complex shapes
- **Minimum detail size**: Match this to your plotter's capabilities --- most plotters struggle with details smaller than 3--5 mm

### Step 6. Export as SVG or PDF

Download your file in the format your plotter software expects:

- **SVG** --- universal vector format, supported by virtually all plotter applications
- **PDF** --- ideal for print-and-cut workflows and CorelDRAW users

### Step 7. Import into Plotter Software

Open the SVG or PDF in your plotter's application. Verify the scale --- the contour dimensions should match your desired output size. Scale proportionally if needed.

## Tips and Common Mistakes

**Always verify scale.** Different plotter programs interpret SVG dimensions differently. A sticker that should be 50 mm wide might import as 50 inches. Always check before cutting.

**Respect minimum detail size.** The plotter blade physically cannot cut elements smaller than 2--3 mm. If your design has tiny details, increase smoothing or simplify the source image.

**Test on scrap material first.** Before cutting expensive vinyl, metallic film, or specialty media, do a test cut on plain paper. This confirms the contour, scale, and blade pressure settings are correct.

**Mirror for heat transfer vinyl (HTV).** If you're preparing files for iron-on vinyl, remember to mirror your design in the plotter software before cutting. The printed/colored side goes face-down on the carrier sheet.

**Optimize layout for material savings.** When cutting multiple copies, arrange them with minimal gaps (5--10 mm between pieces) to reduce material waste. Most plotter software has a tiling or nesting feature for this.

**Keep line count reasonable.** Overly complex contours with thousands of nodes slow down the plotter and may cause jittering. If you notice this, increase smoothing.

## Result

After completing these steps, you have a file that:

- Contains clean vector cut paths that any plotter can follow
- Has optimized curves without excessive node points
- Is ready for cutting with no additional manual tracing
- Saves 30 minutes to several hours of manual vectorization work

## Try It Now

Prepare your plotter file in seconds --- upload an image and download a ready-to-cut contour.

**[Open StickerCut](https://app.stickercut.ru)**

Free: 5 downloads per week. PRO: 1,590 RUB/mo (annual) or 1,990 RUB/mo (monthly).

## Related Pages

- [How to Make a Sticker Cut Contour](how-to-make-sticker-contour.md)
- [How to Vectorize a Logo Online](how-to-vectorize-logo.md)
- [Example: Vinyl Cutting](../../examples/vinyl-cut-example.md)
- [Example: Laser Cutting SVG](../../examples/laser-cut-svg-example.md)

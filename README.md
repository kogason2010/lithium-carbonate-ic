# Trace Anions in Lithium Carbonate by Suppressed Ion Chromatography

**Live site:** https://kogason2010.github.io/lithium-carbonate-ic/

An interactive application study: seven inorganic anions (fluoride, chloride, nitrite, bromide, nitrate, phosphate and sulfate) in lithium carbonate by suppressed ion chromatography on a Nexera IC. The page shows the real detector traces, the five-level calibration for each anion, the sample results and a 50 ppm spike recovery, and ends with what limits the reporting level and how to push it lower.

> Independent, unofficial project. Not affiliated with, sponsored or endorsed by Shimadzu Corporation. Nexera is a trademark of Shimadzu Corporation.

Part of the [kogason2010 lab](https://kogason2010.github.io/), where it opens from the Application Notes folder in KogasonOS and sits on the ion chromatography shelf in the library.

## What's on the page

1. **Opening.** A stylized lithium carbonate lattice (Li⁺ and trigonal CO₃²⁻) in three.js, with trace anions drifting through it (`js/hero.js`).
2. **Why and Method.** Why anions are measured in lithium carbonate, the instrument conditions and the sample and spike preparation.
3. **Separation.** The recorded chromatograms (standard, sample, blank, check standard and spike) on one zoomable canvas, with preset views.
4. **Calibration.** Quadratic curves for each anion, with back-calculated accuracy at every level.
5. **Results and recovery.** The sample results, the dip at sulfate's retention time and spike recovery against a 50 ppm check standard.
6. **Conclusions.**

## Files

- `index.html`, `css/style.css`: the page.
- `js/main.js`: charts and tables, plain JavaScript on 2D canvas.
- `js/hero.js`: the opening scene (three.js from jsDelivr; the page works without it).
- `data/lc-data.js`: the data, exported from the LabSolutions data files: calibration coefficients and levels, peak tables, recovery results, and seven traces at 0.5 s sampling in µS/cm.

There is no build step. GitHub Pages serves the repository root as it is. To run it locally, serve the folder with any static server, for example `python -m http.server`. Add `?still` to the URL to show every section without the scroll-in animation.

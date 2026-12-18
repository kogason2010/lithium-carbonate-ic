# Trace Anions in Lithium Carbonate by Suppressed Ion Chromatography

**Live site:** https://kogason2010.github.io/lithium-carbonate-ic/

An interactive application study: seven inorganic anions (fluoride, chloride, nitrite, bromide, nitrate, phosphate and sulfate) in lithium carbonate by suppressed ion chromatography on a Nexera IC. The page shows the real detector traces, the five-level calibration for each anion, the sample results and a 50 ppm spike compared with a check standard, and the limits of trace quantitation.

> Independent, unofficial project. Not affiliated with, sponsored or endorsed by Shimadzu Corporation. Nexera is a trademark of Shimadzu Corporation.

Part of the [kogason2010 lab](https://kogason2010.github.io/), where it opens from the Application Notes folder in KogasonOS and sits on the ion chromatography shelf in the library.

## Guided tour

Choose **Play tour** for one pass or **Loop** to repeat the whole study. The tour switches
between four chromatogram views, including a close-up near sulfate, and walks through all seven calibration curves.
Scrolling or interacting with a chart pauses playback. Use **Resume** to continue,
or choose **Loop** again or press **Esc** to stop repeating. Reduced motion uses
timed changes without animated scrolling.

## What's on the page

1. **Opening.** A stylized lithium carbonate lattice (Li⁺ and trigonal CO₃²⁻) in three.js, with trace anions drifting through it (`js/hero.js`).
2. **Why and Method.** Why anions are measured in lithium carbonate, the instrument conditions and the sample and spike preparation.
3. **Separation.** The recorded chromatograms (standard, sample, blank, check standard and spike) on one zoomable canvas, with preset views.
4. **Calibration.** Each curve shows how the lowest standard reads back alongside the five-level fit.
5. **Results and spike response.** Signed sample areas, original detection flags, the sulfate region and seven spike/check area ratios.
6. **Conclusions.** What the calibration and matrix spike support, and what needs further verification.

The table compares each sample area with the mean area of that anion’s lowest standard. A 1 mg/L standard at 1 g/L sample loading corresponds to 1,000 µg/g of solid. This equivalence alone cannot establish a detection limit. The recorded `rec_brk` ratios compare peak areas. [EPA Method 300.0 §9.4.2](https://www.epa.gov/sites/default/files/2015-08/documents/method_300-0_rev_2-1_1993.pdf) uses background-corrected concentrations for fortified sample recovery.

## Files

- `index.html`, `css/style.css`: the page.
- `js/main.js`: charts and tables, plain JavaScript on 2D canvas.
- `js/hero.js`: the opening scene (three.js from jsDelivr; the page works without it).
- `data/lc-data.js`: the data, exported from the LabSolutions data files: calibration coefficients and levels, peak tables, recovery results, and seven traces at 0.5 s sampling in µS/cm.

There is no build step. GitHub Pages serves the repository root as it is. To run it locally, serve the folder with any static server, for example `python -m http.server`. Add `?still` to the URL to show every section without the scroll-in animation.

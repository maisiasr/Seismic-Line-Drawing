# Line Drawing Desk

Turn a raw seismic section image into a geology-aware line drawing: horizons, fine reflector detail, seismic facies, and candidate terminations, sequence boundaries, flooding surfaces and faults. It runs entirely in the browser. Images are never uploaded.

Output is meant to be edited, not trusted blindly. Export as SVG (Bézier curves, raw-image resolution, grouped by layer) to finish the drawing in CorelDRAW or Illustrator, as PNG, or as CSV.

> Status: research prototype, fitted to a single hand-refined section. See [Limits](#limits).

## Features

- **Technical drawing engine.** Every ridge candidate is scored from geological variables, and the scoring weights are fitted to a hand-refined (CorelDRAW) drawing. It outputs two tiers: thin detail strokes and heavier horizons.
- **Geology as parameters.** Horizon length, bridging gap, strength and smoothing; chaotic and reflection-free cut-offs; options to hide detail strokes in those zones.
- **Classic engine** (faster, fewer lines) kept as an alternative.
- **Candidate labels** read from horizons only: onlap, downlap, toplap, truncation, sequence boundary, flooding surface, fault.
- **Views:** compare, drawing only, overlay with adjustable seismic opacity, transparent background.
- **Export:** SVG at raw resolution (or a chosen size), PNG, CSV (tier, role, facies, continuity, amplitude, dip per line).
- **Fast.** About 3 to 5 s for an 1800 px wide section in a modern browser (ridge filtering is split across web workers). The Detail slider re-draws in under a second.
- **Installable** as an offline PWA when hosted over https.

## Use it

**Standalone:** open `web/index.html` in Chrome, Edge or Firefox, or host the `web/` folder on any static host (GitHub Pages, Netlify, Cloudflare Pages). Upload or paste a PNG/JPG of a section. Crop out text labels, legends and scale bars first, because they can be traced as lines.

**Rebuild from source:**

```bash
cd app
python3 build.py              # template.html + core.js + tech_model.json -> app/index.html
python3 build_standalone.py   # app/index.html -> web/index.html (adds PWA manifest and service worker)
```

If you change `web/index.html`, bump `CACHE` in `web/sw.js` so installed copies update.

## How it works

1. **Prepare.** Luminance, automatic gain control, structure tensor (local dip, coherence, orientation consistency) and wavelet period from autocorrelation.
2. **Ridge filter bank.** Oriented anisotropic Gaussian filters along local dip (12 orientations), non-maximum suppression.
3. **Score.** A logistic model rates each candidate from: ridge strength, lateral continuity, orientation consistency, agreement with local dip, relative amplitude, dip, candidate density, connected length, polarity and darkness. Hysteresis on the score gives fine strokes.
4. **Vectorise.** Thinning, polyline extraction, gap bridging, peak snapping, simplification.
5. **Horizons.** Pieces of the same polarity that line up end to end are joined across a wider gap, smoothed, and kept if long and strong enough. Pieces absorbed into a horizon leave the detail tier.
6. **Geology.** A per-cell facies map (parallel/subparallel, divergent/wavy, prograding, chaotic, reflection-free) from tensor statistics and raw amplitude, then terminations and boundary candidates from horizons only.

Facies and termination definitions follow the [AAPG Wiki: Reflection configuration patterns](https://wiki.aapg.org/Reflection_configuration_patterns) and the [SEG Wiki: Seismic reflection terminations](https://wiki.seg.org/wiki/Seismic_reflection_terminations). The thresholds that turn those definitions into rules are working values for this tool, not published numbers.

## Repository layout

| Path | Contents |
|---|---|
| `app/core.js` | Tracing and geology library (plain JavaScript, no dependencies; runs in the browser and in Node) |
| `app/template.html` | UI and page logic |
| `app/tech_model.json` | Fitted scoring weights embedded into the build |
| `app/build.py`, `build_standalone.py` | Build scripts |
| `web/` | Built standalone app (PWA) |
| `eval/` | Scoring and training scripts: reference registration, tolerance-based precision/recall, held-out split-half test, `train_selector.py` to refit the weights |

`data/` and large `eval/` outputs (candidate dumps, images) are not meant to be committed. See [Data](#data).

## Refit the model on your own drawings

1. Register your hand-refined drawing to its seismic image (`eval/ref_prep.py`).
2. Dump candidates labelled by distance to your lines (`eval/dump_cands3.js`).
3. Train with `eval/train_selector.py` (scikit-learn logistic regression). It writes `model_<tag>.json` and left/right half models for a held-out check.
4. Copy the model to `app/tech_model.json` and rebuild.

`eval/exp.sh` chains these steps. More drawn sections from different settings will improve the weights far more than any tuning.

## Limits

- **Calibrated on one section.** On held-out halves of that drawing, about 65% of hand-drawn ink is matched within 1 px. A shifted copy of the drawing scores about 43%, and the earlier classic tracer about 29%. Numbers on other sections will be lower until more pairs are added.
- **Scores are inflated** by how dense the reference drawing is, so use the shifted-copy control as the honest floor.
- **Candidate labels, not interpretation.** Facies, terminations, sequence boundaries, flooding surfaces and faults are rule-based suggestions to review.
- Text, legends and scale bars inside the image can be traced as lines.
- Terminations come out at roughly half the count of a hand-marked drawing on the sample.

## Data

Several source sections used for development are published third-party images (vendor and journal figures). Check licensing before committing or sharing images, drawings or trained weights. Add `data/` to `.gitignore`.

## Licence

Add a licence of your choice before publishing (for example MIT for the code). The fitted weights come from internal drawings, so confirm you may share them.

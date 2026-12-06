# Measuring Narrative Divergence Across News Outlets

**An Event-Aligned Computational Analysis of English Newspapers in Bangladesh**  
Research portfolio and implementation: **NDS-AUTO-1.11.0**

This repository hosts the research portfolio website and documents the implementation comparing paired coverage of the same events in *The Daily Star* and *Dhaka Tribune*.

## Portfolio

https://talukdertonmoy.github.io/NDS-Project/

The URL becomes active after GitHub Pages is enabled and the deployment workflow succeeds.

## Implemented dimensions

The supplied v1.11.0 implementation scores four dimensions:

- **D1 — Issue emphasis**
- **D2 — Actor portrayal**
- **D3 — Responsibility attribution**
- **D4 — Source representation**

Each dimension uses a 0–4 scale. D2 has a genuine N/A exception where applicable. This README follows the supplied v1.11.0 code; the earlier five-dimension concept is not the scoring layout of this implementation.

## Run summary

The uploaded run contains 200 article pairs:

| Outcome | Pairs |
|---|---:|
| FULL_4D | 40 |
| PARTIAL_3D | 71 |
| PARTIAL_2D | 63 |
| DETECTION_ONLY | 12 |
| UNAVAILABLE | 14 |

There are 174 numeric composite outputs (87% availability). This describes output availability, not validated measurement performance.

## Validation and interpretation

- The run manifest marks task thresholds **PROVISIONAL_UNVALIDATED**.
- Partial scores should be compared only within identical dimension-coverage patterns.
- The mean across mixed full/partial coverage groups is not a validated overall dataset score.
- Unit tests and successful model loading do not establish extraction precision/recall or NDS validity. Held-out human evaluation is required.
- NDS measures narrative-presentation differences. It is not a score of truth, misinformation, political bias, accuracy, journalistic quality, or credibility.

## Provenance

Run timestamp in manifest: `2026-11-24T18:44:05+00:00`.

The source hash recorded in the run manifest is:

`ea5ee98ce93522a2ff95cd7b32a053977b3a794a2a2b1c7964606a1f7db6cd1e`

The original run archive contains article/evidence/result JSON artifacts beyond the compact summary exports. Those raw artifacts are not included in this compact portfolio upload.

## GitHub Pages deployment

The workflow in `.github/workflows/pages.yml` publishes the repository root as a static site. In repository settings, ensure **Settings → Pages → Build and deployment → Source** is set to **GitHub Actions**.

## Author

Tonmoy Talukder

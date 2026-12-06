# Measuring Narrative Divergence Across News Outlets

**An Event-Aligned Computational Analysis of English Newspapers in Bangladesh**

This repository presents the research framework for analysing differences in how English-language newspapers in Bangladesh report the same events. The study compares event-aligned article pairs and examines four dimensions of narrative presentation.

## Research dimensions

- **D1 — Issue Emphasis and Salience**
- **D2 — Actor Portrayal**
- **D3 — Responsibility Attribution**
- **D4 — Source Voice**

Each dimension is scored on a 0–4 scale according to the research scoring rules.

## Dataset and event alignment

The study uses 200 candidate article pairs from English-language newspapers in Bangladesh. Event alignment uses Sentence-BERT MPNet embeddings generated from the first 200 body words, excluding headlines, and a cosine-similarity threshold of 0.68.

- 186 pairs passed event alignment.
- 6 pairs were rejected for low similarity.
- 8 pairs failed article extraction.

The threshold calibration used 378 labelled pairs. At 0.68, the poster reports 97.27% precision, 97.80% recall, 97.53% F1, and 97.62% accuracy.

## Results

The research reports 40 complete four-dimensional scores and 134 partial composite measurements, representing 87% overall composite measurement coverage. Twelve pairs were detection-only and fourteen were unavailable in the run coverage summary.

A worked example in the poster presents pair **RUPAK_091**, with cosine alignment 0.8311 and a full four-dimensional composite score of 63.41/100.

## Methodological scope and limitations

The framework uses aspect-based sentiment analysis, natural language inference, dependency parsing, and coreference resolution to extract and compare narrative evidence. Dimension-level availability varies, particularly for responsibility claims and source perspectives. Further refinement and independent validation are required to establish measurement reliability and generalizability.

NDS measures differences in narrative presentation. It is not a score of truth, misinformation, accuracy, journalistic quality, or credibility.

## Portfolio

https://talukdertonmoy.github.io/NDS-Project/

## Author

Tonmoy Talukder  
Department of Computer Science and Engineering  
University of Liberal Arts Bangladesh

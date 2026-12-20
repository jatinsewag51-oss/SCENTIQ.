# SCENTIQ — Project report
**Author:** Jatin Sewag

## Objective
Help users discover fragrances based on scent preferences, season, occasion and available Indian price listings.

## Implementation
The browser loads a local catalogue. Fragrance fields are tokenized into words and adjacent word pairs. TF-IDF vectors are normalized and ranked by cosine similarity; season and time-of-day matches add heuristic scores. Budget filters restrict results to price-enabled profiles. The application is static and hosted through GitHub Pages. Saved fragrances use browser local storage.

## Dataset and output
The supplied release contains 1,528 unique perfume profiles, 67 price listing records and 61 price-enabled profiles. Outputs include ranked scent cards, price-aware alternatives, comparison tables, shared-note layering suggestions and spray guidance. Price listings are snapshots and may change. No performance measurements or supervised model evaluation are available.

## Validation and limitations
JavaScript syntax and dataset counts were checked locally. Functional browser and mobile tests, source price rechecks and licensing review remain necessary. The web implementation is not Streamlit; a separate Streamlit implementation is required if mandated by the course. Add screenshots of actual deployed outputs after manual testing.

## Source
Scento perfume database (supplied metadata declares CC BY 4.0); additional listing URLs in the CSV files. AI-generated illustrative artwork.

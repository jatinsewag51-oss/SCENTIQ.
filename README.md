# SCENTIQ — The Fragrance Edit
Independent fragrance discovery project by Jatin Sewag. Static HTML/CSS/JavaScript application, with a content-based TF-IDF cosine similarity recommender and season/time-of-day scoring rules. No trained supervised prediction model or measured accuracy is claimed.

## Run
Open index.html in a modern browser or serve this directory with `python -m http.server 8000`. GitHub Pages: main branch, root. No dependencies for the web version.

## Features
Discover (optional INR budget), alternatives, side-by-side comparison, layering suggestions, spray guide, searchable library, occasions and local saved collection. Price filters use records marked verified in the supplied dataset. Prices are historical listings, not live quotes. Longevity and projection are not recorded; no ratings are invented.

## Data
1,528 unique perfume IDs, 67 price listing records, 61 price-enabled catalogue profiles. Scento source dataset metadata supplied with this project declares CC BY 4.0; see DATA_LICENSE.txt and datapackage.json. Data adapted by selecting fields, adding price and fragrance profiles and deriving recommendation scores. Retail listings have individual source URLs and check dates; their current accuracy and redistribution terms have not been independently rechecked for this release. AI-generated illustrative artwork is not official product photography. No brand affiliation.

## Release checks
JavaScript syntax and dataset counts checked. Browser/mobile interaction and deployed site require manual testing. See RELEASE_CHECKLIST.md. The static website is not a Streamlit application; if required by the assignment, submit a separate Streamlit implementation.


## Dataset Attribution

- Original creator: Scento
- Source: https://www.scento.com/perfume-database
- License: Creative Commons Attribution 4.0 International (CC BY 4.0)
- License URL: https://creativecommons.org/licenses/by/4.0/

The original dataset has been modified and expanded for SCENTIQ.

See DATA_LICENSE.txt for additional details.
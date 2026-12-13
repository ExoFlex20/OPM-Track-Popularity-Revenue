# OPM-Track-Popularity-Revenue
Predicting Track Popularity and Revenue Using OPM Musical Profile and Audio Attributes (Orange Data Mining)

# Predicting Track Popularity and Revenue Using OPM Musical Profile and Audio Attributes
BSCS 3C, Kolehiyo ng Lungsod ng Lipa | Machine Learning 1

## Members
- Austria, Julianna Jane U. (Machine Learning Engineer)
- Castillo, Chloe Denise A. (Machine Learning Engineer)
- Dalangin, Arabella Grace (Data Engineer)
- De Ocampo, Karl Lorenz (Project and Documentation Lead)
- Fule, Jinlord Patrick (Analyst)

## Dataset
Spotify Charts (All Audio Data) by Sunny Kakar, Kaggle, ODbL v1.0
https://www.kaggle.com/datasets/sunnykakar/spotify-charts-all-audio-data
Subset: Spotify Philippines Top 200, Jan 2017 – Nov 2021 (358,390 rows → 3,953 songs)

## Files
- `*.ows`: Orange workflow (cleaning, EDA, models, clustering)
- `*.csv`: dataset used in Orange
- `rf_tuned_popularity.pkcls`, `rf_tuned_revenue.pkcls`: saved tuned models
- `*.pdf`: IEEE paper

## How to run
1. Install Orange Data Mining (orangedatamining.com).
2. Keep the CSV in the same folder as the .ows file.
3. Open the .ows; if CSV File Import is empty, re-select the CSV with the "…" button.

## Results
Tuned Random Forest beat the baseline for both targets
(popularity R² = 0.095, revenue R² = 0.104).

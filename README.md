# Chicago Crime & Socioeconomic Network Analysis

Applying graph algorithms, geospatial analysis, and statistical modeling to uncover the structural relationship between economic inequality and crime across Chicago's 77 community areas (2019–2023).

## Key Results

| Finding | Value |
|---------|-------|
| Economic index → crime correlation (Pearson r) | **0.77** |
| Simple OLS R² | **0.59** |
| Controlled OLS R² | **0.74** |
| Communities detected (greedy modularity) | **8 clusters** |
| Geographic units | 77 community areas |
| Data scope | 2019–2023, 30+ socioeconomic variables |

## Tech Stack

| Category | Tools |
|----------|-------|
| Network Analysis | NetworkX |
| Geospatial | GeoPandas, Shapely |
| Statistical Modeling | scikit-learn (PCA), statsmodels (OLS) |
| Data | pandas, NumPy, censusdata (Census Bureau API), Chicago Data Portal |
| Visualization | Matplotlib, Seaborn |

## Pipeline

```
data_prep.ipynb
  └── Census ACS API (2019–2023) + Chicago crime CSV
      └── Tract → community area spatial join (782 tracts → 77 areas)
          └── data/chicago_community_indicators.csv

network_analysis.ipynb
  └── Standardize features → pairwise Euclidean distance
      └── Mutual k-NN graph (k=8, 227 edges)
          └── Greedy modularity community detection (8 clusters)
              └── Spring-layout network + geo overlay + radar/bar charts
                  └── data/chicago_network_metrics.csv

econ_crime_regression.ipynb
  └── PCA → economic index (PC1)
      └── OLS: crime rate ~ economic index (+ controls)
          └── Correlation heatmap + scatter plots + residual diagnostics
```

## Setup

```bash
pip install -r requirements.txt
```

A free Census API key is required for `data_prep.ipynb`:
1. Sign up at [api.census.gov/sign_up.html](https://api.census.gov/sign_up.html)
2. Save the key to a file named `census_data_api_key.txt` in the same directory as the notebook

The `data/` CSVs are included so you can run `network_analysis.ipynb` and `econ_crime_regression.ipynb` directly without re-fetching data.

## Files

```
code/
  data_prep.ipynb               — data collection and merging
  econ_crime_regression.ipynb   — PCA + OLS regression analysis
  network_analysis.ipynb        — mutual k-NN graph and community detection
data/
  chicago_community_indicators.csv   — 77 areas × 14 socioeconomic + crime columns
  chicago_network_metrics.csv        — 77 areas × 27 columns with cluster labels
  econ_crime_analysis.csv            — regression subset (area, econ_index, crime_rate)
CS579_Mingkai_Hsu_Report.pdf         — full written report
```

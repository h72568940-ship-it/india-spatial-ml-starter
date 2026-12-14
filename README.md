# india-spatial-ml-starter
Exploratory spatial data analysis and baseline ML workflows on Indian district-level indicators.
## Notebooks
1. **`01_india_district_map_check.ipynb`** — Loading and plotting Indian administrative vector boundaries (`GeoPandas`).
2. **`02_district_data_merge.ipynb`** — Reprojecting geographic coordinates (`EPSG:4326`) to metric UTM Zone 44N (`EPSG:32644`) for accurate district area computation and choropleth visualization.
3. **`03_fuzzy_merge_and_neighbors.ipynb`** — Resolving historical vs. modern district boundary mismatches (70 vs. 75 Uttar Pradesh districts) and computing spatial contiguity neighbors.
4. **`04_spatial_ml_baseline.ipynb`** — Engineering spatial lag features and demonstrating spatial data leakage by comparing Standard Random K-Fold ($R^2 = 0.479$) against Spatial Block Cross-Validation ($R^2 = 0.350$).
5. **`05_real_up_climate_spatial_ml.ipynb`** — Integrating live satellite-derived climatology (`NASA POWER API`: surface temperature, humidity, solar irradiance) across all 75 Uttar Pradesh districts and quantifying real-world spatial leakage (Random K-Fold $R^2 = 0.836$ vs. Spatial Block CV $R^2 = 0.685$).
6. **`06_spatial_hotspots_morans_i.ipynb`** — Constructing a Queen-contiguity spatial weights matrix (`libpysal`), quantifying global spatial autocorrelation via **Global Moran's $I$**, and mapping statistically significant ($p < 0.05$) **LISA High-High (Hotspot) and Low-Low (Coldspot)** temperature clusters across Uttar Pradesh (`esda`, `splot`).
## Stack
`Python` · `GeoPandas` · `Shapely` · `scikit-learn` · `Matplotlib`

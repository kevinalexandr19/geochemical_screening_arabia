# Terrane-scale screening of copper–pathfinder associations in Arabian Shield stream sediments

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24763800.svg)](https://doi.org/10.5281/zenodo.24763800)

Code and results for the manuscript *Terrane-scale screening of copper–pathfinder associations in Arabian Shield stream sediments: implications for Cu–Au exploration* (Gomez, Koeshidayatullah, Zoheir, Gamaleldien).

`GSAS_Cu_screening_reproducibility.ipynb` reproduces every table, figure and number in the main text and the supplementary material from the Geochemical Survey of the Arabian Shield (GSAS) stream-sediment data. The notebook is stored with its outputs, so it can be read on GitHub without running it.

The workflow has two stages. **Stage 1** screens the nine Precambrian terranes. **Stage 2** follows up the priority terrane, Ar Rayn, at catchment scale.

## Repository contents

| Path | Content |
|---|---|
| `GSAS_Cu_screening_reproducibility.ipynb` | Full workflow, executed |
| `colorwheel.py` | `splash` colormap for the Cu maps (third-party, MIT license, see the file header) |
| `outputs/tables/` | All tables (CSV), named in the notebook's index table |
| `outputs/figures/` | Figures 3–7 and Supplementary Figures S1–S6 (PNG, 300 dpi) |
| `outputs/Supplementary_Data_S1.xlsx` | The long result tables (eight sheets) |
| `outputs/ar_rayn_catchments_0.25km2.gpkg`, `outputs/ar_rayn_streams.npz` | Stage 2 catchment polygons and drainage lines |
| `outputs/GSAS_samples_qc_flags.parquet` | One row per raw sample with the filtering flags, removal reason, Cu-enrichment subset and interval |
| `requirements.txt` | Python packages, with the versions used for the published run |

## Input data (not included)

The input data belong to their providers and are not redistributed here. Place them in the notebook folder, or set the environment variable `GSAS_DATA_DIR` to their folder:

| File | Content | Source |
|---|---|---|
| `SGS_geochemistry_raw.parquet` | 88,323 GSAS stream-sediment samples with geology attributes | Saudi Geological Survey |
| `mineral_occurrences/` | MODS mineral-occurrence shapefile | Saudi Geological Survey |
| `SGS_geology_250k.parquet` | 1:250,000 geology polygons (Stage 2) | Saudi Geological Survey |
| `dem/` | Copernicus GLO-30 elevation tiles N22–N24, E044–E045 (Stage 2) | European Space Agency, via OpenTopography (https://doi.org/10.5069/G9028PQB) |
| `world_10m/` | Natural Earth 1:10m polygons, dissolved for the map background | Natural Earth |
| `arabian_shield_area/` | Arabian Shield outline; sets the map extent | — |

## Workflow

Stage 1, nine terranes:

1. Filtering: nine Precambrian terranes (Step 1); selected Precambrian bedrock families with post-Precambrian units removed (Step 2); LOI ≤ 10 wt% and summed major oxides ≥ 80 wt% (Step 3). Final dataset: 44,008 samples.
2. Detection-limit QC and Re exclusion; centered log-ratio (CLR) transformation of a 36-element subcomposition.
3. Terrane-specific Cu thresholds and nested Cu-enrichment subsets (complete population to top 5%).
4. CLR-space Pearson correlation (the reported measure) and, as a complementary reading, variance-scaled PCA loading-vector cosine similarity (3–11 components) between Cu and ten pathfinders.
5. Range-restriction null model, partial correlations, robust (MCD) correlations and within-interval slopes.
6. Sensitivity to the reference composition (symmetric balances, 43-part CLR) and to Au values below the detection limit.
7. Mapped geological composition of the Cu-enriched subsets and comparison with known Cu occurrences (enrichment ratio, ROC AUC).

Stage 2, Ar Rayn:

8. Robust outliers of the top-20% subset, their geochemical signature, distance to faults and occurrences.
9. Upstream catchments of every sample (D8 routing on the 30 m DEM; thresholds 0.05, 0.25 and 1 km²), their mapped geology and Cu occurrences, and the follow-up samples more than 5 km from any documented occurrence.
10. Two controls: the outliers compared with non-outlier samples matched on Cu, and Cu–Au and Cu–Zn correlations by the dominant mapped group of each catchment (Supplementary Table S10).

Every interval comes from a spatial block bootstrap: samples are grouped in 20 km × 20 km blocks and whole blocks are resampled (1,000 times); the null model permutes residuals in whole blocks. Section 5b of the notebook shows why 20 km.

## Running the notebook

Python ≥ 3.10 with the packages in `requirements.txt` (JupyterLab recommended):

```bash
pip install -r requirements.txt
export GSAS_DATA_DIR=/path/to/input/data
jupyter lab GSAS_Cu_screening_reproducibility.ipynb
```

Random seeds are fixed. The bootstrap, permutation and catchment blocks take most of the runtime (about 30–60 min on a laptop) and save their results in `outputs/`, so later runs reuse them unless `RECOMPUTE = True`. Because those results are included here, a run without `RECOMPUTE` reproduces the figures and tables in a few minutes.

## License

- Code (the notebook and any scripts): MIT, see `LICENSE`. `colorwheel.py` keeps its own MIT notice.
- Results in `outputs/` (tables, figures, Supplementary Data S1, catchment files): CC BY 4.0, see `LICENSE-data`.
- Values that originate from the Saudi Geological Survey data (for example, Cu concentrations and geology attributes carried into the output tables) remain subject to the Saudi Geological Survey's terms.

## Citation

If you use this code or these results, cite the article and this repository: Gomez, K. A., Koeshidayatullah, A., Zoheir, B., Gamaleldien, H. (2026). Terrane-scale screening of copper–pathfinder associations in Arabian Shield stream sediments: code and results (v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.24763800 (see also `CITATION.cff`, or "Cite this repository" on GitHub).

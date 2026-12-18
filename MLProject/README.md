# Distinguishing glacial lakes from other mountain lakes on SWISSIMAGE: does spatial context matter?

Final project of the course *Machine Learning for Earth and Environmental Sciences* (University of Lausanne, December 2026) – Valton Salihu.

Three models classify 256 × 256 m SWISSIMAGE patches (2 m) into **background / glacial lake / other lake**:
a multinomial (softmax) regression and a random forest working pixel by pixel, and a CNN working on the whole patch.
On an unseen test region (*northern Alps central*), the CNN reaches a macro-F1 of 0.74, against 0.46 for both pixel-based models.

## Data

All input data are in a **public OneDrive folder** (no sign-in needed):
<https://unils-my.sharepoint.com/:f:/r/personal/valton_salihu_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fvalton%5Fsalihu%5Funil%5Fch%2FDocuments%2FMachineLearningProjectData&share=cgqYEwPb0hRkS4UPQ6fgzRiKEgUDYlHtp3E9lyKIhwCkyatiNw>

Download the folder **`MachineLearningProjectData`** and put it next to the notebooks
(or set the environment variable `ML_DATA_DIR` to its location). The notebooks find each file inside this folder automatically.

| File | Used by | Content |
|---|---|---|
| `data/patches_v2_2m_128.npz` (60 MB) | `03_modeles.ipynb` | the 1686 final patches (images, masks, classes, splits) – **downloaded automatically by notebook 03 if missing** |
| `01_lake_overview/`, `02_lakes_2016_swisstopo/`, `03_lakes_2016_ownmod/` | 01, 02 | glacial lake inventory (Mölg et al., 2021, PANGAEA, doi:10.1594/PANGAEA.934190) |
| `tlm_lacs.gpkg` | 01, 02 | standing water bodies of swissTLM3D 2026 (swisstopo) |
| `lacs_labels.gpkg`, `tuiles_selection.csv` | 02 | lakes with their class, selected tiles (outputs of notebook 01) |
| `swissimage_2m.zip` (+ `.z01`, `.z02`) | 01, 02 | the 4263 SWISSIMAGE tiles at 2 m (unzipped automatically) |
| `ch.swisstopo.swissimage-dop10-*.csv` | 01 | download links of all SWISSIMAGE tiles |

## How to run

**Only the models (recommended, ~15 min on a GPU):** open `03_modeles.ipynb` in Google Colab
(*Runtime → Change runtime type → T4 GPU*) and run all cells. The patches are downloaded automatically.
Results are written to `MachineLearningProjectData/results/` and figures to `MachineLearningProjectData/figures/`.

**Full pipeline (from the raw data):**
1. `01_preparation_donnees.ipynb` – explores the inventory, builds the labels (`lacs_labels.gpkg`) and selects the SWISSIMAGE tiles (`tuiles_selection.csv`). Sections 8–9 build a first patch version that is not used in the final results.
2. `02_patchs_v2.ipynb` – builds the final patches: one patch per lake, date filter, balanced classes, train / validation / test split (`data/patches_v2_2m_128.npz`).
3. `03_modeles.ipynb` – trains and evaluates the three models, results by lake size and effect of patch size.
4. `code/fig1_study_area.py` – Figure 1 of the report (`python code/fig1_study_area.py MachineLearningProjectData`; swissBOUNDARIES3D is optional).

Notebooks 01 and 02 are commented in French, notebook 03 in English.

## Requirements

Python ≥ 3.10 with `numpy pandas matplotlib scipy scikit-learn torch geopandas pyogrio rasterio shapely` (see `requirements.txt`).
Google Colab already has all of them except `geopandas`/`rasterio` for notebooks 01–02 (`pip install geopandas rasterio`).

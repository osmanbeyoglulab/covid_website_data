# COVID-19db data

Data for the [COVID-19db of Immune Cell States](https://covid19db.streamlit.app/) app
([osmanbeyoglulab/covid_website](https://github.com/osmanbeyoglulab/covid_website)).

The app downloads this repository on first start (see `utils/fetch_data.py` in the app repo),
so the app repo itself stays small.

| Folder | Used by the app | Contents |
| --- | --- | --- |
| `data/data` | yes | Per-dataset CSVs (5 CITE-seq datasets) |
| `data/drugs`, `data/hTFtarget`, `data/umaps` | yes | Drug info, TF targets, UMAP images |
| `litcovid` | yes | Cached LitCovid search results |
| `data/my_data` | **no** (kept as archive) | Extra per-dataset files not read by the app code |

Keep the folder layout the same: the app expects `data/` and `litcovid/` at the top level.

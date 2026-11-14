# AGENTS.md

## What this repo is
A single-notebook data-mining baseline ("Baseline 2"): IndoBERT (`indobenchmark/indobert-base-p1`) mean-pooled title embeddings -> L2 normalize -> HDBSCAN -> silhouette/DBI (noise excluded) -> PCA plot -> CSV/NPY export. There is no package, app, test suite, lint config, or git repo. `Baseline.ipynb` is the only source of truth.

## Running
- Use the system interpreter `C:\Users\alpin\AppData\Local\Programs\Python\Python312\python.exe` (Python 3.12.10; Jupyter kernel "Python 3.12 (Penelitian)" / `python312`). The notebook metadata is pinned to this kernel; keep it. Verified: a full 16-cell run succeeds (imports, CSV, IndoBERT embeddings, HDBSCAN, metrics, PCA, exports).
- Do not use `.venv` for the notebook. Its `python3` kernel runs bare `python` (not pinned to the venv), and `.venv`'s pandas is blocked (see below).
- Run `Baseline.ipynb` top-to-bottom. Any outputs stored in the file may be stale; ignore them and the execution counts.
- `nbconvert`, `nbclient`, and `papermill` are not installed, and `.venv\Scripts\jupyter.exe` is blocked. Execute through a Jupyter/VS Code notebook UI instead.
- First run downloads `indobenchmark/indobert-base-p1` from Hugging Face, so it needs network access.

## Environment gotcha (verified)
Windows Application Control intermittently blocks native `.pyd` files; failures read `ImportError: DLL load failed ... Application Control policy has blocked this file` (not a missing package).
- In `.venv`: `import pandas` fails on `ccalculate`; `hdbscan` first failed on `_prediction_utils`, then imported on retry. Treat `.venv` as unreliable for this notebook.
- The system Python above currently imports the full dependency set.
- Do not try to fix this by reinstalling/upgrading packages. On a `DLL load failed` error, retry or switch interpreter, or run in an unrestricted environment.
- `sklearn.cluster.HDBSCAN` (sklearn 1.9.1) also works as a fallback, but do not silently swap it for the `hdbscan` package the baseline uses.

## Data and outputs
- Input: `ENAMEX_judul_bersih.csv` (UTF-8 with BOM), columns `id_judul`, `judul_bersih`; a product-title corpus used for clustering.
- Outputs are written only by the final cell: `hasil_baseline_2_indobert_hdbscan.csv`, `evaluasi_baseline_2.csv` (both `utf-8-sig`), `embedding_indobert_normalized.npy`.
- Verified full run (1721 titles, default params): 3 clusters, 177 noise (10.28%), silhouette 0.0623, DBI 1.5696, ~51 s of compute on CPU.
- Fixed parameters: `RANDOM_STATE=42`, `MAX_LENGTH=128`, `MIN_CLUSTER_SIZE=5`, `MIN_SAMPLES=3`, `metric="euclidean"`, noise label `-1`.

## Conventions
- Code, comments, prints, and notebook prose are Indonesian; keep edits in Indonesian.
- Keep the seeding block and `RANDOM_STATE=42` intact for reproducibility.
- The configuration block is duplicated in two consecutive cells; update both or deliberately remove the duplicate.
- The CSV-load cell has a leftover Colab fallback path `/mnt/data/ENAMEX_judul_bersih.csv`; it is unused locally.
- No lint/format/test commands exist. The only verification is a successful notebook run.

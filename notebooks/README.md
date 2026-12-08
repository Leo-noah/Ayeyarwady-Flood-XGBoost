# Project Notebooks

These notebooks document the data preparation, experimental proxy-label
construction, XGBoost modelling, and evaluation workflow.

## Run order

| Order | Notebook | Purpose |
|---|---|---|
| 1 | 01_prepare_features.ipynb | Align and clean predictors; prepare yearly feature tables |
| 2 | 02_create_proxy_labels.ipynb | Construct seasonal Sentinel-1 proxy labels |
| 3 | 03_train_temporal_models.ipynb | Train and evaluate temporal experiments |
| 4 | 04_train_spatial_model.ipynb | Create spatial block splits and evaluate V4 |
| 5 | 05_evaluate_gfm_event.ipynb | Compare maps with the GFM event reference |

Only list notebooks actually included in this repository.

## Environment

From the repository root:

```bash
python -m venv .venv
```

Activate the environment, then install dependencies:

```bash
python -m pip install -r requirements.txt
python -m ipykernel install --user --name ayeyarwady-flood
jupyter lab
```

Select the `ayeyarwady-flood` kernel.

For reproducing an existing model, use the package versions from the
original training environment.

## Data prerequisites

See ../data/README.md.

Large source rasters, yearly Parquet tables and model artifacts are not
bundled with the repository.

Before running a notebook:

1. Configure its input and output paths.
2. Confirm that required files exist.
3. Check coordinate reference systems, grid alignment and nodata handling.
4. Confirm the expected feature names and order.

## Reproducibility checklist

For each notebook, document:

- Required input files.
- Output files.
- Package versions.
- Random seeds.
- Data split method.
- Classification threshold selection.
- Approximate runtime and hardware used.

Restart the kernel and run all cells in order before publishing a
reproducibility claim.

Remove credentials and private information from code and saved outputs.

## Evaluation rules

- Use training data to fit preprocessing and models.
- Select parameters and thresholds using validation data.
- Keep held-out test data separate from model selection.
- Keep each spatial block in one split across all years.
- Preserve feature encoding and column order during prediction.

The reported model metrics measure agreement with experimental SAR proxy
labels. They do not establish accuracy against field-verified flooding.

A GFM event comparison uses a different temporal reference from seasonal
proxy labels and must be interpreted separately.

## Notebook status

State whether each notebook was:

- Uploaded but not rerun.
- Rerun using the original local data.
- Verified in a fresh environment.

Do not imply that every notebook can run from a fresh clone unless the
required data and artifacts are accessible.

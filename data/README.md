# Data Preparation and Availability

Large datasets are stored outside this repository.

## Expected inputs

The workflow uses:

- Terrain and hydrology factors.
- Soil and geological factors.
- Annual rainfall and relative humidity.
- Dynamic World land-cover classes.
- Sentinel-1 dry/reference and wet-season composites.
- GFM event-reference layers for a separate comparison.

Record the exact provider and product for every input. Product names alone
are insufficient for reproduction.

## Data manifest

Complete the following table with the actual sources used:

| Input | Provider / product URL | Version or date range | Original resolution | Processing notebook |
|---|---|---|---|---|
| DEM and derivatives | To document | To document | To document | To document |
| Hydrology factors | To document | To document | To document | To document |
| Soil clay | To document | To document | To document | To document |
| Geological units | To document | To document | To document | To document |
| Rainfall | To document | To document | To document | To document |
| Relative humidity | To document | To document | To document | To document |
| Dynamic World LULC | To document | 2016–2025 | To document | To document |
| Sentinel-1 composites | To document | 2016–2025 | To document | To document |
| GFM event reference | To document | 2024-07-30 | To document | To document |

For each source, also record access date, units, nodata values and
redistribution conditions.

## Common analysis grid

- CRS: EPSG:32646.
- Resolution: 30 metres.
- Study area: Ayeyarwady, Myanmar.

Document the exact extent, raster transform, dimensions and resampling
method in the preparation notebook.

## Suggested local layout

```text
data/
├── raw/
├── processed/
│   ├── features_2016.parquet
│   ├── ...
│   └── features_2025.parquet
├── labels/
├── samples/
└── references/
```

This is a suggested layout. Update notebook paths to match the actual
location of your files.

## Proxy labels

The seasonal Sentinel-1 labels are experimental proxies, not independently
verified flood occurrence.

Document:

- Dry/reference and wet-season windows.
- Backscatter and change thresholds.
- Water and invalid-observation masks.
- Positive, negative and unknown label values.
- Sampling method and class distribution.

Sentinel-1 label-generating measurements must remain separate from the
model predictors used in the reported experiments.

## Small demonstration data

If redistribution is permitted, provide a small sample table with a
description of its columns.

If the sample is synthetic, label it clearly. A synthetic smoke test does
not reproduce the published scientific results.

## Files not included

Document where authorized users can obtain excluded rasters, feature
tables, samples and model artifacts.

Local drive paths alone are not a data-access procedure.

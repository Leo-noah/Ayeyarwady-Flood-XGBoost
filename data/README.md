# Data Preparation and Availability

This project uses environmental predictors and experimental seasonal
Sentinel-1 SAR proxy labels for flood-related modelling in Ayeyarwady,
Myanmar.

Large rasters, yearly feature tables and trained models are stored outside
this repository. The original local project directory is:

```text
E:\Ayeyarwady
```

A local path identifies the working files but is not a public download link.

## Study area and common analysis grid

- Geographic boundary: 94.8–95.8° E, 16.8–17.8° N.
- Model-grid CRS: EPSG:32646 — UTM Zone 46N.
- Model-grid pixel size: 30 metres.
- Grid dimensions: 3,590 columns × 3,733 rows.
- Total grid cells: 13,401,470.
- Pixel centres inside the supplied study boundary: 13,082,401.

The audited common-grid transform is:

```text
Affine(30, 0, 690780,
       0, -30, 1970290)
```

Corresponding projected bounds:

```text
Left:    690780
Bottom: 1858300
Right:   798480
Top:    1970290
```

The buffered DEM covers a larger extent than this model grid.

Source datasets have different native resolutions. Resampling them to
30 metres does not create additional source detail.

## Data manifest

| Input | Provider / product | Version or period | Native resolution / representation | Processing evidence |
|---|---|---|---|---|
| DEM and terrain derivatives | Copernicus DEM GLO-30; local DEM filename identifies release `2024_1` | Static elevation product | Approximately 30 m | Local DEM, slope/aspect and curvature rasters; cleaning in `Untitled.ipynb` |
| Hydrology factors | Local MERIT-based TWI/SPI estimates and derived stream-distance/drainage-density layers | Static | TWI/SPI filenames identify a 90 m source; exact upstream product/version remains unverified | Local hydrology rasters; cleaning in `Untitled.ipynb` |
| Soil clay | OpenLandMap clay content | v02; static | 250 m; six depth bands | `03_collect_predictors_2016_2025.js`; modelling selects the 0 cm band in `Untitled.ipynb` |
| Geological units | Local source metadata identifies GLiM v1.1 | Static | Vector geological units, rasterized to the analysis grid | `Ayeyarwady Rockunit.qmd`; aligned rock raster used by `Untitled.ipynb` |
| Rainfall | CHIRPS daily precipitation | v2.0; 2016–2025 | 0.05° grid | GEE export script; annual-total bands selected in `Untitled.ipynb` |
| Relative humidity | Derived from ERA5-Land hourly temperature and dew-point temperature | 2016–2025 | 0.1° grid | GEE export script; annual-mean RH bands selected in `Untitled.ipynb` |
| Land cover | Dynamic World V1 | Annual composites, 2016–2025 | 10 m source; exported to 30 m | GEE export script and `Untitled.ipynb` |
| Sentinel-1 composites | Copernicus Sentinel-1 GRD | Seasonal composites, 2016–2025 | Source-scene resolution varies; local composite exports are 30 m | `09_Sentinel1_dry_reference_wet_images.js`; proxy-label code in local notebooks |
| Event reference | Copernicus Global Flood Monitoring downloaded layers | 2024-07-30 event | Original download grid requires further verification; processed reference is 30 m | `Untitled3.ipynb` |

Notebook and script names above refer to recovered local files. They should
not be interpreted as available in the public repository unless uploaded.

### Product documentation and Earth Engine identifiers

**Copernicus DEM**

```text
COPERNICUS/DEM/GLO30_2024_1
```

https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_DEM_GLO30_2024_1

The release identifier is supported by the local DEM filename and the
quality-layer export script. The original DEM export procedure has not
yet been recovered.

**OpenLandMap soil clay**

```text
OpenLandMap/SOL/SOL_CLAY-WFRACTION_USDA-3A1A1A_M/v02
```

https://developers.google.com/earth-engine/datasets/catalog/OpenLandMap_SOL_SOL_CLAY-WFRACTION_USDA-3A1A1A_M_v02

**CHIRPS precipitation**

```text
UCSB-CHG/CHIRPS/DAILY
```

https://developers.google.com/earth-engine/datasets/catalog/UCSB-CHG_CHIRPS_DAILY

**ERA5-Land hourly**

```text
ECMWF/ERA5_LAND/HOURLY
```

https://developers.google.com/earth-engine/datasets/catalog/ECMWF_ERA5_LAND_HOURLY

**Dynamic World**

```text
GOOGLE/DYNAMICWORLD/V1
```

https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_DYNAMICWORLD_V1

**Sentinel-1**

```text
COPERNICUS/S1_GRD
```

https://developers.google.com/earth-engine/datasets/catalog/COPERNICUS_S1_GRD

For hydrology, the filenames identify MERIT-derived estimates, but the
exact collection identifier and derivation procedure still need recovery.

For geology, local QGIS metadata identifies GLiM v1.1 and cites Hartmann
and Moosdorf (2012), “The new global lithological map database GLiM:
A representation of rock properties at the Earth surface.” The original
download URL has not yet been recovered.

## Predictor preparation

### Terrain

Local files include:

```text
01_dem_copernicus_2024_1_30m_utm46n_buffer.tif
02_terrain_slope_aspect_30m.tif
09_profile_curvature_30m.tif
10_plan_curvature_30m.tif
```

Aspect is represented as sine and cosine for modelling.

The cleaning metadata records a minimum local slope of 0.1 degrees for
curvature handling. Missing curvature values are retained as missing
rather than replaced with zero.

### Hydrology

Local files include:

```text
11_TWI_MERIT_estimate_90m_source.tif
12_SPI_MERIT_estimate_90m_source.tif
13_distance_to_stream_centreline_m_fixed.tif
14_drainage_density_estimate.tif
15_stream_network_for_checking.tif
```

The model uses TWI, log1p-transformed SPI, stream distance and drainage
density.

These are derived estimates. Exact source versions, stream-extraction
thresholds and derivation settings remain to be documented.

### Soil clay

The source export contains depths:

```text
0, 10, 30, 60, 100 and 200 cm
```

The preparation notebook selects:

```text
clay_0cm_pct
```

Values represent clay percentage. The local audit found approximately
95.35% valid study-area coverage in the native clay raster.

### Geological units

The local cleaning metadata records four classes:

| Code | Class |
|---|---|
| 1 | Basic plutonic rocks |
| 2 | Mixed sedimentary rocks |
| 3 | Siliciclastic sedimentary rocks |
| 4 | Unconsolidated sediments |

Rock classes are categorical and are one-hot encoded for modelling.

### Rainfall

The source export contains both:

- January–December annual precipitation totals.
- May–October seasonal precipitation totals.

The feature-preparation notebook selects:

```text
rain_annual_mm_<year>
```

Therefore, the model rainfall predictor is annual total precipitation
in millimetres, not annual-average daily rainfall.

### Relative humidity

Relative humidity is calculated from hourly ERA5-Land:

```text
temperature_2m
dewpoint_temperature_2m
```

RH is calculated hourly before temporal averaging. The export script
clamps calculated values to the range 0–100%.

Both annual and May–October means were exported. The modelling notebook
selects:

```text
rh_annual_mean_pct_<year>
```

### Land cover

Annual Dynamic World composites use the modal class from available
cloud-masked observations.

Exports also retain valid-observation counts for quality inspection.

Class IDs are categorical. Nearest-neighbour sampling is used when
aligning them to the 30 m grid.

### Resampling and missing values

The preparation notebook uses:

- Bilinear resampling for continuous predictors.
- Nearest-neighbour resampling for categorical predictors.
- Missing values rather than zero for unavailable measurements.

Many source exports use `-9999` as nodata. Processing converts invalid
values to missing values as appropriate.

Always inspect each raster's metadata rather than assuming all files use
the same nodata value.

## Sentinel-1 seasonal proxy labels

The labels are experimental seasonal SAR proxies, not independently
verified flood observations.

For each target year:

- Dry/reference window: November of the preceding year through May.
- Wet-season window: June through October.
- Change: dry VV minus wet VV, in decibels.

The recovered notebook code uses:

### Proxy-positive: label 1

```text
dry VV > -14 dB
wet VV < -17 dB
dry VV - wet VV > 3 dB
```

### Proxy-negative: label 0

```text
dry VV > -14 dB
wet VV > -14 dB
abs(dry VV - wet VV) < 1.5 dB
```

### Unknown: label 255

Pixels that do not meet the valid positive or negative conditions remain
unknown and are excluded from labelled samples.

Validity and water masks must be interpreted from the applicable notebook.

Local composite filenames identify:

- 2016: relative orbit 106.
- 2017–2025: relative orbit 143.

SAR backscatter and SAR change are used to construct labels, not as
XGBoost predictors.

## GFM event-reference comparison

The independent event comparison uses downloaded layers for 30 July 2024:

- Observed flood extent.
- Reference water.
- Exclusion layer.
- An uncertainty layer processed locally under the name “Likelihood”.

The exact meaning and scale of the uncertainty layer must be checked
against product documentation before describing it as a probability.

The processed event reference uses:

```text
1   = GFM mapped flood
0   = GFM did not map flood
255 = excluded, reference water, unknown or nodata
```

A seasonal June–October proxy and a single-date event reference measure
different temporal phenomena. Their disagreement is not automatically
a model error.

GFM is an external reference, not field-verified ground truth.

## Local files and notebooks

Recovered notebook names:

```text
Untitled.ipynb
Untitled1.ipynb
Untitled2.ipynb
Untitled3.ipynb
Untitled4.ipynb
```

Observed contents include:

| Notebook | Observed role |
|---|---|
| Untitled.ipynb | Predictor cleaning, alignment and yearly feature preparation |
| Untitled1.ipynb | Proxy-label construction and early modelling workflows |
| Untitled2.ipynb | Temporal modelling and evaluation |
| Untitled3.ipynb | GFM preparation and event comparison |
| Untitled4.ipynb | V4 spatial-block modelling and evaluation |

These descriptions identify observed contents, not a guarantee that
each notebook runs independently from a fresh environment.

Important local directories include:

```text
E:\Ayeyarwady\
├── Cleaned_2016\
├── Cleaned_Data\
├── Training_2016_Cleaned\
├── Model_V2\
├── Model_V3\
├── Model_V4_Spatial10Year\
├── Validation_2024\
└── rainfall_annual_2016_2025\
```

## Sampling and model evaluation

The V4 metadata records:

- Years: 2016–2025.
- Labelled samples: 1,000,000.
- Spatial block size: 5,010 metres, approximately 5 km.
- Evaluation allocation: 70% training, 15% validation and 15% test blocks.
- Feature columns after encoding: 28.
- Classification threshold selected using validation blocks: approximately 0.82.

Each block must remain in a single evaluation split across all years.

The reported held-out spatial results belong to:

```text
V4_spatial_evaluation_model.ubj
```

The final refitted model uses all spatial blocks and all years. Its
metadata explicitly states that no independent test remains for that
refitted model.

Do not attribute the held-out evaluation directly to the all-data
refitted model.

## Availability and remaining provenance gaps

Not currently provided as a complete public download package:

- Large source rasters.
- Full yearly feature tables.
- Labelled sample tables.
- Trained model artifacts.
- Complete original export and derivation procedures.

Remaining items to verify:

- Exact hydrology source/version and derivation settings.
- Original DEM export procedure.
- Original GLiM download URL.
- Original GFM grid and full product identifiers.
- Source access dates.
- Applicable redistribution terms.
- A public data-access procedure or permitted demonstration dataset.

Access dates and provenance details should be recovered from records
rather than invented.

## Demonstration data

A small sample can be published only when redistribution is permitted.

Label synthetic examples explicitly. A synthetic smoke test demonstrates
that code runs; it does not reproduce the scientific evaluation results.

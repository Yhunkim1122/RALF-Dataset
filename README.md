# RALF Dataset

Satellite imagery and simulated nadir camera observations for *Reliability-Based Fusion of DEM and Image Matching for Navigation under Image Degradation and Reference Image Mismatch*.

This release contains **5,381 query images across nine scenarios**. Each scenario covers the first Monte Carlo repetition (`mc01`, MATLAB random seed 1000). The images were reconstructed from Sentinel-2A data at the simulated aircraft positions. Each frame covers 1,920 m × 1,920 m at 30 m per pixel.

| Scenario and time | Source patch | Simulated query |
|---|:---:|:---:|
| S2 · Mountain · 303 s | ![Mountain source](05_query_mc01/examples/S2_mtn_degr_mc01_t0303_before.png) | ![Degraded mountain query](05_query_mc01/examples/S2_mtn_degr_mc01_t0303_query.png) |
| S4 · Plain · 530 s | ![Plain source](05_query_mc01/examples/S4_plain_degr_mc01_t0530_before.png) | ![Degraded plain query](05_query_mc01/examples/S4_plain_degr_mc01_t0530_query.png) |
| L3 · Plain · 456 s | ![Plain source at 456 s](05_query_mc01/examples/L3_plain_dmg_mc01_t0456_before.png) | ![Locally altered query](05_query_mc01/examples/L3_plain_dmg_mc01_t0456_query.png) |

## Files

- [02_Sentinel2](02_Sentinel2) contains the blue band (B02) at 10 m and its product metadata. Open [B02_10m.vrt](02_Sentinel2/B02_10m.vrt) in QGIS with the adjacent `B02_10m` folder in place. The virtual raster assembles nine lossless GeoTIFF tiles into the original 10,980 × 10,980 grid. Row numbers increase southward and column numbers eastward.
- [03_model_inputs](03_model_inputs) contains the 30 m reference images used for matching. Both are 3,660 × 3,660 single-precision arrays.
  - For **S1–S5**, the normalized Sentinel-2A image is available as a GeoTIFF and as a MATLAB array (`img30`).
  - For **L1–L4**, [praf_landsat2001.mat](03_model_inputs/praf_landsat2001.mat) contains the processed Landsat-7 reference image (`l7gray30`). Negative values mark invalid pixels. Before matching, the study code replaced them with the mean of all nonnegative pixels.
- [05_query_mc01](05_query_mc01) contains one MAT file and one 16-bit PNG archive for each scenario. Use the [frame index](05_query_mc01/frame_index.csv) to locate an image by scenario and time, or browse [examples](05_query_mc01/examples).

The release covers image inputs only. It omits the elevation model, flight tracks, inertial and altimeter data, navigation estimates, and validation logs. Reproducing the full navigation experiments requires additional inputs.

## Scenarios

| ID | Terrain | Matching condition in the study | Query treatment | Frames |
|---|---|---|---|---:|
| S1 | Mountain | Same date | Level 0 | 589 |
| S2 | Mountain | Same date | Level 3 | 589 |
| S3 | Plain | Same date | Level 0 | 589 |
| S4 | Plain | Same date | Level 2 | 589 |
| S5 | Mountain to plain | Same date | Level 2 | 669 |
| L1 | Mountain | Cross-date | Image noise | 589 |
| L2 | Plain | Cross-date | Image noise | 589 |
| L3 | Plain | Cross-date | Image noise and localized changes | 589 |
| L4 | Mountain | Cross-date | Image noise and localized changes | 589 |

Level 0 includes appearance changes and noise. Levels 2 and 3 also allow simulated cloud cover. The L scenarios use a separate noise model. L3 and L4 include localized changes in eight circular regions along the route.

## Reading the images

Each MAT file in `05_query_mc01` contains `query`, a 64 × 64 × T double-precision array in [0, 1]. The vector `t` gives elapsed time in seconds at 1 Hz. The other fields are `scenario`, `mc`, `seed`, `severity`, and `cloud`. The field `cloud` records the simulation coefficient at each update. In L scenarios, `severity = 0` indicates that the same-date transformation was skipped.

```matlab
d = load('05_query_mc01/S2_mtn_degr_mc01.mat');
k = find(d.t == 303, 1);
imagesc(d.query(:,:,k), [0 1]);
axis image off
colormap gray
```

Use MAT arrays for numerical analysis. PNG values are rounded to the nearest integer after multiplication by 65,535. In `examples`, the suffixes `before`, `query`, and `reference` denote the source patch, the simulated observation, and the corresponding same-date reference patch.

## Source and processing

### Sentinel-2A

**Contains modified Copernicus Sentinel data 2026.** Source product from the [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/), acquired 8 January 2026. See the [Copernicus Sentinel data licence](https://ewds.climate.copernicus.eu/licences/ec-sentinel).

`S2A_MSIL2A_20260108T022141_N0511_R003_T52SCG_20260108T062615.SAFE`

The rasters use WGS 84 / UTM zone 52N (EPSG:32652). The upper-left outer corner is at 300,000 m east and 4,200,000 m north. B02 pixels were averaged in non-overlapping 3 × 3 blocks. Intensities were scaled linearly using the 1st and 99th percentiles (1098.5555555555557 and 2752.5555555555557) and clipped to [0, 1]. The first 30 m pixel center is at (300015, 4199985) m.

### Landsat-7

Landsat-7 imagery courtesy of the U.S. Geological Survey. Project records identify the source as a Landsat-7 ETM+ scene acquired on 10 January 2001 (WRS-2 path 116, row 034) and describe the reference image as the average of the red (B3) and near-infrared (B4) bands. The archive contains the processed array used in the experiments. The original bands and scene metadata were unavailable for independent verification of the preprocessing and georeferencing.

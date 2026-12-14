# FloodMapper Workspace — GhostisLive

Individual contributor workspace for **DisasterLens — FloodMapper**, focused on satellite-based flood extent mapping.

## Dataset Source

This workspace uses the **STURM-Flood** dataset (Sentinel-1 SAR + Sentinel-2 optical imagery paired with Copernicus EMS flood-water masks):

- **Zenodo (original):** [STURM-Flood](https://zenodo.org/records/12748983) — DOI `10.5281/zenodo.12748983`
- **Official repository:** [STURM-WEO/STURM-Flood](https://github.com/STURM-WEO/STURM-Flood)
- **Paper:** Notarangelo et al. (2025), *STURM-Flood: a curated dataset for deep learning-based flood extent mapping*, *Big Earth Data*, DOI `10.1080/20964471.2025.2458714`
- **Kaggle mirror (from `Flood-Mapping/README.md`):** [Satellite Imagery Dataset for Flood Mapping](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping)

Raw data and model weights stay local (`data/` is git-ignored territory) and are never committed.

## Planned Approach

1. **Inspect the data:** tile dimensions, band/channel layout, mask encoding, and how many events/regions the dataset covers.
2. **EDA:** channel distributions, flood vs. non-flood pixel balance, and a few image/mask pairs side by side.
3. **Preprocessing:** per-tile normalization, NaN handling, and reproducible train/val/test splits by event (not by tile) to avoid leakage.
4. **Baseline:** water-index threshold (NDWI where optical bands exist) plus a pixel-level Random Forest on spectral/backscatter features — something interpretable to beat.
5. **Segmentation model:** U-Net trained on image patches, input channels = available SAR/optical bands.
6. **Evaluation:** Precision, Recall, F1, and IoU on the held-out split, per event.
7. **Visualization:** input → ground truth → prediction panels to inspect spatial errors and false positives.

## Workspace Structure

```text
Flood-Mapping/GhostisLive/
├── flood_mapping.ipynb   # Planned workflow / starter notebook
└── README.md             # Approach and dataset documentation
```

## Status

Workspace setup only. No data downloaded, nothing trained or evaluated yet.

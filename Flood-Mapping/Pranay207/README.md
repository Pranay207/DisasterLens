# FloodMapper workspace - Pranay207

**Contributor:** Lakshmi Pranay Tej Ravulakol ([Pranay207](https://github.com/Pranay207))

This workspace addresses [issue #1](https://github.com/opencodeiiita/DisasterLens/issues/1).
It contains a starter notebook and an intended approach. Dataset inspection,
model training, and evaluation have not been performed.

## Files

- `floodmapper.ipynb`: project outline and an optional local dataset path check.
- `README.md`: dataset provenance, proposed workflow, and current status.

## Dataset source

Use the sources listed in the module's [README](../README.md):

- [STURM-Flood on Zenodo](https://zenodo.org/records/12748983), the original source.
- [Satellite Imagery Dataset for Flood Mapping on Kaggle](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping), the repository's alternative source.

The Zenodo record describes Sentinel-1 and Sentinel-2 imagery with corresponding
water masks across 60 flood events. It lists a Creative Commons Attribution 4.0
International license. Retain the dataset attribution and consult that record
for the data documentation and usage terms.

## Intended approach

1. Inspect tile metadata, band meanings, units, mask classes, and missing values.
   Check image-mask alignment before selecting a Sentinel-1 starting subset.
2. Separate flood events between training, validation, and test sets to avoid
   placing nearby tiles from the same event in different sets. If event identifiers
   are unavailable, establish a defensible geographic split before training.
3. Train a pixel-level Random Forest baseline using valid labeled pixels. Fit
   preprocessing on training data only, and exclude invalid or unlabeled pixels
   according to the dataset documentation. Consider a small U-Net after the
   baseline and data checks are reproducible.
4. Evaluate IoU, F1, precision, and recall on valid held-out pixels, and inspect
   prediction overlays and errors by event. Water masks alone may include permanent
   water; verify the labels before interpreting predicted water as flood extent.

## Open the notebook

Open `floodmapper.ipynb` in Jupyter with a Python 3 kernel and run all cells. The
starter uses only the Python standard library and runs without a dataset.

For later experiments, download and extract the dataset **outside this repository**.
Optionally set `FLOODMAPPER_DATA_DIR` to that directory before starting Jupyter.
The notebook checks the path only; it does not download or validate imagery.
Keep datasets, generated imagery, and model weights out of commits.

## AI assistance

AI assistance was used to draft and check this workspace, notebook, and proposed
workflow. The work is a setup and plan; it does not report experimental results.

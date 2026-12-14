# FloodMapper workspace - Pranay207

**Contributor:** Lakshmi Pranay Tej Ravulakol ([Pranay207](https://github.com/Pranay207))

Workspace for [issue #1](https://github.com/opencodeiiita/DisasterLens/issues/1),
with a proposed approach and executable examples of reference-mask inspection.

## Files

- `floodmapper.ipynb`: synthetic mask examples, input validation, and explanations.
- `README.md`: dataset sources, intended approach, and reproduction instructions.

## Dataset source

Use the sources listed in the module's [README](../README.md):

- [STURM-Flood on Zenodo](https://zenodo.org/records/12748983), the original dataset.
- [Satellite Imagery Dataset for Flood Mapping on Kaggle](https://www.kaggle.com/datasets/cosmicvoyager06/satellite-imagery-dataset-for-flood-mapping), the project-listed alternative.
- [Dataset authors' documentation](https://github.com/STURM-WEO/STURM-Flood).

STURM-Flood provides Sentinel-1 and Sentinel-2 imagery with corresponding water
masks. Consult the original documentation for band meanings, mask codes,
missing-value conventions, attribution, and license terms.

## Intended approach

The initial goal is a per-pixel water prediction from satellite measurements,
using an aligned reference mask as the target. First inspect one matched
image/mask pair: check dimensions, spatial alignment, band meanings, valid
values, and label conventions before choosing preprocessing. A small Random
Forest could then provide a pixel-level baseline using the verified image
measurements as features. Later experiments should separate flood events or
geographic areas across training, validation, and test sets, with preprocessing
fitted only on training data. Once predictions exist, evaluate IoU and F1 on
valid held-out pixels and inspect error overlays, interpreting predicted water
as flood extent only when the dataset's label definition supports it.

This is a proposed workflow. Real-image inspection, training, and model
evaluation have not been performed in this workspace.

## What the notebook demonstrates

The examples use invented labels: `0 = non-water`, `1 = water`, and `-1 = ignore`.
These are teaching conventions, not verified STURM-Flood mask codes.

| Synthetic example | Valid pixels | Water pixels | Ignored pixels | Water share of valid pixels |
| --- | ---: | ---: | ---: | ---: |
| Original mask | 10 | 4 | 2 | 40% |
| One non-water pixel changed to water | 10 | 5 | 2 | 50% |
| All pixels ignored | 0 | 0 | 12 | Undefined (`None`, printed as JSON `null`) |

The helper checks that the toy grid is nonempty and rectangular and contains
only the declared labels. Ignored pixels are excluded from the denominator.
These counts describe the included synthetic masks; they are not flood-area
estimates or model accuracy scores. IoU requires predictions and reference
labels, so it is not calculated here.

## Run

Open `floodmapper.ipynb` in Jupyter with a Python 3 kernel and run all cells.
The examples use only the Python standard library; no dataset or model weights
are needed. For future experiments, download imagery outside the repository
and document a verified image/mask pair before adapting the toy label rules.

## AI assistance disclosure

AI was used to draft this README, write the notebook examples and explanations,
and prepare and run validation. The contributor supplied the identifying
details. All displayed results come from the included synthetic examples.

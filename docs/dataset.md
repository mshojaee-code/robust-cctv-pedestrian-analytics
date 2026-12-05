# Dataset and split policy

## Detection: CrowdHuman

CrowdHuman contains full-body (FBOX), visible-body (VBOX) and head (HBOX) annotations. The primary detection target is the full-body person box. Ignore annotations must be handled explicitly; visible and head annotations are potential diagnostic or auxiliary signals, not replacements for the primary target.

| Partition | Images | Purpose |
|---|---:|---|
| Internal fit (official train) | 13,500 | Training |
| Internal development (official train) | 1,500 | Error analysis, hyperparameter and model selection |
| Official validation | 4,370 | Reserved final holdout |

The initial proposal reserved 10% of official training images for development. The historical manifest uses seed 42. The archived audit and RepGT reports contain the same original manifest bytes; identifier counts, uniqueness and disjointness were checked during this repository import. See `../data/split_provenance.json` for its fingerprint. This is an identifier-level check, not an image-content or near-duplicate leakage audit.

The available historical audit and RepGT metadata record that official validation was not used for those runs. Independent final evaluation is not claimed. Repeated use of the internal development split makes its results model-selection evidence, not an unbiased test estimate.

Obtain the dataset through the [official instructions](https://www.crowdhuman.org/download). Raw images, annotations and per-image identifiers are not included in this package. The archived manifest must be retained locally for exact split reproduction; the fingerprint alone cannot recreate it. Verify data and model distribution rights before publishing derived assets.

## Tracking: MOT20 (planned)

MOT20 is the proposed crowded-scene tracking benchmark. Choose disjoint video sequences for development, validation and final holdout before tuning. Do not randomly split individual frames from the same sequence. Actual sequence assignments and results are pending.

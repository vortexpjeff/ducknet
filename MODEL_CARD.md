---
license: cc-by-nc-sa-4.0
pipeline_tag: audio-classification
tags:
  - audio-classification
  - bioacoustics
  - perch
  - ducks
  - edge-ai
  - research
  - non-commercial
  - prototype
---

# DuckNet Research (0.1.0) — Perch 2

The Vortex Project builds non-invasive, edge-first bioacoustic monitoring tools for animal sanctuaries, shelters, homesteads, and companion-pet environments — not industrial or factory-farm setups. All models run locally on Raspberry Pi 4 hardware as human-in-the-loop review aids over frozen Google Perch 2.0 embeddings.

A provenance-locked binary `duck_vocalization_present` specialist head over frozen 1,536-dimensional Google Perch 2 embeddings. This is a **noncommercial research prototype** that was trialed as a field probe on 2026-12-28 and withdrawn the same day; it is **not currently deployed**. It remains an uncalibrated research prototype, not a field-validated model.

> **Status: noncommercial research prototype, not currently deployed after a 2026-12-28 field probe trial was withdrawn; not field-validated and not a calibrated probability model.** There are **no explicit local negatives** for this lane yet, so local specificity is unmeasured. A threshold crossing is a candidate-ranking signal for human review only; it is not an occurrence, abundance, welfare, health, emotion, behavior, or identity claim.

This repository publishes a safe JSON/NPZ research bundle, sanitized training and evaluation summaries, a dataset-level citation ledger, and checksum inventories. It contains no source audio, exact private training manifest rows, coordinates, private observation locations, uploader identities, credentials, private paths, or pickled model objects. The exact private training manifest and source joblib remain in private custody.

## Release identity

```text
Public release:          ducknet-research-0.1.0-perch2
Internal model name:     DuckNet 0.1.0
Runtime slug:            ducknet-research-candidate
Bundle ID:               d1accae9b5d739c3c39c0e15682fb533689c05e4586e1a0cb46bae669b6da0db
Field derivative bundle:  ducknet-0.1.0-field-probe (same weights; threshold 0.70)
Field bundle ID:          733bfcd3576c754ab0319f49efd5937fdb4d1f25ea349f1dd1d1032fdc09cdf1
Source joblib SHA-256:   aa5b176e46f7a78edd50ed51e91987acd9858e5c787fb83311d051b1eb0c6568
Logical dataset hash:    754a59a27ad847afd2c711e3ae130f2816a347afe3ed2e20bb7fec28db4b8f8e
Manifest JSONL SHA-256:  d187547ccc4deb0000036907de3b487edc2fc45c0f0c56c36b406dc9d06732f2
```

The logical dataset hash covers exact training-window identities, source families, provenance groups, labels, and partitions. The source joblib and exact local manifests are not public. No closed datasets were used.

## Inference contract

| Field | Value |
|---|---|
| Input audio to Perch | 5 seconds, 32 kHz, mono, float32 |
| Input to DuckNet | one 1,536-dimensional Perch 2 embedding |
| Output | uncalibrated ranking score for `duck_vocalization_present` |
| Research threshold | `0.63` |
| Field-probe threshold (withdrawn trial) | **0.70** (field derivative `ducknet-0.1.0-field-probe`; same weights; trialed 2026-12-28 and withdrawn; validation-selected, not calibrated) |
| Serialization | checked JSON metadata plus NPZ numeric arrays (`allow_pickle=False`) |
| Perch model-tree SHA-256 | `3fb2d54b3e34534f1130052b25737e54bbb5ebfd340ec040d4510772b64c81ff` |

The Perch weights are not included. This head cannot score raw waveforms by itself. The research bundle threshold (0.63) was selected by maximum binary F1 on the validation partition only; it is not a calibrated probability. The 2026-12-28 field probe trial used a separate derivative bundle (same weights, model_slug `ducknet-0.1.0-field-probe`, threshold 0.70) because the 0.63 threshold produced borderline overnight false positives; that trial was withdrawn the same day and is not currently deployed. Both thresholds remain provisional and not calibrated on a prospective field block. No threshold was selected on the test partition.

## Training sources

This release fits **2,994 training windows**: **323 positive** and **2,671 negative**.

| Source lane | Rows fitted | Positive | Negative | Rights lane | Citation |
|---|---:|---:|---:|---|---|
| ESC-50 | 2,000 | 0 | 2,000 | `research_noncommercial` | [1] |
| FSD50K | 671 | 0 | 671 | `core_releasable` | [2] |
| iNaturalist duck sound observations | 262 | 262 | 0 | `core_releasable` | [3] |
| Private local acoustic research collection; location withheld | 61 | 61 | 0 | `private_local` | [4] |
| **Total** | **2,994** | **323** | **2,671** | | |

Source-family and provenance-group balancing keeps any one source from dominating. Local data are retained in a separate private provenance lane and are not redistributed.

- Local positives are tag-backed confirmed review tags; only 61 local spans exist, so local evidence is early.
- There are no explicit local negatives for DuckNet yet; specificity is measured only on public negative labels, not on reviewed local absence.

Partition totals:

| Partition | Positive | Negative | Total |
|---|---:|---:|---:|
| Train | 233 | 1,893 | 2,126 |
| Validation | 40 | 364 | 404 |
| Test | 50 | 414 | 464 |

## Research evidence

### Combined test partition

| Metric | Result |
|---|---:|
| Average precision | 0.9872 |
| F1 | 0.9375 |
| Precision | 0.9783 |
| Recall | 0.9000 |
| Positive support | 50 |
| Evaluated samples | 464 |

The combined test partition includes held-out local rows and held-out public rows; it is not a field validation set. Public test metrics are partly same-corpus held-outs and should not be read as new-site performance.

### Confirmed local target clips

Local positives are tag-backfilled confirmed review clips from the private local acoustic collection: **61 spans across 48 recordings and 27 dates**. They are grouped by source recording and split across partitions.

| Local evidence | Result |
|---|---:|
| Held-out local test positives flagged | 9/9 |
| Local test recall | 1.000 |
| Local validation positives flagged | 5/6 |
| Local validation recall | 0.833 |
| All local confirmed target clips at prototype threshold (optimistic; includes training rows) | 57/61 |

Lane-specific local validation detail: **5/6 (83.3%)**. Treat these as small prototype diagnostics; Duck and especially Goat local holdouts are very small.

### Source diagnostics (test partition unless noted)

| Source / label | Flagged | Support | Rate |
|---|---:|---:|---:|
| iNaturalist duck test | 36 | 41 | 0.878 recall |

| Local target test | 9 | 9 | 1.000 recall |
| ESC-50 negative test | 0 | 289 | 0.0000 false-positive rate |
| FSD50K negative test | 1 | 125 | 0.0080 false-positive rate |

Public-negative false-positive rates are measured against source labels and are not local field absence rates. Local specificity is **not measured** for this prototype.

## What this model is

- A binary research head for whether an exact five-second window contains an audible duck vocalization.
- A candidate-ranking tool for human review, using the same frozen Perch 2 embedding contract as the other specialist heads.
- A public-plus-local prototype trained with explicit source families, provenance groups, and public negative controls.

## What it is not

- Not a calibrated probability or a prevalence-adjusted detector.
- Not evidence of duck presence, absence, abundance, welfare, health, emotion, valence, behavior, identity, age, sex, or breed.
- Not a species classifier and not a calibrated or field-validated model.
- Trialed in the field listener alongside PigNet V4 on 2026-12-28 and withdrawn the same day after unsatisfactory field precision; not validated across seasons, recorders, or sites.
- Not trained to predict source-study context, valence, or welfare labels; those fields are provenance only.

## Known limits

- **No explicit local negatives** for this lane yet; local specificity and field false-positive rates are unmeasured.
- Local positives are tag-backfilled from human review tags, not fresh independent adjudications of every new-lane clip.
- Only 61 local positive spans across 48 recordings and 27 dates; local holdout evidence is early.


- Public clips are weakly labeled and center-cropped/padded to 5 seconds; public negative labels are source-declared controls, not reviewed local absences.
- Local deployment is a review-routing system, not an autonomous ecological detector. Scores are uncalibrated ranking scores, not probabilities.
- A research threshold selected on validation F1 is not interchangeable with stricter field operating points. The withdrawn 2026-12-28 field trial used derivative threshold 0.70; local confirmed-duck recall at 0.70 is 57/61 including training rows, with no explicit local negatives yet.
- Perch 2 weights are an external dependency and are not redistributed.

## Load the checked bundle

```python
import numpy as np

w = np.load("bundle/weights.npz", allow_pickle=False)
z = (embedding.astype(np.float64) - w["scaler_mean"]) / w["scaler_scale"]
logit = float(w["coef"][0] @ z + w["intercept"][0])
score = 1.0 / (1.0 + np.exp(-np.clip(logit, -60, 60)))
```

The input must be one finite 1,536-dimensional Perch 2 embedding. Do not feed raw audio or BirdNET logits directly into this head.

## Verify the package

```bash
sha256sum --check SHA256SUMS
cd bundle && sha256sum --check SHA256SUMS
```

Load `bundle/weights.npz` only with `allow_pickle=False`. `release/training-summary.json` records the safe-bundle-to-joblib score agreement check.

## Rights and provenance

This release is distributed under **CC BY-NC-SA 4.0** for noncommercial research, because ESC-50-derived material contributed to fitting. It is subject to all upstream terms.

| Component | License / boundary |
|---|---|
| This model release | CC BY-NC-SA 4.0 |
| ESC-50-derived material | CC BY-NC 3.0; research/noncommercial lane |
| FSD50K | dataset curation CC BY 4.0; item-level Freesound licenses vary; only CC0/CC BY items used |
| iNaturalist media | per-observation CC0 or CC BY only when used |
| Goat Bleatings | CC BY 4.0 when used; farm-context public data |
| Private local archive | private local research material; no audio or exact manifests redistributed |
| Perch 2 weights | not included; see upstream terms |

No source audio is redistributed. No coordinates, private paths, uploader identities, or private observation locations are included. This release grants no rights to upstream recordings or Perch weights.

## Dataset citations

1. Piczak, K. J. (2015). ESC: Dataset for Environmental Sound Classification. In Proceedings of the 23rd ACM International Conference on Multimedia (pp. 1015–1018). ACM. https://doi.org/10.1145/2733373.2806390 License: CC BY-NC 3.0.
2. Fonseca, E., Favory, X., Pons, J., Font, F., & Serra, X. (2022). FSD50K: An Open Dataset of Human-Labeled Sound Events. IEEE/ACM Transactions on Audio, Speech, and Language Processing, 30, 829–852. https://doi.org/10.1109/TASLP.2021.3133208 Dataset: https://doi.org/10.5281/zenodo.4060432. License: Dataset curation CC BY 4.0; item-level Freesound licenses vary; only CC0/CC BY items used.
3. iNaturalist contributors (2026). Observation sound media accessed through the iNaturalist API, snapshot 2026-12-25: Mallard (Anas platyrhynchos) and Muscovy Duck (Cairina moschata). Per-observation CC0 or CC BY only. https://www.inaturalist.org License: Per-observation CC0 or CC BY; no blanket dataset license.
4. The Vortex Project (2026). Private local acoustic research collection; location withheld. Human-reviewed acoustic curation decisions; audio and exact local manifests are not redistributed. License: Private local research material; no redistribution.
5. van Merriënboer, B., Dumoulin, V., Hamer, J., Harrell, L., Burns, A., & Denton, T. (2025). Perch 2.0: The Bittern Lesson for Bioacoustics. arXiv:2508.04665. https://arxiv.org/abs/2508.04665 License: Upstream Perch model terms apply; weights are not redistributed here.

Machine-readable roles, rights lanes, DOIs, URLs, and row counts are in `release/dataset-citations.json`.

## Suggested citation

The Vortex Project (2026). *DuckNet Research (0.1.0) — Perch 2: a noncommercial multi-taxa bioacoustics research prototype* [Model]. Hugging Face. https://huggingface.co/TheVortexProject/ducknet-research-0.1.0-perch2

## Source

- Model release, bundle, and citation registry: https://github.com/vortexpjeff/ducknet
- Public model mirror: https://huggingface.co/TheVortexProject/ducknet-research-0.1.0-perch2
- Training code repository: https://github.com/vortexpjeff/insectnet

Continuous field activation telemetry for this deployment has not yet been published. The raw field archive, review ledger, sensor configuration, and exact local manifests are intentionally not published.

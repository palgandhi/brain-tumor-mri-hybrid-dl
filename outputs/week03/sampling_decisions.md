# Week 03 — Sampling & Preprocessing Decisions

- **Dataset Size:** 3,049 usable slices across 232 patients (`0` empty masks across all 3,064 raw scans).
- **Small & Large Mask Outliers:** Retain all non-empty `512×512` slices (`0.10%` to `9.71%` tumor area). Small masks represent valid peripheral/pituitary lesions and dark-core masks (`22` slices) represent cystic/necrotic or sinus-adjacent anatomy.
- **Resolution Exclusions:** Keep all 15 `256×256` slices from patient `108931` excluded (`outputs/exclusions.csv`).
- **Class Imbalance:** Retain all slices in `outputs/week02/` splits and apply class weighting (`meningioma` 23.2%, `glioma` 46.8%, `pituitary` 30.0%) + Dice loss during training rather than discarding slices.
- **Site/Scanner Confounding Risk:** `MR-prefix` (1,221 slices, mean max `5,134`) is 100% `glioma` (85.6% of all gliomas), while `Numeric` (1,828 slices, mean max `2,251`) covers all 3 classes. Per-scan `[0, 1]` intensity scaling + train-only z-score normalization are mandatory to avoid scanner-brightness shortcuts, and evaluation should check glioma performance separately on `Numeric` vs. `MR-prefix` patients.

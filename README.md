# Brainybeam Internship — Brain Tumor Detection, Classification & MRI Segmentation

> Repository for weekly internship tasks at **Brainybeam Info-Tech Pvt. Ltd.**

---

## Week 01 — Dataset Inventory & Audit

- Standalone notebook: [`week01_dataset_audit.ipynb`](week01_dataset_audit.ipynb)
- Manifest: [`outputs/manifest.csv`](outputs/manifest.csv) (`file_path`, `patient_id`, `tumor_type`, `slice_count`, `mask_path`)
- Exclusions: [`outputs/exclusions.csv`](outputs/exclusions.csv)
- Audit summary: [`outputs/audit_summary.csv`](outputs/audit_summary.csv)

| Tumor Type | Total Scans | Excluded | Usable Scans | Usable Patients | Avg Slices / Patient | Median Tumor Area (%) |
|---|---:|---:|---:|---:|---:|---:|
| `meningioma` | 708 | 0 | 708 | 82 | 8.6 | 1.52% |
| `glioma` | 1,426 | 0 | 1,426 | 89 | 16.0 | 1.83% |
| `pituitary` | 930 | 15 | 915 | 61 | 15.0 | 0.67% |
| **Total** | **3,064** | **15** | **3,049** | **232** | **13.1** | **1.29%** |

---

## Week 02 — Patient-Disjoint Splits, Resizing, Normalization & Augmentation

- Standalone notebook: [`week02_preprocessing_and_splits.ipynb`](week02_preprocessing_and_splits.ipynb)
- Patient-disjoint split manifests (`0` overlapping patients across splits):
  - [`outputs/week02/train_manifest.csv`](outputs/week02/train_manifest.csv) — **2,087** slices (**162** patients)
  - [`outputs/week02/val_manifest.csv`](outputs/week02/val_manifest.csv) — **488** slices (**35** patients)
  - [`outputs/week02/test_manifest.csv`](outputs/week02/test_manifest.csv) — **474** slices (**35** patients)
- Train-only normalization stats (`mean=0.156354`, `std=0.165471`): [`outputs/week02/norm_stats.json`](outputs/week02/norm_stats.json)
- Verification plots:
  - [`outputs/week02/intensity_normalization.png`](outputs/week02/intensity_normalization.png)
  - [`outputs/week02/before_after_grid.png`](outputs/week02/before_after_grid.png)

---

## Week 03 — EDA, Scanner Variation & Anomaly Review

- Standalone notebook: [`week03_eda_and_anomalies.ipynb`](week03_eda_and_anomalies.ipynb)
- Per-slice metrics & documented decisions:
  - [`outputs/week03/slice_stats.csv`](outputs/week03/slice_stats.csv)
  - [`outputs/week03/sampling_decisions.md`](outputs/week03/sampling_decisions.md)
- Plots:
  - [`outputs/week03/class_counts.png`](outputs/week03/class_counts.png)
  - [`outputs/week03/mask_area_histograms.png`](outputs/week03/mask_area_histograms.png)
  - [`outputs/week03/scanner_intensity_distributions.png`](outputs/week03/scanner_intensity_distributions.png)
  - [`outputs/week03/representative_and_outliers.png`](outputs/week03/representative_and_outliers.png)

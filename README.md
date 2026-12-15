# Brainybeam Internship — Brain Tumor Detection, Classification & MRI Segmentation

> Repository for weekly internship tasks at **Brainybeam Info-Tech Pvt. Ltd.**

## Week 01 — Dataset Inventory & Audit

- Standalone notebook: [`week01_dataset_audit.ipynb`](week01_dataset_audit.ipynb)
- Manifest: [`outputs/manifest.csv`](outputs/manifest.csv) (`file_path`, `patient_id`, `tumor_type`, `slice_count`, `mask_path`)
- Exclusions: [`outputs/exclusions.csv`](outputs/exclusions.csv)
- Audit summary: [`outputs/audit_summary.csv`](outputs/audit_summary.csv)

### Verification Checks
- **Patient identifiers & labels:** 0 missing patient IDs, 0 unknown labels, 0 patients with conflicting tumor types.
- **Duplicate check:** 0 exact duplicate MRI slices across all 3,064 scans.
- **Image–mask alignment:** 100% mask coverage (`3,064 / 3,064`), max `tumorBorder` vs. `tumorMask` bounding-box offset `3.73 px` (`<= 5.0 px` threshold).
- **Exclusions:** 15 `pituitary` slices (patient `108931`) excluded for non-standard `256 x 256` resolution.

## Usable Counts per Category

| Tumor Type | Total Scans | Excluded | Usable Scans | Usable Patients | Avg Slices / Patient | Median Tumor Area (%) |
|---|---:|---:|---:|---:|---:|---:|
| `meningioma` | 708 | 0 | 708 | 82 | 8.6 | 1.52% |
| `glioma` | 1,426 | 0 | 1,426 | 89 | 16.0 | 1.83% |
| `pituitary` | 930 | 15 | 915 | 61 | 15.0 | 0.67% |
| **Total** | **3,064** | **15** | **3,049** | **232** | **13.1** | **1.29%** |

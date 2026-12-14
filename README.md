# Brainybeam Internship — Brain Tumor Detection, Classification & MRI Segmentation

> Repository for weekly internship tasks at **Brainybeam Info-Tech Pvt. Ltd.**

## Week 01 — Dataset Inventory & Audit

- Standalone notebook: [`week01_dataset_audit.ipynb`](week01_dataset_audit.ipynb)
- Manifest: [`outputs/manifest.csv`](outputs/manifest.csv) (`file_path`, `patient_id`, `tumor_type`, `slice_count`, `mask_path`)
- Exclusions: [`outputs/exclusions.csv`](outputs/exclusions.csv)

## Usable Counts per Category

| Tumor Type | Total Scans | Excluded | Usable Scans | Usable Patients |
|---|---:|---:|---:|---:|
| `meningioma` | 708 | 0 | 708 | 82 |
| `glioma` | 1,426 | 0 | 1,426 | 89 |
| `pituitary` | 930 | 15 | 915 | 61 |
| **Total** | **3,064** | **15** | **3,049** | **232** |

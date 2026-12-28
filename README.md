# WB-DWI vertebral marrow ADC calibration — analysis code and aggregate results

Companion archive for the Research Article *Does Whole-Station Calibration Reduce Vertebral Marrow ADC Error with Deep Learning Reconstruction of Whole-Body Diffusion-Weighted MRI in Multiple Myeloma?* (Journal of Magnetic Resonance Imaging).

## Version

This archive was regenerated for the final extraction of the study: 101 examinations, 603 paired station records (all matched sections of the two reconstructions retained, 19–53 sections per station, 39 in the median station) and 200 candidate vertebral regions in 100 examinations. An earlier version of this archive was computed from a truncated extraction (597 station records, at most 40 sections per station) and is superseded.

## Scope and boundaries

- This archive contains statistical analysis scripts and de-identified aggregate JSON results only.
- It contains **no** DICOM images, patient-level records, linkage keys, reader rating forms, or identifying patient information.
- It does **not** include the proprietary reconstruction software (AIR Recon DL) or scanner-acquired images, which are not owned by the authors. All statements and analyses concern the study's statistical code.
- Full re-execution from source data requires the authorized local de-identified research outputs; these protected inputs are intentionally not distributed. The aggregate JSON files under `results/` permit independent verification of the numerical results reported in the manuscript.

## Contents

```
code/06_PatientCV_R305.py          Patient-grouped five-fold calibration, cross-validation and bootstrap (Python 3.13, standard library)
code/08_MaskAudit_R305.py          Post hoc voxel-coverage / common-mask audit (Table S5 and the full-coverage sensitivity analysis)
code/11_Reader2_Agreement_R284.py  Reader-2 rating agreement and exact McNemar calculations
code/13_DualReader_R305.py         Dual-reader held-out evaluation and sensitivity analyses
results/07_Validation_Audit_R305.json   Cohort audit, full-cohort equations, threshold counts and out-of-fold errors (Tables 4 and S7; Figure 4)
results/09_MaskAudit_R305.json          Station-level threshold discordance and full-coverage regional analysis (Table S5)
results/14_DualReader_Results_R305.json Reader agreement and dual-reader held-out analyses (Table S12)
results/15_Validation_R305.json         Out-of-fold errors for all reported cohorts with separate and common regional masks (Table 4; Table S13)
MANIFEST.sha256                    SHA256 checksums of all files in this archive
```

## Environment

- `06_PatientCV_R305.py`, `08_MaskAudit_R305.py`, `11_Reader2_Agreement_R284.py` and `13_DualReader_R305.py`: Python 3.13, standard library only. They read de-identified aggregate JSON inputs and require no DICOM access.
- `15_Validation_R305.json` is the aggregate output of the validation re-run on the same final extraction; its script is not included because it reads the protected reader-return files.

## Note on script headers

`11_Reader2_Agreement_R284.py` retains a "Coordinator only" header from the blinded reader-2 assessment phase of the parent study. The released script contains no participant mapping key, rating forms, or image data; those protected inputs remain within the study.

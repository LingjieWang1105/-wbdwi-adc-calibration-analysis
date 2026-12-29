# WB-DWI vertebral marrow ADC calibration — analysis code and aggregate results

Companion archive for the Research Article *Does Whole-Station Calibration Reduce Vertebral Marrow ADC Error with Deep Learning Reconstruction of Whole-Body Diffusion-Weighted MRI in Multiple Myeloma?* (Journal of Magnetic Resonance Imaging).

## Scope and boundaries

- This archive contains statistical analysis scripts and de-identified aggregate JSON results only.
- It contains **no** DICOM images, patient-level records, linkage keys, reader rating forms, or identifying patient information.
- It does **not** include the proprietary reconstruction software (AIR Recon DL) or scanner-acquired images, which are not owned by the authors. All statements and analyses concern the study's statistical code.
- Full re-execution from source data requires the authorized local de-identified research outputs and, for `common_mask.py`, source DICOM within the study environment. These protected inputs are intentionally not distributed. The aggregate JSON files under `results/` permit independent verification of the numerical results reported in the manuscript.

## Contents

```
code/06_PatientCV_R283.py          Patient-grouped five-fold calibration, cross-validation and bootstrap (Python 3.13, standard library)
code/08_MaskAudit_R284.py          Post hoc voxel-coverage / common-mask audit
code/11_Reader2_Agreement_R284.py  Reader-2 rating agreement and exact McNemar calculations
code/13_DualReader_R285.py         Dual-reader held-out evaluation and sensitivity analyses
code/common_mask.py                Common-valid-voxel feature extraction from source DICOM (pydicom 3, NumPy, Pillow)
code/intersection_validation.py    Post hoc common-mask held-out validation
results/07_Validation_Audit_R283.json
results/09_MaskAudit_R284.json
results/14_DualReader_Results_R285.json
results/native_audit.json
results/R287_crosscheck.json
results/R287_fold_and_station_audit.json
results/R287_coordinate_audit.json
results/R287_intersection_aggregates.json
MANIFEST.sha256                    SHA256 checksums of all files in this archive
```

## Environment

- `06_PatientCV_R283.py`, `08_MaskAudit_R284.py`, `11_Reader2_Agreement_R284.py`, `13_DualReader_R285.py` and `intersection_validation.py`: Python 3.13, standard library only.
- `common_mask.py`: Python with `pydicom` 3, `numpy` and `Pillow`; run only inside the authorized study environment, and never distribute its study-internal cache.

## Note on script headers

`11_Reader2_Agreement_R284.py` retains a "Coordinator only" header from the blinded reader-2 assessment phase of the parent study. The released script contains no participant mapping key, rating forms, or image data; those protected inputs remain within the study.

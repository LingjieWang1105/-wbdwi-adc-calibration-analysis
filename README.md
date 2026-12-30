# WB-DWI vertebral marrow ADC calibration — analysis code and aggregate results

Companion archive for the Research Article *Scale- and Mask-Dependent Performance of Whole-Station ADC Calibration in Vertebral Marrow after Deep-Learning Reconstruction of Whole-Body Diffusion-Weighted MRI in Multiple Myeloma* (Magnetic Resonance Imaging).

> **Note on the manuscript version.** The files released here are those referenced by the submitted manuscript version (R318), which reports the regional primary endpoint and Supplementary Tables S1–S15. Two files in this archive (`17_StationHoldout_R312.py` and `17_StationHoldout_R312.json`) belong to an earlier internal draft version (R312) and are **not** reported in the submitted manuscript; they are retained for transparency about the analysis history. The text "Supplementary Table S16" that appears inside those two files (the script docstring and the JSON `design` field) refers to the R312 draft's own supplementary material and does not correspond to any table in the submitted version. See "Version 312" below.

## Version

### Version 312 - station-level held-out check added

Version 312 keeps all Version 306 files unchanged and adds two files for a station-level held-out evaluation. **These two files are from an earlier internal draft (R312) and are not reported in the submitted manuscript version (R318), which does not contain Supplementary Table S16.** They are retained here to document the analysis history:

```
code/17_StationHoldout_R312.py       Recomputes station-level held-out MAE/RMSE and bootstrap CIs (stdlib)
results/17_StationHoldout_R312.json  Aggregate metrics only: 603 stations, points and 95% CIs
```

The check used the identical five patient folds (seed 279) and 2000 within-fold patient bootstrap refits (seed 280) as the regional validation, refitting the station equation on training-fold station means and evaluating it on held-out stations. Held-out station MAE fell from 32.4 to 20.2 (change, −12.2; 95% CI, −13.5 to −11.0) and RMSE from 37.7 to 25.6 (−12.1; −13.6 to −10.5) in 10^-6 mm2/s. This is a station-level result only; vertebral regions were not evaluated here. The released JSON contains aggregate metrics only, with no station-level or patient-level rows; full recomputation requires the authorized de-identified research outputs.

The values above are therefore **not** results of the submitted manuscript, which reports the regional primary endpoint (held-out separate-mask MAE change +0.3 × 10^-6 mm2/s; 95% CI, −3.9 to 5.0) and does not present a station-level held-out analysis.


This archive was regenerated for the final extraction of the study: 101 examinations, 603 paired station records (all matched sections of the two reconstructions retained, 19–53 sections per station, 39 in the median station) and 200 candidate vertebral regions in 100 examinations. An earlier version of this archive was computed from a truncated extraction (597 station records, at most 40 sections per station) and is superseded.

### Version 306 - temporal external check added

Version 306 keeps all 603-station files of version 305 unchanged and adds two files for the temporal external check
reported in the manuscript (Supplementary Table S14A/S14B):

```
code/16_TemporalExternal_R306.py     Recomputes the station-level metrics of the check and its bootstrap CIs (numpy)
results/16_TemporalExternal_R306.json  54 paired station means from nine examinations and the summary values
```

The check applied the frozen station equation (ADC_DL-off = 86.9479 + 0.96115 x ADC_DL-on) without refitting to nine
examinations performed on 11-21 April 2025 that were not among the 107 screened examinations and shared no patients
with the main cohort (same institutional review board approval, 2024689). It covered 54 paired stations and 2,081
matched sections (24-51 per station). Errors were relative to DL-off; 95% CIs resampled the nine examinations
(4,000 replicates, seed 20261228). Only station means are included: vertebral regions were not reread, so these files
do not support a regional validation of the equation. De-identification follows the same rules as the other files
(examination codes E01-E09 only; no dates, identifiers or images).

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
code/16_TemporalExternal_R306.py   Temporal external check: station-level metrics and bootstrap CIs (numpy)
results/16_TemporalExternal_R306.json  Nine examinations, 54 station means, frozen-equation summary (Table S14A/S14B)
code/17_StationHoldout_R312.py    Station-level held-out check (earlier R312 draft; not reported in the submitted R318 version)
results/17_StationHoldout_R312.json  Station-level aggregate metrics and 95% CIs (earlier R312 draft; not reported in the submitted R318 version)
MANIFEST.sha256                    SHA256 checksums of all files in this archive
```

## Environment

- `06_PatientCV_R305.py`, `08_MaskAudit_R305.py`, `11_Reader2_Agreement_R284.py` `, `13_DualReader_R305.py` and `17_StationHoldout_R312.py`: Python 3.13, standard library only. `16_TemporalExternal_R306.py`: Python 3.13 with numpy (default_rng stream and percentile as used for the reported CIs). They read de-identified aggregate JSON inputs and require no DICOM access.
- `15_Validation_R305.json` is the aggregate output of the validation re-run on the same final extraction; its script is not included because it reads the protected reader-return files.

## Note on script headers

`11_Reader2_Agreement_R284.py` retains a "Coordinator only" header from the blinded reader-2 assessment phase of the parent study. The released script contains no participant mapping key, rating forms, or image data; those protected inputs remain within the study.

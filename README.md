# BioFIND MEG/MRI biomarker analysis — DPUK / JNE

Research code for analysing magnetoencephalography (MEG) and structural magnetic resonance imaging (MRI) data from the **BioFIND** cohort, developed and adapted in the course of **Alwani Liyana Ahmad's PhD research**. The principal application is distinguishing healthy controls (HC) from participants with mild cognitive impairment (MCI), with particular emphasis on MEG spectral biomarkers, source reconstruction, machine learning, and multimodal MEG–MRI integration.

**Associated publications:**

Ahmad, A. L., Sanchez-Bornot, J., Sotero, R. C., Coyle, D., Idris, Z., & Faye, I. (2026). Towards improving Alzheimer’s intervention: a machine learning approach for biomarker detection through combining MEG and MRI pipelines. *Journal of Neural Engineering*, **23**(6), 066064. [doi:10.1088/1741-2552/aebb66](https://doi.org/10.1088/1741-2552/aebb66).

See [CITATION.cff](https://github.com/JMSBornot/DPUK-JNE-code/blob/main/CITATION.cff) for the preferred citation and [licensing and contact](#licensing-and-contact) for reuse terms.

Ahmad, A. L., Faye, I., Idris, Z., Sanchez-Bornot, J., Sotero, R. C., Coyle, D., & Hamed, Y. (2025, August). MEG Spectral Biomarkers of Alzheimer's Disease: Integrating MEG and MRI Features Using the BioFIND Dataset. In **2025 10th International Conference on Biomedical Signal and Image Processing (ICBIP)** (pp. 272-276). IEEE. [https://ieeexplore.ieee.org/abstract/document/11284312](https://ieeexplore.ieee.org/abstract/document/11284312)

Ahmad, A. L., Idris, Z., Faye, I., Sanchez-Bornot, J., Sotero, R. C., & Coyle, D. (2024, December). Magnetoencephalography brain spectral biomarkers of Alzheimer's disease: a promising approach demonstrated with the BioFIND dataset. In **2024 IEEE-EMBS Conference on Biomedical Engineering and Sciences (IECBES)** (pp. 108-113). IEEE. [https://ieeexplore.ieee.org/abstract/document/10991297](https://ieeexplore.ieee.org/abstract/document/10991297)



> **Scope and status:** This is a collection of research scripts, not a packaged or automatically tested application. Some files are earlier benchmark implementations, supporting utilities, or exploratory analyses. Configuration and access to the authorised research data are necessary before execution. The publication is the definitive reference for the reported study design and results.

## Research context

The BioFIND dataset contains eyes-closed resting-state MEG recordings from **324 participants (166 HC; 158 MCI)** collected at two sites, together with structural MRI where available. The data are organised using the Brain Imaging Data Structure (BIDS) and made available for authorised analysis through the secure **Dementias Platform UK (DPUK)** environment.

This repository supports comparisons of:

- Sensor-space MEG features from magnetometers and planar gradiometers.
- Source-space MEG features obtained with alternative inverse methods, including **COH, MSP, EBB, LCMV and eLORETA**.
- Relative spectral power in conventional delta, theta, alpha, beta and gamma bands.
- Structural MRI-derived regional measurements, and combined MEG–MRI predictors.
- Classification methods such as SVM, naïve Bayes, KNN, ensemble methods and regularised logistic regression (**GLMNET**).
- Repeated and nested cross-validation experiments and statistical summaries.

The repository also contains **functional connectivity** analyses (amplitude-envelope correlation, coherence, imaginary coherency and debiased weighted phase-lag index). These are related research workflows; they should **not** all be assumed to form part of the associated JNE spectral-biomarker publication.

## Processing workflow

Choose the analysis that matches your inputs. The scripts run in stages, and each route produces a feature table for classification.

| Analysis | Steps |
| --- | --- |
| Sensor-space MEG | Filter and epoch the resting-state recordings, reject artefacts and calculate relative spectral power at the sensors. |
| MRI-assisted source-space MEG | Coregister the preprocessed MEG with an anatomical image or template. Reconstruct source activity with COH, MSP, EBB, LCMV or eLORETA, then extract spectral or connectivity features. |
| Structural MRI | Run FreeSurfer on T1-weighted scans and extract regional anatomical measurements. |
| Combined MEG and MRI | Match MEG and structural MRI feature tables by participant before combining predictors. |

Use the MATLAB classifiers or R/GLMNET scripts to evaluate the selected features and summarise cross-validation results.

## Repository guide

| Stage | Main files | Purpose |
| --- | --- | --- |
| BIDS organisation | [Xnat2Bids.m](Xnat2Bids.m), [spm_BIDS.m](spm_BIDS.m) | Historical XNAT-to-BIDS conversion and BIDS discovery; see cautions below. |
| MEG preprocessing | [preproc_beamform_ROI.m](preproc_beamform_ROI.m) | Import BioFIND MEG, filter and downsample, create epochs, detect artefacts, and coregister MEG/MRI or an anatomical template. |
| Source reconstruction | [run_biofind_spm_invsol.m](run_biofind_spm_invsol.m), [run_biofind_spm_invsol_LCMV.m](run_biofind_spm_invsol_LCMV.m), [run_biofind_spm_invsol_eLORETA.m](run_biofind_spm_invsol_eLORETA.m), [run_spm_invsol.m](run_spm_invsol.m) | SPM inverse solutions, DAiSS-based LCMV/eLORETA processing, and extraction of source activity at cortical sampling points. |
| Spectral features | [feature_extraction_biofind_benchmark.m](feature_extraction_biofind_benchmark.m), [feature_extraction_test.m](feature_extraction_test.m) | Compute sensor-/source-level relative power features and benchmark analyses. |
| Connectivity features | [feature_extraction_AEC.m](feature_extraction_AEC.m), [feature_extraction_COH.m](feature_extraction_COH.m) | Amplitude-envelope correlation; coherence, imaginary coherency and debiased wPLI. |
| MRI morphometry | [run_freesurfer_preproc.sh](run_freesurfer_preproc.sh), [run_freesurfer_postproc.sh](run_freesurfer_postproc.sh) | Run FreeSurfer reconstruction and extract anatomical summary tables. |
| Feature preparation | [run_features_classification_K10.m](run_features_classification_K10.m), [run_features_classification_combined.m](run_features_classification_combined.m), [run_features_connectivity.m](run_features_connectivity.m) | Prepare feature matrices and spreadsheet exports for MEG, connectivity and combined MEG–MRI experiments. |
| MATLAB classification | [run_classification_K10.m](run_classification_K10.m), [class_learn_app_auto.m](class_learn_app_auto.m), [class_learn_comb_auto.m](class_learn_comb_auto.m), [automated_feature_selection.m](automated_feature_selection.m), `train_*.m` | Cross-validation, feature selection and alternative classifier training functions. |
| R / GLMNET | [eval_megfeatures_glmnet.R](eval_megfeatures_glmnet.R), [eval_megfeatures_glmnet_alpha_corr.R](eval_megfeatures_glmnet_alpha_corr.R), [eval_megmrifeatures_glmnet.R](eval_megmrifeatures_glmnet.R), `nested_*glmnet*.R` | Repeated nested cross-validation with regularised/relaxed logistic regression; variants include MEG-only, feature screening, and MEG–MRI. |
| Batch evaluation | [runall_spectral_corr.sh](runall_spectral_corr.sh), [runall_FC_corr.sh](runall_FC_corr.sh), `runall_*.sh` | Shell wrappers for repeated R classification experiments. |
| Results and figures | [prepare_spectral_glmnet_corr.m](prepare_spectral_glmnet_corr.m), [prepare_FC_glmnet_corr.m](prepare_FC_glmnet_corr.m), [brainplot.m](brainplot.m), [barerrorplot.m](barerrorplot.m) | Collate performance metrics and prepare statistical summaries/visualisations. |

## Data access and restrictions

**No BioFIND participant-level data are distributed by this repository.** The BioFIND source recordings, MRI scans, metadata, derived subject-level feature tables and any other restricted outputs must be obtained and handled under the applicable DPUK approval and data-use agreements.

- BioFIND description and access information: [Vaghari et al., NeuroImage (2022)](https://doi.org/10.1016/j.neuroimage.2022.119344).
- [Apply for access to BioFIND through DPUK](https://www.dementiasplatform.uk/research-hub/data-portal/featured-cohort-biofind).
- Original BioFIND processing and benchmark repository: [delshadv/BioFIND-data-paper](https://github.com/delshadv/BioFIND-data-paper).

## Software requirements

The required environment depends on which part of the pipeline is used:

- **MATLAB** with relevant Signal Processing and Statistics and Machine Learning functionality; some scripts also use `parfor` (Parallel Computing Toolbox).
- **SPM12** for M/EEG processing, coregistration and inversion; **DAiSS** for the LCMV/eLORETA scripts.
- **Oxford Software Library (OSL)** and **FieldTrip** for relevant preprocessing and connectivity functions; several scripts reference OSL/ROInets functions.
- **FreeSurfer** for MRI cortical reconstruction and anatomical feature extraction.
- **R** with the packages `readxl`, `R.matlab`, `dplyr`, `glmnet`, `caret`, `ROCR` and `pROC`, plus a Bash environment for `runall_*.sh`.

Exact tested software versions and a fully reproducible environment manifest have **not** been established in this repository. The included [install_R.sh](install_R.sh) documents an earlier conda-based R 4.3.2 setup, but contains user-specific paths and does not install every package used by the R scripts (notably `R.matlab`). It should work OK with MATLAB 2020 versions up to 2026a and R versions 4.1.0 up to 4.4.1.

## Getting started

1. Obtain authorised access to the BioFIND dataset within DPUK and ensure the necessary software has been installed or approved in that environment.
2. Copy this code into the approved workspace. If GitHub is inaccessible from DPUK, use its approved import mechanism rather than assuming that `git clone` will work.
3. **Edit the hard-coded paths** before running any analysis. Several scripts expect Windows network drives such as `S:/BioFIND - BioFIND/BioFIND` and `P:/alahmad/Matlab/BioFIND-data-paper`; shell scripts may refer to `/home/alahmad/...`. Keep a separate processed-output directory.
4. Check external inputs. Some scripts require `participants-imputed.tsv`, preprocessed SPM files, `kmedoids_data.mat` (500 cortical sampling points), or MRI spreadsheets such as `Combine_aparcaseg_proc.xlsx`. These are **not included** here.
5. Select the appropriate script family for the chosen analysis. A common **manual** sequence is MEG preprocessing (`preproc_beamform_ROI.m`), source inversion (`run_biofind_spm_invsol*.m`), feature extraction, feature-table export and finally classification. Review and execute sections individually; certain scripts contain exploratory sections, commented operations or `keyboard` statements.

### Example: R / GLMNET on an existing feature table

After configuring the data path within the R script, and after creating an authorised table named `features_uncorrected_MEG_LCMV.xlsx` containing a `Group` column and numerical predictors, run from the repository directory:

~~~bash
Rscript eval_megfeatures_glmnet.R uncorrected_MEG_LCMV 10 20 auc 1
~~~

This requests 10-fold evaluation, 20 Monte Carlo repetitions, AUC-based tuning and `alpha = 1` (L1 regularisation). The wrapper sources `nested_kfold_glmnet.R` and writes output files in R and MATLAB formats. It is **an example of the command interface, not a guaranteed end-to-end reproduction**: the input data must already have been produced and the hard-coded location adapted.

The related correlation-screening wrapper accepts a sixth argument, for example:

~~~bash
Rscript eval_megfeatures_glmnet_alpha_corr.R coh_MEG_LCMV 10 20 auc 1 0.20
~~~

The feature-table label and correlation cutoff are examples. Check that the corresponding table exists and review the validation settings before reporting results.

## Reproducibility and known caveats

- **Check input conventions:** In several MATLAB scripts, `MEG` denotes the magnetometer feature set (102 channels) while `MEGPLANAR` denotes planar gradiometers (204 channels). Validate SPM channel labels, anatomical availability and participant order before comparing results.
- **Choose the input type.** Pass `type_data` when calling `run_features_classification_K10.m`, `run_classification_K10.m` or `run_features_connectivity.m`. The assignment `type_data = 'Sensor'` is a commented example in each file. For example, `run_features_classification_K10('MEG', 'LCMV')` selects LCMV features for magnetometers.
- **Review batch scripts:** `runall_FC_corr.sh` includes a reference to `eval_megfeatures_glmnet_alpha_corrv.R`, which is not present; confirm the intended filename before running the batch.
- **Do not blindly rerun dataset conversion:** `Xnat2Bids.m` contains `movefile` commands that may relocate source files. It is a historical conversion script, **not** a recommended routine preprocessing step on an existing DPUK dataset.
- **Interpret validation correctly:** Nested and repeated cross-validation are internal validation strategies, not evidence of external clinical validation. Results depend on cohort composition, feature preprocessing, split generation, and software versions.
- **Check third-party permissions.** The modified SPM12 reader and the original BioFIND scripts have separate terms. Review the [third-party notices](https://github.com/JMSBornot/DPUK-JNE-code/blob/main/THIRD_PARTY_NOTICES.md) before redistributing code.

## Publications and attribution

1. Ahmad, A. L., Sanchez-Bornot, J., Sotero, R. C., Coyle, D., Idris, Z., & Faye, I. (2026). Towards improving Alzheimer’s intervention: a machine learning approach for biomarker detection through combining MEG and MRI pipelines. *Journal of Neural Engineering*, **23**(6), 066064. [doi:10.1088/1741-2552/aebb66](https://doi.org/10.1088/1741-2552/aebb66).
2. Ahmad, A. L., Faye, I., Idris, Z., Sanchez-Bornot, J., Sotero, R. C., Coyle, D., & Hamed, Y. (2025, August). MEG Spectral Biomarkers of Alzheimer's Disease: Integrating MEG and MRI Features Using the BioFIND Dataset. In **2025 10th International Conference on Biomedical Signal and Image Processing (ICBIP)** (pp. 272-276). IEEE. [https://ieeexplore.ieee.org/abstract/document/11284312](https://ieeexplore.ieee.org/abstract/document/11284312)
3. Ahmad, A. L., Idris, Z., Faye, I., Sanchez-Bornot, J., Sotero, R. C., & Coyle, D. (2024, December). Magnetoencephalography brain spectral biomarkers of Alzheimer's disease: a promising approach demonstrated with the BioFIND dataset. In **2024 IEEE-EMBS Conference on Biomedical Engineering and Sciences (IECBES)** (pp. 108-113). IEEE. [https://ieeexplore.ieee.org/abstract/document/10991297](https://ieeexplore.ieee.org/abstract/document/10991297)
4. **Vaghari, D., Bruna, R., Hughes, L. E., Nesbitt, D., Tibon, R., Rowe, J. B., Maestu, F., & Henson, R. N. (2022).** A multi-site, multi-participant magnetoencephalography resting-state dataset to study dementia: The BioFIND dataset. *NeuroImage, 258*, 119344. [doi:10.1016/j.neuroimage.2022.119344](https://doi.org/10.1016/j.neuroimage.2022.119344).

The repository combines scripts developed or adapted for the PhD work with benchmark-derived and third-party components. Please cite **both** the applicable analysis publication and the original BioFIND dataset paper when using the data or workflows, and follow the individual toolboxes' attribution requirements.

## Licensing and contact

The **MIT licence** in [LICENSE](https://github.com/JMSBornot/DPUK-JNE-code/blob/main/LICENSE) covers original code and documentation that the project contributors are authorised to license. The modified `spm_BIDS.m` is licensed under GPL-2.0-or-later. Redistribution rights for the upstream BioFIND code remain unconfirmed. [THIRD_PARTY_NOTICES.md](https://github.com/JMSBornot/DPUK-JNE-code/blob/main/THIRD_PARTY_NOTICES.md) identifies the affected files, credits the original authors and includes the GPL text.

The software licence grants no access to BioFIND participant data. Use the [DPUK BioFIND cohort page](https://www.dementiasplatform.uk/research-hub/data-portal/featured-cohort-biofind) to apply for access.

For research questions or suggested improvements, please use the [repository issue tracker](https://github.com/JMSBornot/DPUK-JNE-code/issues). Keep participant data and restricted outputs out of GitHub issues.

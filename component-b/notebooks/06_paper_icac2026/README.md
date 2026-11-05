# ICAC 2026 — Paper 288: Analysis Notebooks

**Circadian-Attributed Gains in Short-Session HRV Stress Inference: Baseline Normalisation, Not Rhythm Correction**

Praveen Devinda Perera, Senath Perera, Sarindu Samarasekara, Prathikesh Senthilkumaran, Samadhi Chathuranga Rathnayake, Malithi Nawarathne
Faculty of Computing, Sri Lanka Institute of Information Technology (SLIIT)
International Conference on Advancements in Computing (ICAC 2026)

This folder contains the notebooks and result files behind the camera-ready version of the paper. They test whether the gain from "circadian" detrending of HRV features on short laboratory recordings (WESAD, about 1.5 h per subject) comes from rhythm correction or from within-session baseline normalisation.

---

## Notebook map

| Paper item | Notebook | Location |
|---|---|---|
| Table I (decomposition without / with / permuted time encodings, causal baselines), Section IV-C, Section IV-E statistics | `icac288_reviewer_experiments.ipynb` | this folder |
| Table II (reduced window overlap) | `icac288_table2_overlap.ipynb` | this folder |
| Smoothness-priors comparison (Section IV-D) | `icac288_smoothness_priors.ipynb` | this folder |
| Fig. 1 (subject S3: RR series, fitted 24-h Cosinor, residual) | `fig1_kaggle.ipynb` | this folder |
| Table III (assumed detrending period), Table V (protocol-defined binary labels), ordinal error analysis, per-subject correlations | `notebook-rigorous-analysis.ipynb`, `notebook-close-gaps.ipynb` | `../02_mechanism/` |
| Table IV (Empatica wrist-PPG replication) | `notebook-empatica-mechanism.ipynb` | `../02_mechanism/` |
| Original feature pipeline | `notebook-improvements.ipynb` | `../01_pipeline/` |

Figs. 2 and 3 are drawn directly in LaTeX (TikZ/pgfplots) from the values in the paper and have no notebook.

## Result files

| File | Produced by | Contents |
|---|---|---|
| `r1_decomposition.csv` | `icac288_reviewer_experiments.ipynb` | Pooled macro-F1, quadratic κ, per-subject mean and SD for every Table I configuration |
| `r1_stats.csv` | `icac288_reviewer_experiments.ipynb` | Paired Wilcoxon tests (Holm-corrected), paired Cohen's d, subjects improved |
| `r1_bootstrap.csv` | `icac288_reviewer_experiments.ipynb` | Subject-level bootstrap 95% CIs of pooled macro-F1 |
| `r1_label_codes_5_7.csv` | `icac288_reviewer_experiments.ipynb` | Count of beats with WESAD codes 5–7 per subject (kept as relaxed) |
| `sp_results.csv` | `icac288_smoothness_priors.ipynb` | Macro-F1 and κ for the smoothness-priors residual at each λ |
| `sp_stats.csv` | `icac288_smoothness_priors.ipynb` | Paired tests of smoothness priors against HRV only and the Cosinor residual |
| `sp_similarity.csv` | `icac288_smoothness_priors.ipynb` | Correlation between smoothness-priors and Cosinor residuals per λ |

---

## Data

The datasets are **not** included in this repository. Download them from their original sources:

- **WESAD** (Schmidt et al., ICMI 2018): chest ECG at 700 Hz, 15 subjects (S2–S11, S13–S17). The notebooks expect the standard layout `S2/S2.pkl … S17/S17.pkl`.
- **Empatica wrist-PPG dataset** (Hongn et al., 2025): 34 subjects, used only for the Table IV replication.

## How to run

The notebooks in this folder are standalone and were run on Kaggle (CPU only).

1. Create a Kaggle notebook and import the `.ipynb` file.
2. Attach the WESAD dataset (any folder containing `S2/S2.pkl` … `S17/S17.pkl`; the path is detected automatically).
3. Turn **Internet on** (needed for `pip install neurokit2`).
4. **Run All.** Outputs are written to `/kaggle/working/`.

Approximate runtimes on Kaggle CPU:

| Notebook | Runtime |
|---|---|
| `icac288_reviewer_experiments.ipynb` | 45–60 min |
| `icac288_table2_overlap.ipynb` | 20–40 min |
| `icac288_smoothness_priors.ipynb` | 20–25 min |
| `fig1_kaggle.ipynb` | under 5 min |

Main dependencies: `numpy`, `pandas`, `scipy`, `scikit-learn`, `xgboost`, `neurokit2`, `matplotlib`.

---

## Pipeline summary

- **RR extraction:** NeuroKit2 R-peak detection on chest ECG; intervals kept between 300 and 2000 ms; successive changes above 20% rejected and interpolated.
- **Labels:** baseline, amusement and meditation → relaxed. TSST beats split into mild / moderate / high by tertiles of local RMSSD (30-beat window; highest-RMSSD tertile = mild). Beats with WESAD codes 5–7 (5.1% of retained beats) are kept and labelled relaxed, as in the original pipeline.
- **Windows:** 120 beats, step 5 beats, label of the centre beat; 11,846 windows (72.6% relaxed).
- **Features (25):** 13 HRV measures, 5 residual features from a 24-h Cosinor fit, MESOR and amplitude, 5 elapsed-time encodings. WESAD timestamps are seconds since the start of the recording, so the time encodings describe position within the session, not clock time.
- **Classifier:** XGBoost, 300 trees, max depth 6, learning rate 0.05, row and column subsampling 0.8, class-balanced sample weights, `random_state=42`. Features are standardised within each training fold.
- **Validation:** leave-one-subject-out (LOSO). Point estimates are pooled macro-F1; confidence intervals come from a subject-level bootstrap (10,000 resamples) of the same pooled statistic; paired comparisons use Wilcoxon signed-rank tests on per-subject macro-F1 with Holm correction.

## Reproducibility notes

- Each notebook reproduces its own values when rerun, because XGBoost uses a fixed seed (42).
- XGBoost column sampling depends on the order and set of feature columns, so the same configuration assembled in a different script can differ by up to about 0.01 macro-F1. For this reason Table I, Table II and the smoothness-priors comparison come from the rerun notebooks in this folder, while the remaining tables come from the original run in `../02_mechanism/`. Each table comes from a single run.
- The smoothness-priors notebook reproduces the Table I baselines exactly (HRV only 0.469, Cosinor residual 0.566), so its results are directly comparable with Table I.
- Results are retrospective: session statistics and Cosinor fits use the whole held-out recording. The causal baselines in Table I use only beats available by the end of each window.

## Licence

This repository is released under the MIT licence; see the repository root.

## Citation

If you use these notebooks, please cite the paper:

```
P. D. Perera, S. Perera, S. Samarasekara, P. Senthilkumaran, S. C. Rathnayake, and M. Nawarathne,
"Circadian-Attributed Gains in Short-Session HRV Stress Inference: Baseline Normalisation, Not Rhythm Correction,"
in Proc. International Conference on Advancements in Computing (ICAC), 2026.
```
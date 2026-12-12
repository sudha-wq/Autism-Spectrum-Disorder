# Riemannian P300 decoding on the BCIAUT-P300 corpus

Analysis code for the manuscript *Explainable and Uncertainty-Aware Riemannian P300 Decoding in Autism Spectrum Disorder: A Longitudinal Evaluation on the BCIAUT-P300 Corpus* (Sudha R and D. Deepa, submitted to *Signal, Image and Video Processing*).

The code covers the whole analysis on all 15 participants × 7 sessions (105 sessions):

- event-related potentials (ERPs)
- a benchmark of five decoders
- a feature-fusion ablation
- recalibration and abstention with all parameters set on calibration data
- linear SHAP attributions
- robustness tests
- cross-session transfer with xDAWN-augmented covariances

All scripts are in this one folder. No EEG data are included.

## Data

Download the public BCIAUT-P300 BIDS release from NEMAR (dataset `nm000210`, version 1.0.3):
<https://nemar.org/dataexplorer/detail?dataset_id=nm000210>.

The scripts read the MATLAB files in `sourcedata/SBJxx/Syy/{Train,Test}/`, where `Train` is Run 0 (calibration) and `Test` is Run 1 (online). Please cite the dataset paper (Simões et al., *Frontiers in Neuroscience* 14:568104, 2020) and the trial report (Amaral et al., *Frontiers in Neuroscience* 12:477, 2018) if you use it.

## Installation

Tested with Python 3.10 on Windows 11 (Intel i7-12700H, NVIDIA RTX 3060 Laptop GPU).

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

PyTorch is only needed for EEGNet in `benchmark_suite.py`. For GPU support, install the CUDA build that matches your driver from <https://pytorch.org> before running the line above. The CPU build also works, but more slowly.

## Configuration

All paths are set in `config.py`. Either edit the defaults there or set two environment variables:

| Variable | Meaning | Default |
|---|---|---|
| `BCIAUT_DATA` | folder `nm000210_v1.0.3` of the downloaded dataset | `./data/nm000210_v1.0.3` |
| `BCIAUT_OUT` | folder where all results are written | `./outputs` |

```bash
# Linux/macOS
export BCIAUT_DATA=/path/to/nm000210_v1.0.3
export BCIAUT_OUT=/path/to/outputs
# Windows PowerShell
$env:BCIAUT_DATA = "D:\data\nm000210_v1.0.3"
$env:BCIAUT_OUT  = "D:\bciaut_outputs"
```

Results go to `$BCIAUT_OUT/09_results/{metrics,tables,figures,statistical_reports}`, and the paper figures go to `$BCIAUT_OUT/paper_figures`.

## Running the analysis

Run the scripts from this folder, in this order. Each one is a plain script (`python <name>.py`).

| Step | Script | What it does | Paper |
|---|---|---|---|
| 1 | `participant_audit.py`, `session_audit.py`, `event_audit.py` | Dataset inventory, session completeness, event and channel checks | Sect. 2.1 |
| 2 | `quality_analysis.py` | Signal-quality summaries | Sect. 2.1 |
| 3 | `erp_analysis.py` | Grand-average ERPs, per-session peak amplitude, latency and window tests | Table 1, Sect. 3.1 |
| 4 | `statistical_tests_and_fig04.py` | Friedman and Holm-corrected Wilcoxon tests for the decoder benchmark (run after step 7) | Sect. 3.2 |
| 5 | `wavelet_and_xdawn_analysis.py` | Exploratory preprocessing comparison (participants 1–5) | Sect. 3.2 |
| 6 | `lda_baseline.py` | Data loader shared by the other scripts, and the shrinkage-LDA baseline | Table 2 |
| 7 | `benchmark_suite.py` | Five decoders (LDA, xDAWN+LDA, SVM, tangent-space LR, EEGNet), Run 0 → Run 1 | Table 2, Fig. 3 |
| 8 | `nphf.py` | Feature-fusion ablation, M1–M7 × 105 sessions | Table 3 |
| 9 | `statistical_tests_and_fig09_fig10.py` | Friedman/Wilcoxon tests for the ablation | Sect. 3.3 |
| 10 | `explainability_shap.py` | First SHAP study (superseded by step 12, Part C) | – |
| 11 | `urp.py` | Robustness tests: noise, channel removal, latency jitter. Its calibration part is superseded by step 12 | Fig. 6c–d |
| 12 | `run_corrected_protocols.py` | **Main experiment.** (A) recalibration and abstention fitted on out-of-fold Run 0 scores; (B) cross-session transfer with xDAWN covariances, re-centring and calibration budgets (Algorithm 1); (C) ERP and exact linear SHAP data for the figures | Tables 4–5, Figs. 2, 5, 6a–b, 7 |
| 13 | `make_publication_figures.py` | Draws Figs. 2–7 from the result files (vector PDF and 300-dpi PNG) | Figs. 2–7 |
| – | `Fig1_framework.tex` | Fig. 1, compiled with `pdflatex Fig1_framework.tex` | Fig. 1 |

`csa.py` is the first cross-session experiment, which used plain 8 × 8 covariances. It is kept for reference only; the paper reports the corrected version from `run_corrected_protocols.py`.

`run_corrected_protocols.py` runs participants in parallel with joblib (8 workers) and takes about 15 minutes on the laptop described above (about 6 minutes per participant). `benchmark_suite.py` takes longer with EEGNet on a CPU.

## Checks

```bash
python generate_env_reports.py          # records package versions and hardware
python test_baselines.py                # runs each baseline pipeline on one session
pytest test_phd_reproducibility.py      # checks that the expected result files exist and are consistent
```

`test_phd_reproducibility.py` was written for the original output layout, which had twelve exploratory figures. Some of its figure checks will fail if you only run the steps that produce the paper figures.

## Protocol notes

- Within-session models are fitted on Run 0 only and tested on Run 1. No Run 1 data are used to choose parameters, temperatures or thresholds.
- Epochs are baseline-corrected on the 200 ms before stimulus onset (the first 50 samples). No further filtering is applied.
- The main metric is the ROC AUC per session. Tests are reported at the session level (n = 105) and on participant means (n = 15).

## Citation

If you use this code, please cite the paper above (the reference will be added after publication), together with the dataset papers.

## License

No license has been chosen yet. Add a `LICENSE` file (for example MIT or BSD-3-Clause) before making the repository public.

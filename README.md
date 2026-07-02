# APNEA-QML: Hybrid STGCN–Quantum Machine Learning Pipeline for PSG-Based Apnea Screening

A polysomnographic (PSG) signal-analysis pipeline for respiratory-event screening, combining ECG/EEG signal processing, spatio-temporal graph convolutional network (STGCN) feature extraction, and quantum machine learning (QML) classification via Qiskit.

This repository contains the full research notebook covering the end-to-end workflow, from raw MIT-BIH PSG data through preprocessing, feature extraction, hybrid STGCN/QML modeling, and window-epoch screening evaluation.

## Pipeline Overview

The notebook (`APNEA_QML_PIPELINE_f.ipynb`) is organized into two phases:

**Phase I — Structural PSG Representation Framework**

1. Reproducible Runtime Governance and Research Scope
2. Real MIT-BIH PSG Loading, Labels, and Split Evidence
3. Separate ECG and EEG Raw Signal Branches
4. Annotation, Split, and Window Inventory
5. Separate ECG/EEG Preprocessing and Comparison Tables
6. Decomposition, Time-Frequency, QRS, and Live Feature Evidence (EMD, EEG CWT, ECG HHT, QRS detection)
7. Project Feature Artifacts and Granger Causal Analysis
8. STGCN Feature Extractor and Quantum-Ready Fusion (STGCN64 embeddings, Fused84, Quantum6 circuit interface)
9. Quantum Encoding and Qiskit Classifiers (Angle Encoding, ZZFeatureMap, VQC, QSVC)
10. Bounded Training Verification and Hybrid Module Evidence

**Phase II — Reproducible Window-Epoch Respiratory-Event Screening Evaluation**

11. WFDB loading, annotation-derived binary labeling, clean-window construction, feature extraction, model fitting, validation-threshold selection, and final screening metrics

Each section runs independently within the notebook and produces its own tables/figures, so the full notebook can be run top to bottom for a complete reproduction of results.

## Repository Contents

| File | Description |
|---|---|
| `APNEA_QML_PIPELINE_f.ipynb` | Main pipeline notebook (Colab-ready) |
| `README.md` | This file |

The project's data folder (raw MIT-BIH PSG records, trained models, and precomputed output artifacts) is hosted on Google Drive and linked below, due to size.

## Data & Model Folder

The full project folder (`APNEA_QML_PROJECT_CLEAN/`) — containing `data/`, `models/`, `outputs/`, `src/`, and `configs/` — is available here:

**[Google Drive: APNEA_QML_PROJECT project folder](https://drive.google.com/drive/folders/1jfPoc0dpBx6kHoz3xypH7MYaEwsSGclU?usp=sharing)**

## Notebook (Google Colab)

**[Open APNEA_QML_PIPELINE_f.ipynb in Google Colab](https://colab.research.google.com/drive/1nP1YeWe5yFtvlhdUIbktOqCOe5kiHe5W?usp=sharing)**

A copy of the same notebook is also included in this repository (`APNEA_QML_PIPELINE_f.ipynb`) for reference and version history.

## How to Run

This notebook is designed to run on **Google Colab** and expects the project folder to be available in Google Drive at `MyDrive/APNEA_QML_PROJECT_CLEAN`.

1. Open the [Drive folder link](https://drive.google.com/drive/folders/1jfPoc0dpBx6kHoz3xypH7MYaEwsSGclU?usp=sharing) above.
2. Click **"Add shortcut to Drive"** and place the shortcut directly in **My Drive** (do not rename it — it must remain `APNEA_QML_PROJECT_CLEAN`).
   - This adds a shortcut to *your own* Drive; the underlying files stay in place and are not duplicated.
3. Open the notebook using the [Colab link](https://colab.research.google.com/drive/1nP1YeWe5yFtvlhdUIbktOqCOe5kiHe5W?usp=sharing) above (or upload `APNEA_QML_PIPELINE_f.ipynb` from this repo to [Google Colab](https://colab.research.google.com) instead).
4. Run all cells (**Runtime → Run all**). The notebook will prompt for Drive authorization on the first cell, then mount your Drive and locate the project folder automatically via the shortcut.

No manual path editing is required as long as the shortcut is named exactly `APNEA_QML_PROJECT_CLEAN` and placed in the root of My Drive.

## Requirements

Dependencies are auto-installed by the notebook on first run if missing:

- Python 3.9+
- `numpy` (1.26.4), `pandas`, `scipy`, `scikit-learn`, `matplotlib`
- `wfdb` (PSG record/annotation I/O)
- `torch` (STGCN feature extractor)
- `qiskit`, `qiskit-aer`, `qiskit-machine-learning`, `qiskit-algorithms` (QML encoding and classifiers)
- `EMD-signal` (empirical mode decomposition)
- `dill`, `joblib`, `openpyxl`, `pylatexenc`

## Data Source

Signals and annotations are drawn from the **MIT-BIH Polysomnographic Database**, providing paired ECG and EEG recordings with respiratory-event annotations used to derive window-epoch apnea/hypopnea screening labels.

## Notes

- MRI/PSG data used in this project is de-identified and used for academic/research purposes only.
- Later sections (Phase II window-epoch screening evaluation) reproduce final validated metrics from precomputed artifacts alongside live-computed signal evidence generated earlier in the notebook.
- Random seed is fixed (`SEED = 42`) for reproducibility across runs.


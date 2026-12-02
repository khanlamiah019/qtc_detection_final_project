# QTc Prolongation Monitor from Single-Lead ECG - Lamiah Khan

A digital signal processing pipeline that measures the heart-rate-corrected QT interval (QTc) from single-lead ECG and flags clinically significant prolongation. Built as a final project for ECE 5415 at Cornell Tech.

**Motivation:** Many chemotherapy drugs prolong the QT interval. When QTc crosses 500 ms, the risk of torsades de pointes (a potentially fatal arrhythmia) rises sharply. Remote monitoring found QTc > 500 ms in two-thirds of patients after their first chemo cycle, yet clinical notes frequently miss these events. This pipeline provides an automated screen that can be consumed by a downstream adverse-event prediction pipeline.

## Results on held-out validation (28 records)

| Metric | Target | Result | Status |
|---|---|---|---|
| QTc accuracy (MAE) | < 15 ms | 13.0 ms | met |
| QTc > 500 flag | sens + spec | sens 1.00, spec 0.78 | met |
| ΔQTc > 60 flag | sens + spec | sens 0.40, spec 0.67 | reported |
| Downsampling robustness | MAE vs fs | flat 50–250 Hz | met |

## Requirements

- Python 3.9 or newer
- Jupyter Notebook or JupyterLab

Install the Python dependencies:

```bash
pip install numpy pandas matplotlib scipy wfdb jinja2
```

## Dataset

This project uses the **PhysioNet QT Database (QTDB)**: 105 fifteen-minute two-lead ECGs sampled at 250 Hz with per-beat expert annotations from two cardiologists.

- **Project page:** https://physionet.org/content/qtdb/1.0.0/
- **DOI:** https://doi.org/10.13026/C24K53
- **Direct download page:** https://physionet.org/content/qtdb/1.0.0/#files-panel

### Download the data

From the root of this repo, run:

```bash
wget -r -N -c -np https://physionet.org/files/qtdb/1.0.0/
```

This creates the directory `physionet.org/files/qtdb/1.0.0/` which the notebook expects. Total download is around 150 MB.

If you do not have `wget`, you can also use `curl`:

```bash
curl -O https://physionet.org/static/published-projects/qtdb/qt-database-1.0.0.zip
unzip qt-database-1.0.0.zip -d physionet.org/files/qtdb/1.0.0/
```

## Repository structure

```
.
├── qtc_pipeline_DSP_final_project.ipynb   # the main notebook
├── dev_records.txt                        # 67 record names for development
├── val_records.txt                        # 28 record names for held-out validation
├── physionet.org/files/qtdb/1.0.0/        # dataset (after download)
└── README.md
```

## Running the notebook

```bash
jupyter notebook qtc_pipeline_DSP_final_project.ipynb
```

Then run cells top to bottom. Cell 2 installs the dependencies if needed. Cells 3 onward build and evaluate the pipeline.

Expected runtime: about 10–15 minutes on a laptop CPU for the full pipeline across all 95 records.

## Pipeline overview

The pipeline runs five classical DSP stages:

1. **Noise removal.** Fourth-order Butterworth bandpass between 0.5 and 40 Hz plus an IIR notch at 60 Hz, applied with `filtfilt` for zero-phase output.
2. **Frequency response analysis.** DFT-based validation of the filter cascade using `freqz` and `rfft`.
3. **QT detection.** Pan-Tompkins-style R-peak detection, slope-based Q-onset, tangent-method T-end.
4. **Anti-aliased downsampling.** `scipy.signal.resample_poly` swept from 250 Hz down to 50 Hz.
5. **QTc screening.** Fridericia correction (QT / ∛RR) and flagging against two thresholds.

## Train/test split

The 95 records with usable annotations are split once into 67 development records and 28 held-out validation records. The split is stratified by median QTc with seed 42 and stored in `dev_records.txt` and `val_records.txt`. Every design choice (filter order, calibration offset, flag decision rule, baseline-tracking filter) is made on development data only. Validation is touched exactly once per metric.

## Citation

If you use the QT Database, please cite:

> Laguna P, Mark RG, Goldberger AL, Moody GB. A Database for Evaluation of Algorithms for Measurement of QT and Other Waveform Intervals in the ECG. *Computers in Cardiology* 1997; 24: 673–676.

> Goldberger AL, Amaral LAN, Glass L, Hausdorff JM, Ivanov PCh, Mark RG, Mietus JE, Moody GB, Peng C-K, Stanley HE. PhysioBank, PhysioToolkit, and PhysioNet: Components of a New Research Resource for Complex Physiologic Signals. *Circulation* 2000; 101(23): e215–e220.

## Author

Lamiah Khan · ECE 5415 · Cornell Tech

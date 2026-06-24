# Quantum-Control Firmware Timing Side-Channel Analysis

This repository contains a Google Colab notebook for reproducing a timing side-channel analysis of quantum-control firmware running on an STM32 Nucleo board. The notebook compares a **leaky firmware implementation** against a **constant-time padded implementation** using both firmware-level DWT timing traces and external Saleae logic-analyzer PA0 pulse-width measurements.

The included notebook was executed with real capture data. It validates the input files, regenerates PA0 pulse widths from raw digital edge exports, computes leakage metrics, and exports publication-ready figures and a metrics summary CSV.

---

## Overview

The analysis evaluates whether secret-dependent execution timing is observable in quantum-control firmware and whether constant-time padding removes that timing leakage.

It compares two firmware modes:

- **Leaky firmware**: intentionally contains secret-dependent timing behavior.
- **Padded firmware**: uses constant-time padding as a mitigation.

It analyzes two timing views:

- **Firmware DWT timing** from STM32 firmware timing measurements.
- **External PA0 timing** from Saleae logic-analyzer pulse-width captures.

The notebook computes:

- Per-class sample counts and mean timing values
- Timing deltas between secret classes
- Cohen’s *d* effect size
- Welch’s *t*-test statistic
- TVLA / `dudect` leakage detection using the `|t| = 4.5` threshold
- Held-out threshold-classifier accuracy
- Mutual information between the secret and timing signal

---

## Repository Contents

```text
.
├── Quantum_Timing_SCA_Analysis.ipynb      # Main Google Colab notebook
├── data/                                  # Input CSV files
│   ├── quantum_timing_traces_leaky.csv
│   ├── quantum_timing_traces_padded.csv
│   ├── logic_pulse_widths_from_digital.csv
│   ├── logic_pulse_widths_from_digital_padded.csv
│   ├── digital.csv
│   └── digital-padded.csv
└── output/                                # Generated figures and summary metrics
    ├── leakage_metrics_summary.csv
    ├── fig1_distributions.png
    ├── fig1_distributions.pdf
    ├── fig2_ecdf.png
    ├── fig2_ecdf.pdf
    ├── fig3_tvla_t.png
    ├── fig3_tvla_t.pdf
    ├── fig4_effectsize.png
    └── fig4_effectsize.pdf
```

---

## Required Input Files

Place the following six CSV files in the notebook’s `DATA_DIR` folder:

```text
quantum_timing_traces_leaky.csv
logic_pulse_widths_from_digital.csv
digital.csv
quantum_timing_traces_padded.csv
logic_pulse_widths_from_digital_padded.csv
digital-padded.csv
```

The executed notebook confirmed that all six files were present:

```text
OK   /content/drive/MyDrive/quantum_timing_sca/data/quantum_timing_traces_leaky.csv
OK   /content/drive/MyDrive/quantum_timing_sca/data/logic_pulse_widths_from_digital.csv
OK   /content/drive/MyDrive/quantum_timing_sca/data/digital.csv
OK   /content/drive/MyDrive/quantum_timing_sca/data/quantum_timing_traces_padded.csv
OK   /content/drive/MyDrive/quantum_timing_sca/data/logic_pulse_widths_from_digital_padded.csv
OK   /content/drive/MyDrive/quantum_timing_sca/data/digital-padded.csv
```

The notebook can regenerate PA0 pulse widths directly from the raw Saleae digital edge exports:

```python
REGEN_FROM_RAW = True
```

In the executed run, the regenerated PA0 pulse widths matched the precomputed pulse-width tables:

```text
PA0 width source: RAW digital*.csv (regenerated)

leaky   raw-vs-table max |diff| = 8.40e-16 s  (IDENTICAL)
padded  raw-vs-table max |diff| = 1.75e-15 s  (IDENTICAL)
leaky  rows=1200  secret0=600  secret1=600
padded rows=1200  secret0=600  secret1=600
```

---

## Setup

This notebook is designed to run in **Google Colab**.

### 1. Upload the data

Create a Google Drive folder such as:

```text
MyDrive/quantum_timing_sca/data
```

Place all six required CSV files in that folder.

### 2. Open the notebook in Colab

Upload or open the notebook:

```text
Quantum_Timing_SCA_Analysis.ipynb
```

### 3. Configure paths

Edit the path variables near the top of the notebook:

```python
DATA_DIR = '/content/drive/MyDrive/quantum_timing_sca/data'
OUT_DIR  = '/content/drive/MyDrive/quantum_timing_sca/output'
```

### 4. Run all cells

In Colab:

```text
Runtime → Run all
```

The notebook mounts Google Drive, loads the capture files, regenerates PA0 widths from raw digital captures, computes metrics, and exports figures and summary tables.

---

## Dependencies

The notebook uses:

```text
numpy
pandas
scipy
matplotlib
```

In Colab, these can be installed with:

```python
!pip -q install scipy matplotlib pandas numpy
```

---

## Methodology

The analysis separates timing samples by binary secret class and compares the resulting timing distributions.

For each firmware mode and timing view, the notebook computes:

| Metric | Purpose |
|---|---|
| Mean timing delta | Measures timing separation between secret classes |
| Cohen’s *d* | Reports standardized effect size |
| Welch’s *t* | Tests for statistically significant leakage |
| TVLA / `dudect` threshold | Flags leakage when `|t| >= 4.5` |
| Held-out classifier accuracy | Estimates timing-based secret distinguishability |
| Mutual information | Quantifies information leakage in bits |

The padded firmware acts as the within-study negative control because it is captured on the same board using the same measurement process.

---

## Results From the Executed Notebook

The notebook produced the following real metrics from the included timing captures. These are not placeholder or expected values; they are the actual output printed by the executed notebook.

| Mode | View | n0 | n1 | Mean0 (µs) | Mean1 (µs) | Delta (µs) | Cohen’s d | Welch t | TVLA Leakage | Held-out Accuracy | Accuracy Std. | MI (bits) |
|---|---|---:|---:|---:|---:|---:|---:|---:|:---:|---:|---:|---:|
| leaky | Firmware DWT | 600 | 600 | 161.3613 | 174.1886 | 12.8273 | 43.9422 | -761.1015 | True | 0.9997 | 0.0013 | 1.0000 |
| leaky | Logic analyzer PA0 | 600 | 600 | 160.7523 | 173.4914 | 12.7391 | 42.7764 | -740.9085 | True | 0.9985 | 0.0022 | 1.0000 |
| padded | Firmware DWT | 600 | 600 | 174.1837 | 174.1809 | -0.0028 | -0.0097 | 0.1675 | False | 0.4923 | 0.0146 | 0.0126 |
| padded | Logic analyzer PA0 | 600 | 600 | 173.5562 | 173.5364 | -0.0197 | -0.0664 | 1.1501 | False | 0.5023 | 0.0172 | 0.0128 |

The metrics summary was saved to:

```text
/content/drive/MyDrive/quantum_timing_sca/output/leakage_metrics_summary.csv
```

---

## Generated Outputs

The executed notebook generated and saved the following outputs to `OUT_DIR`.

### Metrics summary

```text
leakage_metrics_summary.csv
```

This CSV contains the computed leakage metrics for both firmware modes and both timing views.

### Figures

| Figure | Generated Files | Description |
|---|---|---|
| Figure 1 | `fig1_distributions.png`, `fig1_distributions.pdf` | Secret-dependent timing distributions |
| Figure 2 | `fig2_ecdf.png`, `fig2_ecdf.pdf` | Empirical CDFs showing timing separation and collapse under padding |
| Figure 3 | `fig3_tvla_t.png`, `fig3_tvla_t.pdf` | Welch `|t|` values compared against the TVLA / `dudect` threshold |
| Figure 4 | `fig4_effectsize.png`, `fig4_effectsize.pdf` | Effect size, mutual information, and held-out classifier accuracy |

The notebook printed the following save confirmations:

```text
saved fig1_distributions.png / fig1_distributions.pdf
saved fig2_ecdf.png / fig2_ecdf.pdf
saved fig3_tvla_t.png / fig3_tvla_t.pdf
saved fig4_effectsize.png / fig4_effectsize.pdf
```

---

## Key Finding

The leaky implementation shows strong secret-dependent timing leakage in both the firmware DWT and external PA0 measurements. The leaky runs produce timing deltas of approximately **12.8 µs**, Welch `|t|` values greater than **740**, near-perfect held-out classification accuracy, and approximately **1 bit** of mutual information.

The padded implementation removes the measurable leakage under this analysis. Its timing deltas are near zero, Welch `|t|` values remain below the TVLA / `dudect` threshold of `4.5`, classifier accuracy is approximately random guessing, and mutual information is near zero.

---

## Reproducibility Notes

- The notebook uses a held-out train/test threshold classifier to avoid reporting only in-sample separability.
- PA0 pulse widths are regenerated from raw Saleae digital edge exports for end-to-end reproducibility.
- Regenerated pulse widths are checked against the precomputed logic pulse-width tables.
- Figures are exported in both PNG and PDF formats for use in papers, presentations, and repository documentation.
- The leaky and padded captures each contain 1,200 rows: 600 samples for `secret=0` and 600 samples for `secret=1`.

---

## Citation / Related Methodology

This analysis uses standard side-channel leakage evaluation methods, including:

- TVLA fixed-vs-random Welch’s *t*-test methodology
- `dudect`-style constant-time leakage testing
- Cohen’s *d* effect-size analysis
- Mutual information leakage estimation
- Held-out classifier-based timing distinguishability

---

## License

Add your preferred license before publishing this repository.

Common choices include:

- `MIT License` for open-source code
- `Apache-2.0` for permissive open-source release with explicit patent language

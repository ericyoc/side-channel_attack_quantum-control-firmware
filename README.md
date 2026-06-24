# Quantum-Control Firmware Timing Side-Channel Analysis

This repository contains a Google Colab notebook for reproducing a timing side-channel analysis of quantum-control firmware running on an STM32 Nucleo board. The notebook compares a **leaky firmware implementation** against a **constant-time padded implementation** using both firmware-level DWT timing traces and external logic-analyzer PA0 pulse-width measurements.

The workflow regenerates timing measurements from raw Saleae digital edge exports, validates them against precomputed pulse-width tables, computes leakage metrics, and generates publication-ready figures.

---

## Overview

The notebook analyzes whether secret-dependent execution timing is observable in quantum-control firmware and whether constant-time padding removes the timing leakage.

It evaluates two firmware modes:

- **Leaky firmware**: secret-dependent timing behavior is intentionally present.
- **Padded firmware**: constant-time padding is used as a mitigation.

It analyzes two timing views:

- **Firmware DWT timing** from STM32 cycle/timing measurements.
- **External PA0 timing** from Saleae logic-analyzer captures.

The analysis computes:

- Per-class timing counts, means, standard deviations, and timing deltas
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
quantum_timing_traces_padded.csv
logic_pulse_widths_from_digital.csv
logic_pulse_widths_from_digital_padded.csv
digital.csv
digital-padded.csv
```

The notebook can regenerate PA0 pulse widths directly from the raw Saleae digital edge exports:

```python
REGEN_FROM_RAW = True
```

When enabled, the notebook verifies that the regenerated pulse widths match the precomputed logic pulse-width tables.

---

## Setup

This notebook is designed to run in **Google Colab**.

### 1. Upload the Data

Create a Google Drive folder such as:

```text
MyDrive/quantum_timing_sca/data
```

Place all six required CSV files in that folder.

### 2. Open the Notebook in Colab

Upload or open the notebook:

```text
Quantum_Timing_SCA_Analysis.ipynb
```

### 3. Configure Paths

Edit the following variables near the top of the notebook:

```python
DATA_DIR = '/content/drive/MyDrive/quantum_timing_sca/data'
OUT_DIR  = '/content/drive/MyDrive/quantum_timing_sca/output'
```

### 4. Run All Cells

In Colab:

```text
Runtime → Run all
```

The notebook will mount Google Drive, install required packages, load the capture files, compute metrics, and export figures and summary tables.

---

## Dependencies

The notebook installs and uses:

```text
numpy
pandas
scipy
matplotlib
```

In Colab, these dependencies are installed automatically with:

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

## Expected Results

A correct run should produce results close to the following:

| Mode | View | Delta (µs) | Welch \|t\| | Held-out Accuracy | MI (bits) |
|---|---:|---:|---:|---:|---:|
| Leaky | DWT | +12.83 | 761.1 | 1.00 | 1.00 |
| Leaky | PA0 | +12.74 | 740.9 | 1.00 | 1.00 |
| Padded | DWT | -0.003 | 0.17 | 0.49 | 0.013 |
| Padded | PA0 | -0.020 | 1.15 | 0.50 | 0.013 |

These results indicate that the leaky firmware exhibits strong timing leakage, while the padded implementation reduces the leakage below the TVLA / `dudect` detection threshold.

---

## Generated Outputs

The notebook writes all generated outputs to `OUT_DIR`.

### Metrics Summary

```text
leakage_metrics_summary.csv
```

This CSV contains the computed leakage metrics for both firmware modes and both timing views.

### Figures

The notebook generates publication-ready PNG and PDF figures:

| Figure | Description |
|---|---|
| `fig1_distributions` | Secret-dependent timing distributions |
| `fig2_ecdf` | Empirical CDFs showing separation collapse under padding |
| `fig3_tvla_t` | Welch `|t|` values compared against the TVLA / `dudect` threshold |
| `fig4_effectsize` | Effect size, mutual information, and held-out classifier accuracy |

Each figure is exported in both `.png` and `.pdf` format.

---

## Key Finding

The leaky implementation produces clear secret-dependent timing behavior in both the firmware DWT and external PA0 measurements. In contrast, the padded implementation reduces timing distinguishability to approximately random classification accuracy and keeps Welch’s `|t|` below the accepted TVLA / `dudect` leakage threshold.

---

## Reproducibility Notes

- The notebook uses a held-out train/test threshold classifier to avoid optimistic bias.
- PA0 pulse widths can be regenerated from raw Saleae edge exports for end-to-end reproducibility.
- The raw regenerated pulse widths are checked against the precomputed logic pulse-width tables.
- Figures are exported in both raster and vector-friendly formats for use in papers and presentations.

---

## Citation / Related Methodology

This work uses standard side-channel leakage evaluation methods, including:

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
- A custom research-only license if the dataset or firmware should not be freely reused

---

## Author

**Eric Yocam**


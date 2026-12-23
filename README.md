# SpecCheck

Lightweight, local-only browser tool for preprocessing UV-Vis absorbance data, running basic quality control (QC) checks, and computing linear calibration curves.

No installation required. Runs entirely in your browser (`index.html`); no data ever leaves your machine.

Live tool: https://epsilon-ggz007.github.io/speccheck/

## Features
- **CSV/TSV Import:** Drag-and-drop parsing with automatic detection of column separators (`,`, `;`, tab), decimal format (`.` or `,`), and metadata header lines.
- **Mapping & Replicates:** Assign blank, standard, and sample columns; automatic grouping of replicates by prefix; optional blank subtraction; transpose option for row-based exports.
- **Basic QC Checks:** Configurable thresholds for blank absorbance (`|A|`), detector saturation (`A >= 3.0`), missing/non-numeric/negative values, and replicate coefficient of variation (`CV %`).
- **Calibration & Export:** Ordinary least squares linear regression (A = a * C + b, R²), concentration calculation with out-of-range / saturation flags, absorbance spectrum & calibration plots, TSV copy for Excel (FR/EN decimals), CSV export, and PNG plot download.

## Quick Start
1. Open https://epsilon-ggz007.github.io/speccheck/ (or download `index.html` and open it locally in any modern browser).
2. Drop a `.csv`, `.tsv`, or `.txt` file — or click **Load demo dataset** to test the workflow immediately.
3. Map your wavelength, blank, standard concentrations, and samples in Tab 1.
4. Review QC flags in Tab 2, regression/plots in Tab 3, and copy or export your summary table in Tab 4.

## Input Format Example
```text
Instrument: UV-Vis Demo v2
lambda_nm;Blank_1;Blank_2;Std_0;Std_5;Std_10;Sample_1;Sample_2
520;0,040;0,042;0,041;0,290;0,540;0,415;0,418
530;0,039;0,040;0,040;0,285;0,532;0,410;0,412

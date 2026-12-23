# EPSC Detector: paired-pulse analysis for voltage-clamp recordings

A Jupyter notebook for detecting and analysing electrically evoked EPSCs in paired-pulse protocols, recorded in
voltage clamp and saved as Axon `.abf` files (read with [pyABF](https://github.com/swharden/pyABF)). It runs single
recordings or whole folders of cells grouped by genotype or condition, and compares the groups with plots and
statistics.

![Paired-pulse EPSC detection on one sweep of the sample recording](docs/paired_pulse_detection.png)

*Section 7 of the notebook on the sample recording: the two search windows (green, orange), the per-sweep detection
threshold (dashed), and the detected EPSC1 (▼) and EPSC2 (▲) peaks, giving the paired-pulse ratio (PPR = EPSC2 / EPSC1).*

## What it does

**Detection (per sweep):**

1. 1 kHz low-pass Butterworth filter (zero-phase) and baseline subtraction (mean of 0–50 ms).
2. Automatic threshold for each sweep: baseline mean − 5 × baseline SD. A fixed threshold in pA can be used instead.
3. EPSC1 and EPSC2 are the largest negative peaks that cross the threshold in their search windows (564–600 ms and
   615–650 ms by default). Events with a half-width outside 1–50 ms are rejected, which excludes stimulus artifacts.
4. For each EPSC: amplitude, peak time, half-width, half-amplitude rise and decay times, 10–90% rise time and
   90–10% decay time. PPR = EPSC2 / EPSC1.

**Batch analysis and statistics:**

- Processes every `.abf` file in one folder per genotype or condition. The stimulus intensity is read from the ABF
  file comment (e.g. `Vc -70mv pp estim 100ua 50us` → 100 µA), and is normalised per cell from 0 (minimum stimulus)
  to 1 (maximum).
- Averages sweeps per cell and stimulus level, then compares groups at each cell's minimum and maximum stimulus:
  EPSC1 and EPSC2 amplitude, PPR, and kinetics. It also compares within-cell variability (coefficient of variation
  across sweeps).
- Group comparisons use Welch's t-test (uncorrected).
- Every summary figure is saved to `figures/` as a PNG together with the plotted data (`*_data.csv`) and, for bar
  charts, the mean, SEM, SD, median and n behind each bar (`*_summary.csv`).
- Spontaneous EPSCs before and after the evoked pair are detected by Clements–Bekkers template matching, giving
  per-cell frequency and amplitude.

## Files

| File | What it is |
|---|---|
| `Brain_estim_EPSC_Detector_stats.ipynb` | The notebook. Sections 1–7 work on one recording; sections 8–15 run the batch analysis. |
| `sample_data/20250403_Cell2_0006.abf` | One example recording (10 sweeps, paired pulse, 50 ms interval), used by sections 1–7. |
| `docs/` | Images for this README. |
| `requirements.txt` | Python packages. |

## Setup

```bash
pip install -r requirements.txt
```

Open the notebook in Jupyter or VS Code with a kernel that has these packages.

## Usage

**One recording (sections 1–7):** run the cells from the top. `ABF_PATH` (section 1) points to the sample recording.
Change it to your own file. The detection settings (search windows, filter, threshold, width limits) are the
arguments of `detect_paired_epscs()` in section 6.

**Batch analysis (sections 8–15):** put your recordings in one folder per group, for example

```
data/
  WT/        *.abf
  rd10/      *.abf
  ...
```

and set `GENOTYPE_DIRS` (section 8) to those folders. The sample data includes only the single recording above, so
the batch sections need your own data. The group names used in the plots and comparisons (`WT`, `rd10`, `rd10_p45`,
`Syt1`, `BMS493`, `TTX`) are written in several cells (colors, bar positions, comparison lists). If your groups have
different names, change them there too.

Results are written next to the notebook: `paired_pulse_results.csv` (every sweep), `paired_pulse_stats.csv`,
`paired_pulse_cv.csv`, the sEPSC tables, and the figures with their data in `figures/`. None of these are tracked by
git.

## Kinetics definitions

- **Half-amplitude rise / decay:** time from the 50% crossing before the peak to the peak, and from the peak to the 50%
  crossing after it. Half-width = rise + decay.
- **10–90% rise / 90–10% decay:** time between the 10% and 90% amplitude crossings on the rising phase, and between
  the 90% and 10% crossings on the decay.

Both use the first sample past each level (no interpolation), so their resolution is one sample interval. The decay
measures must reach their level before the end of the search window, or the value is left blank.

# 8×12 Spatial Randomness Diagnostic: Human vs. RNG on a Pipette Tip Grid

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2563eb?style=flat-square)](https://KhavrusV.github.io/pipette-randomness-8x12/)
[![License: MIT](https://img.shields.io/badge/License-MIT-16a34a?style=flat-square)](LICENSE)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24833917-64748b?style=flat-square)](https://doi.org/10.5281/zenodo.24833917)

An open-source, zero-dependency browser application that uses a familiar laboratory object—a standard **8×12 rack of 96 disposable pipette tips**—to test whether a human selection of 48 wells can be distinguished from an ideal cryptographic random number generator (CSPRNG) from a **static top-down layout alone**.

**Live Demo:** [https://KhavrusV.github.io/pipette-randomness-8x12/](https://KhavrusV.github.io/pipette-randomness-8x12/)  
*(Runs entirely client-side in any modern browser; no installation, login, or server required.)*
![Real laboratory 8×12 pipette tip rack and its Monte Carlo diagnostic verdict](lab-example.jpg)
*Figure 1. A real half-emptied laboratory pipette tip rack (48/96 tips) analyzed in the simulator. Human anti-clustering yields 118/172 discordant Rook boundaries (p < 0.001) and over-balanced columns (χ² = 3.00, p = 0.0053), rejecting spatial randomness at T = 38.26 (T₀.₉₅ = 20.93, empirical p = 0.0043).*

---

## Scientific Background

True two-dimensional spatial randomness looks "clumpy" and unbalanced to human eyes. When asked to select half of an 8×12 grid at random:
* **Deliberate randomness imitation** triggers cognitive *anti-clustering* (excessive empty–full borders, checkerboard tendencies, and overly balanced rows or quadrants).
* **Laboratory autopilot** introduces ergonomic *clustering* and directional drift toward the dominant hand or nearer edge.

Because the 8×12 geometry is identical to standard **96-well microplates**, intuitive "by-eye randomization" in analytical chemistry and biochemistry can quietly interact with systematic plate gradients such as perimeter edge evaporation. This simulator demonstrates spatial bias, multiple-testing calibration via two-stage Monte Carlo simulation, and empirical edge-effect distortion in an interactive 5-minute exercise.

---

## Statistical Methodology & Six Static Metrics

Each completed 48-of-96 grid is evaluated on **six static spatial metrics** (independent of pick order):

1. **Empty–Full Boundaries (Rook, $B_{\text{Rook}}$):** Count of discordant orthogonally adjacent pairs across all 172 horizontal and vertical edges (RNG expectation: $86.905$). Captures over-dispersion vs. clustering.
2. **Spatial Autocorrelation (Queen Moran's $I$, $I_{\text{Queen}}$):** Global Moran's $I$ over all 8-connected neighbors (326 undirected orthogonal + diagonal edges; RNG expectation: $-1/95 \approx -0.01053$). Using Queen contiguity avoids exact linear collinearity ($r = -1.0$) with $B_{\text{Rook}}$ ($r \approx -0.73$).
3. **Row & Column Uniformity ($\chi^2_{\text{Row/Col}}$):** Combined deviation from expected counts of 6 selected wells per row (A–H) and 4 per column (1–12).
4. **Quadrant Balance ($\chi^2_{\text{Quad}}$):** Deviation across the four $4 \times 6$ quadrants (expected 12 selected wells per quadrant). Notably, an exact $(12, 12, 12, 12)$ split occurs in a true RNG with hypergeometric probability $\binom{24}{12}^4 / \binom{96}{48} \approx 0.00831$ (two-tailed $p_{\text{exact}} = 0.01662$).
5. **Edge-to-Center Balance:** Count of selected wells along the 36-well perimeter vs. 60 interior wells (RNG expectation: $18$). Directly quantifies vulnerability to perimeter evaporation on 96-well plates.
6. **Center-of-Mass Shift:** Euclidean distance between the centroid of the 48 selected wells and the geometric grid center $(3.5,\; 5.5)$.

### Two-Stage Monte Carlo Calibration ($\alpha = 0.05$)
Combining six correlated tests naively inflates the false-positive rate to ~20%. On page load, the simulator runs **two independent CSPRNG ensembles** (`crypto.getRandomValues` with unbiased rejection sampling and partial Fisher–Yates shuffle):
* **Stage 1 ($M_1 = 3{,}000$ grids):** Builds empirical null distributions and computes two-tailed Phipson–Smyth rank $p$-values with $+1$ smoothing and non-strict tie handling.
* **Stage 2 ($M_2 = 3{,}000$ independent grids):** Calibrates the empirical 95th-percentile threshold $T_{0.95}$ of Fisher's combined statistic $T = -2 \sum_{i=1}^{6} \ln p_i$, fixing the Type I error rate at $\alpha = 0.05$.

The app also includes an **Edge-Evaporation Bias** module (+10% perimeter gradient; exact RNG $\text{RMS} = 0.9934\%$), a **Sequential Dynamics & Fatigue** summary (picks 1–24 vs. 25–48), and a 1,000-trial **Calibration Verifier** with 95% Wilson confidence intervals.

---

## Analytical Verification (Built-In Self-Tests)

Click **Run Analytical Self-Tests** inside the application to verify the mathematical engine against three deterministic reference grids and six CSPRNG null invariants:

| Verification Check | Analytical / Exact Target | What It Validates |
| :--- | :--- | :--- |
| **Checkerboard** `(r + c) % 2 == 1` | $B_{\text{Rook}} = 172$, $I_{\text{Queen}} = -0.0552$, Edge $= 18$, CoM $= 0.000$, Evap $= 0.00\%$ | Maximum Rook dispersion & non-collinearity of Queen Moran's $I$ |
| **Left Half** (cols 1–6) | $B_{\text{Rook}} = 8$, $I_{\text{Queen}} = +0.8650$, Edge $= 18$, CoM $= 3.000$, Evap $= 0.00\%$ | Strong clustering, boundary indexing, and centroid shift |
| **Central 6×8 Block** (B–G, 3–10) | $B_{\text{Rook}} = 28$, $I_{\text{Queen}} = +0.5092$, Edge $= 0$, CoM $= 0.000$, Evap $= -7.50\%$ | Perimeter counting & exact 96-well evaporation formula $\Delta = \frac{e - 18}{24}\delta$ |
| **Null Mean Rook Boundaries** | $86.905$ (across 6,000 CSPRNG grids) | Unbiased Fisher–Yates sampling |
| **Null Mean Queen Moran's $I$** | $-0.01053$ | Correct $S_0 = 652$ edge normalization |
| **Null Edge Count & RMS Evap Bias** | Mean Edge $= 18.000$; RMS $\Delta = 0.9934\%$ | Hypergeometric variance $\text{Var}(e) = 108/19$ |
| **Phipson–Smyth Tie Handling** ($\chi^2_{\text{Quad}} = 0$) | $p_{\text{exact}} = 0.0166$ (pass window: `0.007–0.032`) | Non-strict inequality (`<=`) preventing $2/(M_1+1)$ artifacts |

---

## Data Export Format (CSV & JSON)

Every completed 48-pick session can be exported as **JSON** (summary statistics + metadata + full pick history) or **CSV** for external statistical analysis or behavioral-biometrics modeling. The CSV file contains 48 rows with the following columns:

| Column | Type | Description |
| :--- | :--- | :--- |
| `PICK_STEP` | Integer (`1`–`48`) | Sequential selection order |
| `WELL` | String (`A1`–`H12`) | Standard 96-well microplate coordinate |
| `ROW_0_IDX` | Integer (`0`–`7`) | Zero-based row index (`0` = A, `7` = H) |
| `COL_0_IDX` | Integer (`0`–`11`) | Zero-based column index (`0` = col 1, `11` = col 12) |
| `ELAPSED_MS` | Number (ms) | Cumulative time elapsed since pick #1 |
| `INTER_PICK_MS` | Number (ms) | Inter-pick interval $\Delta t_i = t_i - t_{i-1}$ |

> **Tip for multi-user data collection:** Include participant code, input device, and trial number in the saved filename (e.g., `P01_mouse_trial01.csv`), and ask participants to save and reset immediately between trials to avoid feedback-induced learning.

---

## Local Usage

No build tools are required. Download `index.html` and open it directly in Chrome, Firefox, Edge, or Safari.

---

## Citation

If you use this simulator or its exported data format in teaching or research, please cite:

> [Vyacheslav Khavrus]. (2026). *8×12 Spatial Randomness Diagnostic: Interactive Pipette Tip Box Simulator* (Version 1.0) [Computer software]. GitHub / Zenodo. https://doi.org/10.5281/zenodo.24833917

```bibtex
@software{pipette_randomness_8x12_2026,
  author  = {Vyacheslav Khavrus},
  title   = {8x12 Spatial Randomness Diagnostic: Interactive Pipette Tip Box Simulator},
  year    = {2026},
  version = {1.0},
  url     = {[https://KhavrusV.github.io/pipette-randomness-8x12/](https://KhavrusV.github.io/pipette-randomness-8x12/)},
  doi     = {10.5281/zenodo.24833917}
}

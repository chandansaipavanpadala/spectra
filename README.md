# SPECTRA: A Side-Channel Hardware Trojan Detection Framework Based on Spectral Feature Analysis, Enhanced Clustering, and Adaptive Fusion Distance

[![HDL](https://img.shields.io/badge/HDL-IEEE%201364--2001-blue.svg)](src/README.md)
[![Target](https://img.shields.io/badge/Target-Artix--7%20xc7a35t%20OOC-orange.svg)](reports/README.md)
[![Python](https://img.shields.io/badge/Python-3.10%2B-brightgreen.svg)](scripts/README.md)
[![Accuracy](https://img.shields.io/badge/Accuracy-100.00%25-success.svg)](reports/detection_report.json)
[![FPR](https://img.shields.io/badge/FPR-0.00%25-success.svg)](reports/detection_report.json)
[![License](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)

## 1. Executive Summary

Implicit-payload Hardware Trojans (HTs) leak internal secrets through transient supply-power side channels while leaving functional ciphertexts (`state_out`) identical, bypassing functional verification, equivalence checking, and ATPG. Existing golden-chip-free side-channel pipelines such as Chunhua He et al. (*IEEE IoT-J*, Apr. 2024) eliminate trusted reference dies, yet remain brittle under single-bin FFT drift leakage, unnormalized heuristic distance fusion, and narrow legacy validation. **SPECTRA** addresses these limitations through four verified contributions: (1) **Adaptive Harmonic Band Energy (AHBE)** using $\pm 500\text{ kHz}$ ($\pm 3.2\%$ scaling) top-5 RMS selection via linear-time `np.partition`; (2) **Scale-Normalized Entropy Fusion** with dimensionless inverse-variance weights ($a_1 = 0.4566$, $a_2 = 0.5434$, Shannon entropy $H(p) = 0.9946\text{ bits}$), widening separation margin to $4.18 \times 10^3$ ($70\times$ base); (3) **Multi-Threat Trust-HUB Generalization** achieving `100.0%` accuracy and `0.0%` FPR across `AES-T100`, `AES-T400`, and `AES-T800`; and (4) **Open Artix-7 OOC Co-Simulation** over a real 256-entry FIPS-197 AES RTL core and `(* DONT_TOUCH = "true" *)` 2-bit counter Trojan (`+5` LUTs / `+0.43%`, `+4` FFs / `+1.02%`, `0` IOBs, `211.28 MHz` $F_{\max}$).

## 2. End-to-End Architecture

```text
+----------------------------------------------------------------------------------------------+
|  Vivado OOC RTL (FIPS-197 AES + DONT_TOUCH 2-Bit Counter, xc7a35tcsg324-1)                   |
|  -> 1,000-cycle xsim CSV (81.726 vs 83.510 toggles/cycle, +2.18% delta, cipher_match = 1)    |
+----------------------------------------------------------------------------------------------+
                                              |
                                              v
+----------------------------------------------------------------------------------------------+
|  Analog Trace Synthesis (N = 10^6, fs = 2.5 GHz, 350 MHz Butterworth LPF, 6% PVT Spread)     |
+----------------------------------------------------------------------------------------------+
                                              |
                                              v
+----------------------------------------------------------------------------------------------+
|  [NOVELTY 1] rfft + AHBE (+/-500 kHz, +/-3.2% scaling, Top-5 RMS -> 129-D EV, L2-Normalized) |
+----------------------------------------------------------------------------------------------+
                                              |
                                              v
+----------------------------------------------------------------------------------------------+
|  Unsupervised FCM (c = 2, m = 2.0, 5 iters, max|dU| < 1e-6) + SEA (2.168e7 > 2.124e7)       |
+----------------------------------------------------------------------------------------------+
                                              |
                                              v
+----------------------------------------------------------------------------------------------+
|  10-D PCA Subspace (129 -> 10, 99.99% Variance, Zero Label Leakage from 48 Training Dies)    |
+----------------------------------------------------------------------------------------------+
                                              |
                                              v
+----------------------------------------------------------------------------------------------+
|  [NOVELTY 2] Scale-Normalized Adaptive Fusion (a1 = 0.4566 ED, a2 = 0.5434 MD, H = 0.9946 b) |
|  -> Verdict R_FD = FD_G / FD_T (< 1.0 Golden [0.0153] | >= 1.0 Trojan [64.11])               |
|  -> Blind 24-Die Validation: 100.0% Accuracy, 0.0% FPR, 4.18e3 Separation Margin             |
+----------------------------------------------------------------------------------------------+
```

## 3. Core Mathematical Formulation

SPECTRA preserves the canonical five-stage unsupervised mathematics across `129` sub-harmonic/harmonic lines (`bin_k`), with strictly zero ground-truth label usage prior to blind test evaluation:

1. **Adaptive Search Half-Width:**
   $$W_k = \max\!\left(200,\; \lfloor 0.032 \cdot \text{bin}_k \rfloor\right)$$
2. **AHBE Top-5 RMS Feature Extraction** (followed by unit L2 normalization across $k = 1 \dots 129$):
   $$EV_{\text{AHBE}}[k] = \sqrt{\frac{1}{5} \sum_{i \in \mathcal{T}_5(k)} |Y[i]|^2}$$
3. **Unsupervised FCM + SEA Cluster Polarity:**
   $$\sum |V_T|^2 > \sum |V_G|^2 \quad (2.168 \times 10^7 > 2.124 \times 10^7)$$
4. **Raw Dual-Domain Distances** in 129-D ($ED_c$) and 10-D PCA ($MD_c$) space for $c \in \{G, T\}$:
   $$ED_c = \|EV - \mu_c\|_2, \qquad MD_c = \sqrt{(PEV - \overline{sc}_c)\,\Sigma_c^{-1}\,(PEV - \overline{sc}_c)^T}$$
5. **Scale-Normalized Inverse-Variance Fusion & Shannon Entropy Audit:**
   $$\widetilde{ED} = \frac{ED}{\text{scale}_{ED}}, \quad \widetilde{MD} = \frac{MD}{\text{scale}_{MD}}, \quad w_d = \frac{1}{\mathrm{Var}(\tilde{d}_{\text{train}})}, \quad a_1 = \mathrm{clip}\!\left(\frac{w_{ED}}{w_{ED}+w_{MD}}, 0.20, 0.80\right) = 0.4566$$
   giving $a_2 = 1 - a_1 = 0.5434$, entropy $H(p) = 0.9946\text{ bits}$, and decision rule $R_{FD} = FD_G / FD_T \lessgtr 1.0$.

## 4. Benchmark Comparison: He et al. (2024) vs. SPECTRA

| Evaluation Dimension | Baseline: He et al. (*IEEE IoT-J*, Apr. 2024) | Proposed: SPECTRA Framework |
| :--- | :--- | :--- |
| **Target Hardware & Synthesis** | Spartan-3E `90 nm`, closed setup | Artix-7 `xc7a35tcsg324-1` `28 nm` OOC, `DONT_TOUCH`: `1,173 -> 1,178` LUTs (`+0.43%`), `394 -> 398` FFs (`+1.02%`), `0` IOBs, `211.28 MHz` $F_{\max}$ |
| **On-Chip Power Profile** | `0.5 Ohm` external shunt capture | Vivado OOC: `5.0 mW` dyn / `68.0 mW` stat / `73.0 mW` total (`< 1 mW` reporting floor); `+2.18%` RTL toggle excess |
| **Feature Extraction** | Single-bin Eq. (3), `2.5 kHz` bin spacing | AHBE `+/-500 kHz` (`+/-3.2%` scaling), linear-time top-5 RMS via `np.partition` |
| **Unsupervised FCM + PCA** | FCM + SEA; `> 85%` 10-D PCA variance | `5` FCM iters; `99.99%` (`99.9884%`) 10-D PCA variance; zero training-label leakage |
| **Distance Weighting** | Static heuristic `0.5 / 0.5` weights | Scale-normalized adaptive: `a1 = 0.4566`, `a2 = 0.5434`, `H = 0.9946 bits` (`~42% / 58%` balanced ED/MD share) |
| **Nominal Accuracy / FPR** | `100.0%` / `0.0%` (`24` dies) | `100.0%` / `0.0%` (`TP = 12, TN = 12, FP = 0, FN = 0`) |
| **Nominal Separation Margin** | `~59.3x` (`0.5/0.5` raw heuristic margin) | `4.18 x 10^3` (Golden mean $R_{FD} = 0.0153$ vs. Trojan $64.11$; `70x` base) |
| **Clock Drift (`0.0% -> 3.0%`)** | `100.0%` at `0%` -> drops to `0.0%-54.17%` | `100.0%` Acc / `0.0%` FPR across all tiers (`11.45x-5,962x` margin) |
| **AWGN SNR (`30 -> 5 dB`, `+0.5%` drift)** | `50.0%-58.33%` Accuracy | `100.0%` Acc / `0.0%` FPR down to `5 dB` (`22.28x-26.65x` margin) |
| **Threat Generalization** | Single synchronous 2-bit counter | Trust-HUB `AES-T100` (`4.51e3`), `AES-T400` (`8.51e3`), `AES-T800` (`1.12e4`) at `100.0%` Acc / `0.0%` FPR |

## 5. Visual Verification Gallery

<table>
  <tr>
    <td width="50%" align="center">
      <img src="screenshots/time_domain_traces.png" width="100%" alt="Time-Domain Power Traces"/><br/>
      <sub><b>Time-Domain Power Proxy (fs = 2.5 GHz, 6% PVT):</b> Overlapping die-to-die amplitude defeats raw thresholding while Trojan counter spikes persist.</sub>
    </td>
    <td width="50%" align="center">
      <img src="screenshots/sfa_spectrum_comparison.png" width="100%" alt="SFA Spectrum Comparison"/><br/>
      <sub><b>Zoomed 0-250 MHz DFT Spectrum:</b> Harmonic and inter-harmonic switching content captured by continuous AHBE windows.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="screenshots/pca_3d_clusters.png" width="100%" alt="3D PCA Cluster Projection"/><br/>
      <sub><b>3D PCA Subspace (99.99% 10-D Variance):</b> Clean unsupervised separation across 24 Golden and 24 Trojan training dies.</sub>
    </td>
    <td width="50%" align="center">
      <img src="screenshots/fusion_distance_classification.png" width="100%" alt="Fusion Distance Decision Plane"/><br/>
      <sub><b>Scale-Normalized (FD_G, FD_T) Decision Plane:</b> Golden dies hug the vertical axis (FD_G -> 0) and Trojan dies the horizontal axis (FD_T -> 0), yielding 4.18 x 10^3 margin.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="screenshots/noise_robustness_sweep.png" width="92%" alt="AWGN SNR and Clock Drift Stress Sweep"/><br/>
  <sub><b>SNR Ladder (30-5 dB @ +0.5% Drift) & Clock-Drift Sweep (0.0%-3.0%):</b> Baseline He et al. matches 100.0% at 0.0% drift then collapses under drift, while SPECTRA holds 100.0% accuracy and 0.0% FPR across all regimes.</sub>
</p>

<p align="center">
  <img src="screenshots/benchmark_comparison.png" width="92%" alt="Multi-Threat Trust-HUB Generalization"/><br/>
  <sub><b>Trust-HUB Multi-Threat Generalization:</b> Uniform 100.0% accuracy and separation margins of 4.51e3 (AES-T100), 8.51e3 (AES-T400), and 1.12e4 (AES-T800) under 6% PVT variation.</sub>
</p>

<p align="center">
  <img src="screenshots/confusion_matrix.png" width="45%" alt="Blind 24-Die Validation Confusion Matrix"/><br/>
  <sub><b>Blind 24-Die Validation Matrix:</b> TP = 12, TN = 12, FP = 0, FN = 0 (100.0% Accuracy, 0.0% FPR/FNR).</sub>
</p>

## 6. Repository Map & Quick Start

| Path | Owned Documentation Scope |
| :--- | :--- |
| [`src/README.md`](src/README.md) | IEEE 1364-2001 RTL (`aes_128.v`, `aes_128_trojan.v`, `tb_sidechannel.v`), port specs, OOC rationale |
| [`scripts/README.md`](scripts/README.md) | Python DSP/ML pipeline (`01`-`07`, `spectra_signal_core.py`), batch/GUI Vivado TCL runbook |
| [`reports/README.md`](reports/README.md) | Live CSV/TXT/JSON output catalog, exact JSON schemas, substrate parity note |
| [`references/implementation/README.md`](references/implementation/README.md) | Isolated replication of He et al. (*IEEE IoT-J*, 2024) with `proof/` visual parity artifacts |
| [`screenshots/`](screenshots/) | High-resolution verification plots (`300 DPI`) rendered by `scripts/01`-`06` |
| [`documentation/`](documentation/) | LaTeX source (`spectra_manual.tex`) and compiled manual (`spectra_manual.pdf`) |

**Quick Start** (requires Python `3.10+`; optional Xilinx Vivado `2020.1+` in `PATH` to regenerate `.csv` / `.txt` files):

```powershell
pip install numpy scipy matplotlib
vivado -mode batch -source run_vivado_all.tcl -nojournal -nolog
python run_complete_co_simulation.py
```

For GUI simulation/schematic execution (`Run_Spectra.tcl`, `Run_Base.tcl`) and step-by-step commands, consult [`scripts/README.md`](scripts/README.md).

## 7. Contributors, Reference & Standards

- **Authors:** Chandan Sai Pavan Padala, M Madhumitha, M V Sri Harsha (`23ECE341`, Department of ECE, Amrita School of Engineering, Bengaluru)
- **Faculty Guide & Collaborator:** Dr. Paramasivam C., Dr. Ganapathi Hegde
- **Base Paper:** Chunhua He, Ke Chen, and Peng Liu, *"A Side-Channel Hardware Trojan Detection Method Based on Fuzzy C-Means Clustering and Fusion Distance Algorithms,"* *IEEE Internet of Things Journal*, Vol. 11, No. 8, pp. 13927-13937, Apr. 2024 (DOI: `10.1109/JIOT.2023.3339488`).
- **Standards & License:** IEEE Std 1364-2001, NIST FIPS PUB 197, PEP 8, [`LICENSE`](LICENSE).
